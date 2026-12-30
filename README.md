# meowX-rust-core（历史版本）

**后续开发已迁至 [meowX-core-rs](https://github.com/mmwx-group/meowX-core-rs)。** Android 手机、Android TV、Windows 和 Linux 共用该仓库的客户端内核。

这里保留旧版本的完整提交历史。复现旧版时，请按客户端对应版本的 `core/` 子模块提交或安装包中的源码声明检出。新问题和改动请提交到[新仓库](https://github.com/mmwx-group/meowX-core-rs/issues)。

## 旧版本说明

MeowX 的跨平台 Rust 代理内核（Android / Windows / Linux）。界面在 meowX-android，以子模块方式把本仓库放在它的 `core/` 目录下：Android 打包先跑本仓库的 `build.sh` 出 aar，桌面由界面仓库的 CMake 编译本仓库的动态库、TUN 组件（`meowx-tun`）与 Windows 辅助服务（`meowx-helper`）。以 GPL-3.0 发布，见文末「许可证」。


Android 通过系统 TCP 栈处理 IPv4 和 IPv6 的 TCP（把包改写到本机监听端口，两族共用一张 NAT 表实现），IPv6 的 UDP、ICMP 及带扩展首部的包走用户态 IP 栈；TUN 没有 IPv6 地址时 IPv6 TCP 也退回用户态栈。Flutter 通过 meow_action / meow_free 调用同一个 Rust 动态库。入口为 `com.meowx.rustcore.RustTunnel`。Android 端以 `VpnService.Builder` 建立带 /30 IPv4 地址的 TUN，IPv6 开启时同时下发 /126 地址与 IPv6 路由。VPN 服务向 Rust 传入本机地址（网络字节序的 int）、MTU 和 YAML 字符串。调用方拥有原始描述符，并在 VPN 停止或授权撤销时调用 `close()`。Rust 持有 TUN 的副本和一个事件循环，每次建立出站 socket 时由 Java 调用 `VpnService.protect`，传入底层 Network 时也把 socket 绑定到它。

Android TUN 转发 IPv4 和 IPv6 的 TCP 与 UDP。IPv6 地址参与分流，支持 IPv6 分片重组及按 MTU 拆分 UDP 回包。UDP 支持入站 IPv4 分片重组，并按 TUN 的 MTU 对过大的回包分片。单个转发器最多保留 256 个 UDP 会话，每个会话可排队 128 个数据报，所有转发器共用 16 MiB 的排队负载预算。控制状态的 `udpQueueDrops` 记录队列或预算耗尽时的丢包数。支持多目标的协议按应用源端口、所选出站和当前配置复用会话。直连 Fake-IP 可在同一 UDP socket 上访问多个目标，回包还原到应用所见的地址。支持域名 UDP 的出站可把 Fake-IP 对应的域名交给节点解析。Trojan 默认先经本地 DNS 获得真实地址，再将 IP 写入 UDP 帧。节点配置显式设置 `udp-remote-dns: true` 时使用服务端解析。规则模式会跳过只支持 TCP 的普通代理节点，继续匹配后续规则。混合端口支持 SOCKS5 UDP ASSOCIATE。WireGuard 使用 BoringTun，支持 IPv4、IPv6 及双栈对端，支持 allowed-ips、PSK、reserved 与 keepalive。

| 出站 | UDP 承载 |
|---|---|
| AnyTLS、Miu v3 | UoT v2，经已认证的流传输 |
| VLESS、VMess | 长度前缀数据报或 XUDP。Vision 按 iOS 的行为拒绝 UDP/443 |
| Trojan、Snell | 协议自己的 UDP 帧，经流传输。Snell 支持 v4、v5 和 v6 的 default、unshaped、unsafe-raw |
| Mieru | SOCKS5 UDP ASSOCIATE，可走 TCP 或带可靠传输的 UDP 底层 |
| Hysteria2 | QUIC DATAGRAM，支持分片重组、Salamander、端口跳转和带宽参数 |
| xwan | QUIC DATAGRAM，与 TCP 共用一条连接。选项与 Hysteria2 相同，`obfs` 除 `salamander` 外还可以是 `aes`、`quic`、`stun`、`dtls`、`ascii`。TCP 下载由滑动窗口纠错保护 |
| Shadowsocks | 独立加密 UDP 数据报，支持 AES-GCM、ChaCha20-Poly1305 及对应的 2022 方法 |
| SOCKS5 | TCP 或 TLS 控制连接协商 UDP ASSOCIATE，再使用服务端返回的 UDP 中继地址 |

TCP 还支持 HTTP CONNECT。Shadowsocks 和 Snell v4/v5 可以使用 simple-obfs HTTP/TLS 或 ShadowTLS v3。与 iOS 一致，Shadowsocks 的 ShadowTLS 插件只承载流，Snell 的 UDP 帧可以随流穿过 ShadowTLS。启用 sing-mux 可按配置复用 TCP 和 UDP，支持 smux、yamux、h2mux 和 padding。VLESS 支持 ECH、证书固定、内层加密和 Vision。传输选项包括 WebSocket、HTTPUpgrade、gRPC、H2、HTTP 和 XHTTP（HTTP/3 支持 stream-one、stream-up、packet-up），各组合的实际互通覆盖见验收记录。

VLESS 在 TCP 上支持明文、TLS 和 REALITY。`flow: xtls-rprx-vision` 可与 TLS 或 REALITY 搭配。内层协商为 TLS 1.3 时，客户端在完整记录边界切换上行直通，下行按服务端的 Vision 命令切换。

Miu v3 使用 TLS 1.3 或 REALITY。认证绑定当前握手。普通 TCP 和 UoT v2 走 DATA 帧。双方协商 Ghost RAW 并确认内层 TLS 1.3 握手后，可在完整记录边界切换，上行还需累计发送至少 16 KiB。

同一通道可顺序传输多条流，每条流双向结束后才可复用。前置代理链和路径探测单独拨号。旧通道在首包写入前断开时可以重拨，首包已经写入任何字节就不会自动重发。

Miu v2 和 v3 的认证及帧格式不兼容。迁移时先在新端口部署 v3 服务端，再切换客户端，最后下线旧端口。

### Android VPN 和 Tailscale

Android 由界面仓库的 Gradle 配置选择 Rust VPN 后端，使用界面仓库的 scripts/build-android.sh 构建。桌面由界面仓库的 CMake（cmake/RustCore.cmake）编译和安装同一 crate。

Tailscale 节点通过 TS2021 注册，持续读取控制端网络图，匹配设备地址、获准的子网以及显式指定的退出节点。机器、节点和发现私钥通过 Android Keystore 加密落盘。已注册设备可使用同一 control-url 和 state-dir 恢复。TCP、UDP 与 IPv6 Echo 可经 WireGuard 直连或 DERP 转发。DISCO 使用对端在控制面公布的密钥验证 UDP 路径。浏览器登录链接和本机双栈地址显示在组网页。MagicDNS 按查询类型返回 A 或 AAAA。

规则支持嵌套的 select、url-test 与 fallback 组，以及优先规则、规则、全局和直连模式。url-test 和 fallback 通过组内成员发起 HTTP(S) 健康检查，支持 interval、lazy、tolerance、expected-status。load-balance 支持 round-robin、consistent-hashing、sticky-sessions 三种策略，relay 按配置里的成员顺序串成链、不能手选。内置目标有 DIRECT、REJECT、REJECT-DROP（TCP 不回应、挂到超时再断）、PASS（命中的规则当作没命中，接着往下匹配）、COMPATIBLE，`type: direct` 的节点是具名的直连出口。`tcp-concurrent` 开启时，域名解析出多个地址就同时连接、用最先连上的。喵窝的优先 IP 网段与 MagicDNS 后缀在三种模式均生效。Android 的 IPv4 VPN 在 192.0.0.53 上处理 UDP / TCP DNS。MagicDNS 使用已授权的网络图，普通 DNS 支持 UDP、带长度前缀的 TCP、DoT、DoQ，以及基于 HTTP/1.1、HTTP/2 和 HTTP/3 的 DoH。DoQ 地址使用 `quic://`，显式 HTTP/3 地址使用 `h3://`。Redir-Host 支持域名匹配，Fake-IP 使用有限期的地址映射，过滤器支持通配域名与 GeoSite。规则解析支持普通域名、域名后缀和关键词、GeoSite、GeoIP、IPv4 网段、网络与端口。配置按宽容方式读取：节点上内核没建模的键去掉并告警（涉及证书、凭据或会改变线路格式的键仍让该节点禁用），写错或不认识的规则跳过并告警，都列在订阅告警里，不让整份配置加载失败。DNS 上游可写 `rcode://name_error` 这类固定应答。`dns.cache-algorithm: arc` 时应答缓存按 ARC 淘汰（容量与缺省相同，512 条；过期的应答照旧先回旧值、后台刷新）。`dns.proxy-server-nameserver-policy` 给节点服务器的域名按域名 / `geosite:` / `rule-set:` 点名上游（写法同 nameserver-policy），没命中的用 proxy-server-nameserver；没写 proxy-server-nameserver 时只告警、不让配置加载失败。Hysteria2、WireGuard、走 UDP 的节点、XHTTP 与 dialer-proxy 出口节点的域名（含 AAAA）在命中这份策略或写了 proxy-server-nameserver 时同样经它们解析，两样都没写时用系统解析。写了 `direct-nameserver` 又设 `direct-nameserver-follow-policy: true` 时，直连解析先看 nameserver-policy，命中用它点名的上游，没命中用 direct-nameserver。已实现 age X25519 配置解密、密钥生成及国家查询。

### 规则集和外部节点集

- rule-providers 支持 inline、http、应用数据目录内的 file。文本和 YAML 支持 domain、ipcidr、classical。MRS 支持 domain 与 ipcidr。域名集区分精确匹配、一个标签的通配符、仅子域与含根域的后缀。IP 集可解析 IPv4 和 IPv6，Android TUN 可按 IP 集匹配 IPv4 和 IPv6 连接。
- RULE-SET 按配置顺序参与路由，支持组合条件、嵌套 SUB-RULE 和子表未命中后回到外层。DNS nameserver-policy 和 Fake-IP 过滤器可引用 rule-set。纯 IP 集用于流量匹配，DNS 按域名查询域名集。
- HTTP 来源首次缺缓存时加载。后续后台按 interval 复查。远端规则集更新间隔默认为一天、下限 60 秒。下载内容经过解析校验才原子替换缓存，网络断开或新内容损坏时继续使用旧版本。磁盘缓存按来源定义隔离。
- proxy-providers 支持 inline、http、应用数据目录内的 file。组通过 use、include-all、include-all-proxies、include-all-providers 引入成员。支持名称及协议筛选、重名处理、节点名称覆写。除了 Clash 节点列表，也可解析已接入协议中的常用分享链接及其 Base64 列表。可用协议和传输选项受本内核出站实现约束。
- 订阅含远端供应器时，节点页的「节点视图」提供相应的「更新节点集」及「更新规则集」。运行中可以从界面发起更新。HTTP 供应器可通过 `proxy:` 指定节点或策略组，启动首次拉取与手动、定时更新均使用所选出站。文件读取范围限定在应用数据目录内。部分分享链接和节点覆写参数尚待逐项对照。终端进程与明文 HTTP 元数据的可见性取决于入站。

Windows 和 Linux 的 TUN 由授权辅助进程管理网卡与路由，代理协议在应用进程内处理。Hysteria2、xwan、WireGuard 和 Tailscale 的 `dialer-proxy` 可选具备数据报转发能力的上游。Tailscale 的控制和 DERP 连接也遵循所选上游。WireGuard 和 Tailscale 可用于 TUN 及本地混合端口，可按 IPv6 地址选路，内层 TCP 和 UDP 支持双栈。Windows 使用当前用户的 DPAPI 保护 Tailscale 身份，Linux 使用仅当前用户可读写的状态文件。

Android 订阅默认使用 `mihomo/1.19.0 MeowX/<版本> (Android)`。启用统一延迟时，「HTTPS 延迟」复用已建连接，显示第二次 HEAD 的耗时。「真连接延迟」包含冷连接握手。

Flutter 的 GeoSite、MMDB、ASN 更新接口会校验下载内容，再原子替换并重新加载规则。主控实时通道、po0／GGY／Akile 白名单、云测速的开始、状态、取消及榜单控制动作均已接入 Rust。白名单和云测速目前使用本地服务验证。

```sh
# 地理库相关的测试读 MEOWX_GEODATA_DIR（GeoSite.dat、geoip.metadb、ASN.mmdb），缺省是 ../assets/data（作为子模块时界面仓库随包的那一份）
cargo test --locked
rustup target add aarch64-linux-android
# 订阅等请求的 User-Agent 里的应用版本由 MEOWX_APP_VERSION 传入（界面仓库打包时自动设置）
# 先设置 JAVA_HOME、ANDROID_HOME、ANDROID_NDK_HOME。使用 Android SDK 35、NDK r28 和 JDK 17。
bash build.sh
```

```sh
# 性能基准（规则匹配、记录层加密），平时不随 cargo test 跑
cargo test --release --locked bench_ -- --ignored --nocapture
# 依赖治理：许可证、来源、禁用的 crate、已知漏洞（配置见 deny.toml）
cargo deny check
# 模糊测试：规则行、分享链接、整份配置（需要 nightly 与 cargo-fuzz）
cd fuzz && cargo +nightly fuzz run config -- -max_total_time=60
```

产物为 `build/MeowRustTunnel-arm64.aar`，最低 API 28。Android 实际服务入口为界面仓库 android/app/src/rustTun/ 下的 RustTunBackend，桌面实际入口为界面仓库的 lib/clash/service.dart。

安卓 TV 版要兼容 32 位系统与安卓 6，另出一份双架构的（先 `rustup target add armv7-linux-androideabi`），产物为 `build/MeowRustTunnel-multi.aar`：

```sh
MEOWX_ANDROID_API=23 MEOWX_ANDROID_ABIS="armeabi-v7a arm64-v8a" bash build.sh
```

TV 版是原生 Kotlin，控制动作走 `RustCore.action`（JNI），不经 Dart FFI。

## 许可证

本仓库自己的代码以 GPL-3.0 发布，见 `LICENSE`。GPL-3.0 允许商用和收费。把内核或带内核的安装包发给别人时，要：

- 附上 GPL-3.0 许可证，并让对方能拿到**对应版本**的完整源码（含构建脚本）；
- 不限制对方按 GPL-3.0 继续使用、修改和分发；
- 附上第三方声明：`NOTICE.md`、`THIRD_PARTY_LICENSES.txt`、`chromium-net/LICENSE` 与 `chromium-net/licenses/`。只发二进制时也要附，客户端一般放在「开源许可」页。

naive 出站（`chromium-net/`）来自 Chromium 与 naiveproxy，可以商用，条件是保留版权声明，且不得用原作者的名义做宣传。

依赖变动后重新生成依赖的许可证汇总：

```sh
python3 scripts/third_party_licenses.py
```
