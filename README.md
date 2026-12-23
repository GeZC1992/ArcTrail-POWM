# ArcTrail-POWM · Intel Arc A and B Series

**Windows x64 · MachinaHash-G · v0.1.3**
[English guide](https://gezc1992.github.io/ArcTrail-A770/powm/) · [中文指南](https://gezc1992.github.io/ArcTrail-A770/zh/powm/) · [Releases](https://github.com/GeZC1992/ArcTrail-POWM/releases) · [中文说明](#中文说明)

[Download Windows ZIP](https://github.com/GeZC1992/ArcTrail-POWM/releases/download/v0.1.3/ArcTrail-POWM-v0.1.3-windows-x64.zip) · [SHA-256](https://raw.githubusercontent.com/GeZC1992/ArcTrail-POWM/main/checksums/v0.1.3/SHA256SUMS.txt)

An independent build based on [PowMachina v1.0.5](https://github.com/powmachina/powmachina/releases/tag/v1.0.5) with an Intel OpenCL plugin for a **single supported desktop Arc GPU**. Only the A770 16 GB has been tested in hardware. Requires the Intel OpenCL runtime with PCI bus reporting and Level Zero Sysman with core and VRAM temperature sensors and working power controls. The CPU mining lane is disabled. The GPU and monitor must identify the same adapter. Missing or ambiguous matches stop startup. Multiple matching Arc GPUs are unsupported.

The following A770 results are from the 142 W v0.1.0 build.

### Intel Arc GPU support

| Desktop GPU | Status |
|---|---|
| A770 16 GB | Pool-tested on a previous build. Results below are from that card. |
| A770 8 GB, A750, A580, A380 | Intel Arc OpenCL path. Hardware results pending. |
| B570, B580 | Experimental Xe2 SIMD16 path. Offline compilation for BMG-G21 and cross-checks on A770. No B-series hardware benchmarks yet. |

On a PC with one supported B-series GPU, use `B-series-Portable.bat` and `B-series-Xe2.bat` to compare offline. Check logs to confirm the selected path. If the driver or sensors fail, stop and check your setup. These tests do not earn coins or charge developer fees.

## Test scope

Windows x64 · A770 16 GB · 142 W cap · 100% fan set externally · RTX 4080 mining Pearl in the same PC. On December 23, 2026, 30 consecutive 30-second reports averaged **314.94 kH/s** including developer work. The first interval included startup (294.91 kH/s). The other 29 averaged 315.63 kH/s with a minimum of 314.57 kH/s. Peak core / VRAM 65°C / 84°C. User accepted / rejected 31 / 0. The plugin passed all 500 upstream GPU vectors. This 15-minute test does not establish 24/7 stability or payouts.

## Quick start

1. Only run on computers you own or administer with permission. Verify the Windows ZIP against the release SHA-256 before extracting to a new directory. Keep system protections enabled. The build is unsigned. The automatic GitHub source archives contain documentation and notices.
2. Stop competing jobs on this card, including automatic restarts. Run `Status.bat` for a read-only sensor check. Keep the DLL next to the EXE. Avoid simultaneous tuning tools.
3. Run `Benchmark-Intel.bat` for a free 60-second offline benchmark. It uses power and earns no rewards. Monitor temperatures. If fans or cooling are inadequate, stop.
4. Run `Start-Intel.bat`, read the fee notice, enter your own **public** mainnet address starting with `powm1q` and confirm with Y. Never enter a seed phrase or private key. Verify the address and user share counters. Ctrl+C stops both processes. No service or login task is installed.

## Signed developer routing · mainnet only

Run `Fee-Info.bat` to inspect the current address, pool and revision. On mining startup, on a fee query and every 24 hours during mining, the app requests [an Ed25519-signed data file](https://arctrail-fees-cloud1-d1gbnjlcj31588d51.webapps.tcloudbase.com/powm/mainnet/fee-v1.json) over HTTPS. CloudBase sees the source IP and app identifier. The request does not carry the user's wallet or mining credentials. Device status and offline tests skip the request.

Only the developer wallet and the approved developer endpoint can change. The 1% limit, user payout, user pool, device and network are controlled locally. A revision cannot move funds between networks or change the running miner's network. A new release is required for a different network.

The cache at `%LOCALAPPDATA%\ArcTrail\POWM\mainnet\fee-v1.json` is reverified before use. An invalid or older revision is rejected. When a refresh fails, the last valid policy may be used while unexpired. The miner stops if there is no valid policy. Keep all DLLs with the application.

## Fees and network

- The app schedules every 100th equal GPU batch for the developer (1% maximum). A missing or incompatible developer job skips that slot without backfill. A worker restart resets the cycle. The fee is separate from network or pool rules. Reported GPU speed includes both streams. Accepted shares are not proof of payment.
- The user session connects to `stratum-1.powmachina.com:7699` over **unencrypted TCP** for user work. The developer session can use a different approved node. The binary also permits `stratum-2.powmachina.com:7699` via CLI. The node sees the IP, worker names and public payout addresses. Use a trusted network. The miner uses the upstream local mainnet finality identity and may create it on first use. Never share the key.

## Power and cooling

- Intel pool work and benchmarking cap enabled power limits at 142 W, respecting lower settings. No fan, voltage or clock changes. The monitor attempts to restore the original limits on normal exit. Check them after a crash, forced close or power loss.
- Either core or VRAM reaching 80°C triggers a warning. The miner keeps the 100% duty setting through 86°C. Your driver can still moderate power or clocks. Check cooling before relying on sustained operation.
- At 88°C, pool work stops for 10 minutes. One retry requires cooling below 82°C on both sensors and a verified 10 W reduction, typically to 132 W. A second trip ends the session. An offline benchmark stops without thermal restart.
- The window hosts a supervisor and one compute worker. Network reconnects are independent. After a detected crash or 120 seconds without a completed batch during active work, the supervisor waits 10 seconds before retrying, up to three retries in ten minutes. Closing the supervisor ends the session.

## 中文说明

本版仅启用 POWM 主网。开挖时、查询费用时及持续运行每 24 小时通过 HTTPS 拉取 CloudBase 签名配置。服务端可见来源 IP 和程序标识。只读状态和离线测速不请求配置。用 `Fee-Info.bat` 查看当前开发者收款信息。远程只允许更新开发者钱包和获准的开发者矿池，不能调整用户收款地址、用户节点、1% 费率、显卡设置或网络。缓存每次都重新验签，拒绝降版、篡改和跨网络使用。没有有效配置时不启动或停止计算。请完整解压并保留所有 DLL。

支持桌面 A770、A750、A580、A380，新增 B570 和 B580 实验支持。B 系列采用 Xe2 SIMD16 路径，已做 BMG-G21 离线编译及 A770 交叉验证，尚无 B 系列真卡数据。可用 `B-series-Portable.bat` 和 `B-series-Xe2.bat` 做离线对照，查看日志确认内核。

这是基于 PowMachina v1.0.5 的独立 Windows x64 版本，使用 Intel OpenCL 插件，只挖 GPU 通道。仅实测桌面 A770 16 GB。下方实测使用 v0.1.0 的 142 W 版。需要驱动支持 OpenCL 查询 PCI 地址、Level Zero 温度和功耗读写。找不到唯一匹配的锐炫独显，或温控与计算设备不匹配时停止启动。

2026 年 12 月 23 日实池测试，功耗上限 142 W，外部控制风扇 100%，同机 RTX 4080 同时挖 Pearl。15 分钟共 30 段，含开发者批次平均 **314.94 kH/s**。首段含启动，平均 294.91 kH/s，之后 29 段平均 315.63 kH/s，最低 314.57 kH/s。核心最高 65°C，显存最高 84°C。用户份额接受 31，拒绝 0。插件通过官方 500 组 GPU 测试。未验证全天稳定性或实际到账。

1. 仅在自有或获授权的设备运行。核对发布页 SHA-256 后解压 Windows ZIP，保留系统安全防护。本版未签名。停止同卡其他工作和自动拉起任务，避免调参工具同时写功耗。
2. `Status.bat` 只读检查，`Benchmark-Intel.bat` 离线测速 60 秒，耗电、免费、不产币。程序不接管风扇，请自行检查散热。
3. 双击 `Start-Intel.bat`，阅读费用说明，输入自己的 `powm1q` 主网公开收款地址并按 Y 确认。切勿输入私钥、密码或助记词。按 Ctrl+C 停止。没有开机自启和后台服务。
4. 每 100 个等量批次中至多 1 个用于开发者，错过不补扣，进程重启重新计数。算力统计含开发者批次，网络和矿池规则另计。开发者收款信息见启动提示或 Fee-Info.bat。默认节点 `stratum-1.powmachina.com:7699`，用户和开发者分开登录。TCP 明文传输，节点可见 IP、矿机名和公开地址。沿用上游本机 finality 身份，首次使用可能创建本地密钥，切勿分享。
5. 默认功耗上限 142 W，保留更低限额。核心或显存 80°C 提醒，86°C 仍保持 100% 计算负载，驱动仍可调节功耗和频率。首次达到 88°C 停机冷却 10 分钟，确认双温都低于 82°C、限额可安全降低 10 W（通常到 132 W）并读回后重启一次。再次过热要手动启动。正常退出尝试恢复功耗，异常退出请自行检查。
6. 网络断开自动重连。计算进程崩溃或有任务但连续 120 秒无完成批次时，等待 10 秒重试，10 分钟内最多 3 次。手动关闭监控窗口后不会自动启动。

## Distribution

Independent of Intel and PowMachina. See LICENSE, NOTICE and THIRD-PARTY.txt. The optimized plugin source is private. Never upload wallet files, private keys or unredacted logs when reporting issues.

Extract into a new folder. Update the Intel graphics driver if OpenCL IL loading fails. This build does not load .cl files.

请解压到新目录。此版本使用预编译的 SPIR-V 内核，遇到 OpenCL IL 加载错误时请更新 Intel 显卡驱动。
