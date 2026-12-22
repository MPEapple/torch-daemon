# torch-daemon

把 MCSManager 的 Daemon 塞进 Android，给 TorchLauncher 一个能直接调用的本地控制面。

只做适配层——不重写面板，不 fork 上游那套 60 MB 的 Vue 前端。

## 为什么要单独开一个仓

上游 MCSManager 5 千星、日更，Panel + Daemon 双仓联动，还带多用户、分布式节点、权限组。这些在手机上全是负担：一个用户、一台设备、最多开两三个服。

fork 整站的代价是每次跟进上游都要解一遍合并冲突，而这些冲突集中在 `android/` 这一层根本没碰过的代码里。所以这里只装三样东西：适配层、桥接客户端、约定文档。

## 范围

| 层 | 做什么 |
|---|---|
| Termux 侧 | 环境探测（node 版本、CPU 架构、存储权限）、`apikey` 生成与落盘、前台 wakelock 保活、开机自启 |
| 启动器侧 | Kotlin client：REST + WebSocket，实例列表 / 启停 / 命令下发 / 日志流，断线重连与背压 |
| 约定 | 默认端口、数据目录、错误码映射、日志帧格式（一行 JSON，含 `ts`、`stream`、`raw`） |

## 明确不做

- **不打包 Termux**。Termux 本体 GPL-3.0，它的二进制进了 APK 就是传染路径。只做「检测到用户自装 Termux → Intent 唤起 → 在里面跑 node」，进程隔离，不链接 GPL 代码。
- **不做 Docker 隔离**。手机上跑不动，Pterodactyl 那套 Wings 路线直接放弃。
- **不复刻面板 UI**。手机屏幕只留实例卡片和控制台，配置项留在文件里。

## 协议边界

- 本项目：Apache-2.0，可闭源商用，保留版权与 NOTICE 即可。
- 上游 MCSManager / Daemon：Apache-2.0，`NOTICE` 随发行包携带。
- Termux：GPL-3.0，仅作为外部执行环境被调用，不分发其二进制，不静态链接。

## 里程碑

- **M0** 环境探测 + 手动拉起 Daemon，能开起一个原版服并连进去
- **M1** 启动器 client 打通实例列表与日志流
- **M2** 保活、开机自启、崩溃后按次数上限重启
- **M3** 性能档位：按机型给 JVM 堆/GC 分档，限制 Daemon 自身内存上限

## 目录规划

```
android/    前台服务、Intent 唤起、存储权限、wakelock
runtime/    Termux 环境探测、node 与 apikey 生命周期
bridge/     Kotlin client（REST + WebSocket）
docs/       端口与路径约定、错误码、日志帧、与 torch-server 的职责边界
```

## 与 torch-server 的边界

`torch-server` 继续管联机大厅与陶瓦隧道；`torch-daemon` 只管本机实例的进程与 I/O。两者不互相依赖，启动器按场景选用。
