# server-host 规格草案 v0

本文件是设计规格，不含任何第三方源码。所有条款都自己实现。

来源与边界：

| 来源 | 协议 | 只取什么 |
|---|---|---|
| MCSM Daemon | Apache-2.0 | 行为契约：实例状态、安装包格式、日志帧 |
| Verse PC2 `src-tauri/src/server_host` | GPL-3.0 | 设计思路：客户端版本派生服务端、多镜像回退、loader 识别 |
| MSLX `InstanceLifecycleService` | AGPL-3.0 | 设计思路：分级停止时序、杀进程树 |

GPL/AGPL 两个来源**只允许读设计与行为，不复制代码**。若将来要靠它们的实现省事，唯一干净的做法是把它们编成独立进程、以 IPC 调用（聚合），不要把 GPL 目标文件链进本库。

## 1. 范围

单机多实例的 Minecraft Java 服务端托管：创建、安装、启动、停止、命令下发、日志流、状态与资源占用、备份。不做：Docker 隔离、跨节点调度、Web 面板、客户端游戏启动。

## 2. 状态机

```
STOPPED --start--> STARTING --ready--> RUNNING
RUNNING --stop--> STOPPING --exit--> STOPPED
STARTING --exit(非0)--> CRASHED
RUNNING --exit(非0)--> CRASHED
CRASHED --start--> STARTING
任意态 --forceKill--> STOPPED
```

- `STARTING` 的判定：进程存活且日志出现 `Done (` 或端口可连，二者取先到；超时（默认 120s）判 `CRASHED`。
- `STOPPED` 与 `CRASHED` 都带 `exitCode` 与最后 200 行日志，便于 UI 显示失败原因。
- 状态变化以事件流推送，UI 不轮询。

## 3. 启停时序（必须照此实现，超时全部可配）

停止：

1. 写入停止命令（默认 `stop`，可配多行；`^c` 表示发 SIGINT 而非写 stdin）
2. 等 `graceCommand`（默认 30s）内进程退出
3. 未退出 → 发 SIGTERM，等 `graceTerm`（默认 10s）
4. 仍未退出 → 记录告警，按进程树强杀（`ProcessHandle.descendants()` + `destroyForcibly()`，兜底 `kill -9`）
5. 进程退出后等 2s 再释放锁，确保文件句柄回收

启动：

1. 校验实例目录存在、`eula.txt` 为 true、jar 存在
2. 计算内存参数（按机型档位，见 §7），拼 JVM 参数
3. `ProcessBuilder` 起进程，工作目录设为实例目录，stdout/stderr 合流读取
4. 单独线程读流，避免管道缓冲区写满导致服务端卡死
5. 按 `Charset`（默认 UTF-8，可配 GBK）解码，逐行入环形缓冲（默认 2000 行）并广播

强杀一律走进程树，不只杀直接子进程——插件调用外部命令留下的孤儿进程会一直占着端口。

## 4. API 面

```kotlin
interface ServerHost {
    suspend fun create(spec: InstanceSpec): String
    suspend fun install(id: String, plan: InstallPlan, onProgress: (Float) -> Unit)
    suspend fun start(id: String)
    suspend fun stop(id: String)
    suspend fun forceKill(id: String)
    suspend fun send(id: String, line: String)
    fun status(id: String): StateFlow<InstanceState>
    fun logs(id: String): Flow<LogLine>
    fun stats(id: String): Flow<Stats>
    suspend fun backup(id: String): String
    suspend fun restore(id: String, backupId: String)
    suspend fun remove(id: String, deleteFiles: Boolean)
}
```

## 5. 目录布局

```
<filesDir>/instances/<uuid>/
  server.jar          服务端本体
  eula.txt            安装时写入 eula=true
  server.properties   端口 / motd / online-mode
  jvm.args            内存与 GC 参数（按档位生成，用户可改）
  logs/               托管日志（自身滚动，不依赖服务端配置）
  backups/<ts>.zip
```

实例清单单独存 `instances.json`（原子写：临时文件 + rename + 目录 fsync）。

## 6. 安装与版本解析

核心思路：**服务端由客户端版本派生**，而不是让用户在一个独立资源库里重新选一遍。

1. 输入客户端版本 id（启动器已有）
2. 解析该版本 json：取 `id`、`libraries` 里的 loader 标记，判定 vanilla / fabric / forge / neoforge
3. 按 loader 取对应剂型的下载地址，逐个镜像回退：
   - 官方源优先失败时切 `bmclapi2.bangbang93.com`（forge / neoforge 的 maven 路径同构，替换域名即可）
   - fabric 走 meta 接口拿 loader 与 installer
4. 下载校验 sha1，写入 `server.jar`（forge/neoforge 需先跑 installer 再取产物）
5. 写 eula 与 server.properties
6. mods 同步：把客户端 mods 目录里服务端同样需要的文件复制过去，客户端专属模组按白名单排除

镜像表只做 URL 前缀替换，不引入任何第三方代码。

## 7. Android 差异点

| 问题 | 处理 |
|---|---|
| 进程被杀 | 前台服务（Android 14 显式声明 `foregroundServiceType`）+ partial wakelock |
| Doze 冻结 | 引导加入电池优化白名单；被冻结时状态置 `SUSPENDED` 而非 `CRASHED` |
| 存储 | 实例目录只能在应用私有目录或 `getExternalFilesDir()`；SAF 的 `content://` 没有真实路径，JVM 无法 `cd`，不支持 |
| 内存档位 | 按 `ActivityManager.memoryClass` 分档：低档 1G 堆 / 中档 2G / 高档 4G，默认留 30% 给系统 |
| 无 pty | 不使用伪终端，直接管道；代价是服务端彩色输出丢失，UI 侧自行着色 |
| JRE | 需要内置精简 JRE（arm64），不能依赖用户装 Termux 或系统 Java |

## 8. 未决

- 内置 JRE 的来源与许可：需选一个允许再分发的 OpenJDK 构建（含 classpath exception），并核实其 arm64 产物可用
- 备份策略：全量 zip 还是增量；是否在停服时强制备份
- 是否支持多实例同时运行，以及内存不足时的淘汰顺序
