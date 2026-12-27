# OpusMC iOS 版（原 YYMC）

App 在本机起一个只绑 `127.0.0.1:8720` 的回环 HTTP 服务，`WKWebView` 从它加载随包内置的 OpusMC；页面是同源 http，`fetch` / Worker / WebAudio 正常工作，不需要 JIT 或越狱。ipa 为 **unsigned**，安装时由 Sideloadly / AltStore / 自己的证书重签。

> **v1.2.3 已发布（2026-12-27）**：内嵌 mirror `de37757`。多世界云存档（一个存档码下多世界：向导/面板列表、选中下载、单世界上传、删除单个云端世界），以及删除整个存档码（账号页原「删除账号」按钮替换为「删除存档码」，二次确认后清空云端全部世界与本机登录态，不删本机世界）。本次仍是 Windows 资源重打包，原生二进制保持旧 v1.1.2 的同一份。
>
> 下载：[YYMC.ipa](https://github.com/mdy114514mdy/yymc-ios/releases/download/v1.2.3/YYMC.ipa) · [Release 页面](https://github.com/mdy114514mdy/yymc-ios/releases/tag/v1.2.3)。旧版 v1.1.0–v1.2.2 保留在 Releases。

## v1.2.3 产物

| 项 | 值 |
|---|---|
| 文件 | `YYMC.ipa`（主屏幕显示名 `OpusMC`，Bundle ID 仍 `cn.mdy.yymc`，可执行文件仍 `YYMC`） |
| 版本 | `CFBundleShortVersionString=1.2.3`，`CFBundleVersion=7`，MinimumOSVersion 15.0，横屏全屏 |
| 大小 | **109,088,376 字节（104.0 MiB）** |
| SHA-256 | `2d526f7a1983e74fab5730a50478b11b8ebb1c19747159eaedf051472431892d` |
| 备份 | 旧 v1.1.2 在 `../_tmp/backup-before-mobile-sync-20261224/YYMC-ios-v1.1.2.ipa`，109,061,035 B，SHA-256 `bad95eb9de514103ab2835e53dadec74aefc4982a4597b164977e234af472a7e` |

## 安装（Windows + Sideloadly）

1. Sideloadly 选中设备，把 `YYMC.ipa` 拖入 IPA 框，登录 Apple ID → Start；首次需在「设置 → 通用 → VPN与设备管理」信任开发者证书。
2. 免费 Apple ID 签名 7 天到期，重签即可；免费签名重装通常清空沙盒存档。IPA 本身未签名，需在安装时让工具重签全部内容。
3. 这是资源更新包：**没有在真机或 Xcode 上重新安装复测**，只做了包结构、元数据、内嵌文件逐字节校验。

## v1.2.3 实测

| 项 | 结果 |
|---|---|
| 包结构 | 5219 条目，`zipfile.testzip()` 无坏条目，顶层只有 `Payload/`，目录 `Payload/YYMC.app/` |
| 原生二进制 | `Payload/YYMC.app/YYMC` 201,392 B，SHA-256 `52ea06339274f509…`，与旧 v1.1.2 包内文件**逐字节相同**，Mach-O magic `cffaedfe`；文件权限位保留 |
| 元数据 | `Info.plist` XML 可被 plistlib 解析：DisplayName/Name=`OpusMC`，Executable=`YYMC`，Bundle ID=`cn.mdy.yymc`，ShortVersion=`1.2.3`，Build=`7` |
| 内嵌站点 | 4854 个文件 = 5 个入口/脚本/本体 + **4849 个 m4a**（89.2 MB），逐个与最新桌面包 `site/` 比对，差异 **0** |
| 游戏本体 | `Payload/YYMC.app/site/game/OpusMC.v6.html` 50,951,979 B，SHA-256 `fe76bb2dbd7e697556bf6000cae7fbd3204452c801802882f2e1875237909cca`；含多世界云存档向导/面板、删除存档码、每3分钟脏检查同步 |
| 入口/Worker | `site/index.html` 8,572 B，SHA-256 `db3940eb…`，标题 `OpusMC 横屏版`，不注入旧 `rooms=`；`chunk_worker.js` 11,093,031 B，SHA-256 `0a5d9384…` |
| 打包方式 | `_tmp/repack_ios_ipa_cloud.py`：沿用旧 IPA 的条目权限/压缩属性与原生二进制，只替换 `Info.plist` 和变化后的 `game/OpusMC.v6.html`；新增 IPA SHA-256 见上表 |

## 网络口径

- 静态资源由原生 `LocalServer` 从 bundle `site/` 返回（支持 Range 206）。
- 新页面每次启动 `fetch('https://mdy114514mdy.us.ci/yymc-mirror/serverip.txt?...')`（HTTPS，允许跨域 `ACAO:*`），取得当前信令 `https://si.mdy114514mdy.us.ci/signal.php`，随后由页面直接向 Cloudflare 发 HTTPS POST 短轮询，建立后 WebRTC DataChannel 玩家直连。这些请求由 WKWebView 直接发出，不经过原生 `/rooms` 反代。
- 旧二进制里的 `/rooms/api/*`、`/rooms/p2p` 反代/WS 隧道代码仍在，但默认上游 `xz.honghemc.cn:8443` 已死，新游戏不再调用，`index.html` 不注入 `rooms=`。ATS 仍只额外放开本地网络；外连信令/Pages 走系统默认 HTTPS。

## 从源码重编（macOS / GitHub Actions）

完整原生重编需 Apple 工具链；Windows 上本次做的是重打包。需要重编时：

```bash
# 仓库根准备 site/（本目录 .gitignore 排除 site/，从桌面包复制）
cp -R ../yymc-desktop/site ./site
# macOS 上：xcrun swiftc arm64-apple-ios15.0 ... Sources/App.swift -> Payload/YYMC.app → zip
bash build.sh
```

`build.sh`：`xcrun --sdk iphoneos swiftc -target arm64-apple-ios15.0 -O -parse-as-library -framework UIKit/WebKit/Network/CryptoKit/Security Sources/App.swift -o YYMC`，组装 `Payload/YYMC.app/{YYMC,Info.plist,site}`，`zip -qry YYMC.ipa Payload`。CI 配置在 `.github/workflows/ios.yml`（`syntax` + `macos-15` build；本机未触发 CI）。`Sources/App.swift` 保留上一轮未提交的 Referer 改动（指向旧官方壳，仅供旧 relay 用），已随本次版本一起提交。

## 更新记录

| 版本 | 变化 |
|---|---|
| **v1.2.3** | 同步 mirror `de37757`：多世界云存档（向导/面板多世界列表、选中下载、上传选中的本机世界、删除云端世界、分页），删除整个存档码（账号页「删除存档码」二次确认）；Info 版本 1.2.3/build 7；原生二进制未改 |
| **v1.2.2** | 同步 mirror `fd4ec62` 云存档：存档码+密码、OpusCloudWizard/OpusCloudPanel、每 3 分钟无改动跳过同步、P2P 房主同步/访客跳过；Info 版本 1.2.2/build 6；原生二进制未改 |
| **v1.2.1** | 同步 mirror `05d69a9` 可靠信令：poll seq/ack 保留未确认消息、按 seq 去重、握手超时 60s；Info 版本 1.2.1/build 5；原生二进制未改 |
| **v1.2.0** | 重打包最新 mirror `d249524`：OpusMC 品牌、涂蜡铜门图标修复、用户名登录、PHP P2P + `serverip.txt` 动态信令、Cloudflare 重试；显示名改 OpusMC；`Info.plist` 版本 1.2.0/build 4；原生二进制未改 |
| v1.1.2 | 旧版：存档导出双档位 + 导入恢复玩家，内嵌改名前旧游戏（50,873,982 B，无新 P2P/动态指针） |
| v1.1.1 / v1.1.0 | 旧版：区块修复、首个设备内回环版本 |

## 已知坑

1. `@main` 所在文件不能叫 `main.swift`；本仓库用 `App.swift` + `-parse-as-library`。
2. ipa 根目录必须是 `Payload/`，否则 Sideloadly 报找不到 app。
3. `site/` 与 `*.ipa` 都被 `.gitignore` 忽略；本地已准备 `site/`，新克隆要重新从桌面包同步。
4. 免费签名 7 天、重装清沙盒；Windows 需启动 Apple Mobile Device Service 才看得到设备。
5. 本次只重打包资源，旧原生 relay 对当前联机无用；若后续要做精简原生重编，再改 `Sources/App.swift` 并走 macOS CI。
