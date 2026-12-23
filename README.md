# ArcTrail POWM · Intel Arc A770

**Windows x64 · MachinaHash-G · v0.1.0**  
[English guide](https://gezc1992.github.io/ArcTrail-A770/powm/) · [中文指南](https://gezc1992.github.io/ArcTrail-A770/zh/powm/) · [Releases](https://github.com/GeZC1992/ArcTrail-POWM/releases) · [中文说明](#中文说明)

An independent build based on [PowMachina v1.0.5](https://github.com/powmachina/powmachina/releases/tag/v1.0.5) with an Intel OpenCL plugin for a **single desktop Arc A770**. Only the 16 GB model has been tested. Requires the Intel OpenCL runtime with PCI bus reporting and Level Zero Sysman with core and VRAM temperature sensors and working power controls. The CPU mining lane is disabled. The GPU and monitor must identify the same adapter. Missing or ambiguous matches stop startup. A second A770 is unsupported.

The startup label `[142W trial]` identifies the exact build used for this release test.

## Test scope

Windows x64 · A770 16 GB · 142 W cap · 100% fan set externally · RTX 4080 mining Pearl in the same PC. On December 23, 2026, 30 consecutive 30-second reports averaged **314.94 kH/s** including developer work. The first interval included startup (294.91 kH/s). The other 29 averaged 315.63 kH/s with a minimum of 314.57 kH/s. Peak core / VRAM 65°C / 84°C. User accepted / rejected 31 / 0. The plugin passed all 500 upstream GPU vectors. This 15-minute test does not establish 24/7 stability or payouts.

## Quick start

1. Only run on computers you own or administer with permission. Verify the Windows ZIP against the release SHA-256 before extracting to a new directory. Keep system protections enabled. The build is unsigned. The automatic GitHub source archives contain documentation and notices.
2. Stop competing jobs on this card, including automatic restarts. Run `Status.bat` for a read-only sensor check. Keep the DLL next to the EXE. Avoid simultaneous tuning tools.
3. Run `Benchmark-Intel.bat` for a free 60-second offline benchmark. It uses power and earns no rewards. Monitor temperatures. If fans or cooling are inadequate, stop.
4. Run `Start-Intel.bat`, read the fee notice, enter your own **public** mainnet address starting with `powm1q` and confirm with Y. Never enter a seed phrase or private key. Verify the address and user share counters. Ctrl+C stops both processes. No service or login task is installed.

## Fees and network

- The app schedules every 100th equal GPU batch for the developer (1% maximum). A missing or incompatible developer job skips that slot without backfill. A worker restart resets the cycle. The fee is separate from network or pool rules. Reported GPU speed includes both streams. Accepted shares are not proof of payment.
- Developer address shown at startup: `powm1qxjt840up032tr34szfuyvuptvysml5jh6an5qw5kk4u2vze7whwq9recd7`. The launcher connects to `stratum-1.powmachina.com:7699` over **unencrypted TCP** with separate user and developer logins. The binary also permits `stratum-2.powmachina.com:7699` via CLI. The node sees the IP, worker names and public payout addresses. Use a trusted network. The miner uses the upstream local mainnet finality identity and may create it on first use. Never share the key.

## Power and cooling

- Intel pool work and benchmarking cap enabled power limits at 142 W, respecting lower settings. No fan, voltage or clock changes. The monitor attempts to restore the original limits on normal exit. Check them after a crash, forced close or power loss.
- Either core or VRAM reaching 80°C triggers a warning. The miner keeps the 100% duty setting through 86°C. Your driver can still moderate power or clocks. Check cooling before relying on sustained operation.
- At 88°C, pool work stops for 10 minutes. One retry requires cooling below 82°C on both sensors and a verified 10 W reduction, typically to 132 W. A second trip ends the session. An offline benchmark stops without thermal restart.
- The window hosts a supervisor and one compute worker. Network reconnects are independent. After a detected crash or 120 seconds without a completed batch during active work, the supervisor waits 10 seconds before retrying, up to three retries in ten minutes. Closing the supervisor ends the session.

## 中文说明

这是基于 PowMachina v1.0.5 的独立 Windows x64 版本，使用 Intel OpenCL 插件，只挖 GPU 通道。仅实测桌面 A770 16 GB。启动时的 `[142W trial]` 是本次实池测试原包的标记。需要驱动支持 OpenCL 查询 PCI 地址、Level Zero 温度和功耗读写。找不到唯一匹配的 A770，或温控与计算设备不匹配时停止启动。

2026 年 12 月 23 日实池测试，功耗上限 142 W，外部控制风扇 100%，同机 RTX 4080 同时挖 Pearl。15 分钟共 30 段，含开发者批次平均 **314.94 kH/s**。首段含启动，平均 294.91 kH/s，之后 29 段平均 315.63 kH/s，最低 314.57 kH/s。核心最高 65°C，显存最高 84°C。用户份额接受 31，拒绝 0。插件通过官方 500 组 GPU 测试。未验证全天稳定性或实际到账。

1. 仅在自有或获授权的设备运行。核对发布页 SHA-256 后解压 Windows ZIP，保留系统安全防护。本版未签名。停止同卡其他工作和自动拉起任务，避免调参工具同时写功耗。
2. `Status.bat` 只读检查，`Benchmark-Intel.bat` 离线测速 60 秒，耗电、免费、不产币。程序不接管风扇，请自行检查散热。
3. 双击 `Start-Intel.bat`，阅读费用说明，输入自己的 `powm1q` 主网公开收款地址并按 Y 确认。切勿输入私钥、密码或助记词。按 Ctrl+C 停止。没有开机自启和后台服务。
4. 每 100 个等量批次中至多 1 个用于开发者，错过不补扣，进程重启重新计数。算力统计含开发者批次，网络和矿池规则另计。开发者公开地址见启动提示及上文。默认节点 `stratum-1.powmachina.com:7699`，用户和开发者分开登录。TCP 明文传输，节点可见 IP、矿机名和公开地址。沿用上游本机 finality 身份，首次使用可能创建本地密钥，切勿分享。
5. 默认功耗上限 142 W，保留更低限额。核心或显存 80°C 提醒，86°C 仍保持 100% 计算负载，驱动仍可调节功耗和频率。首次达到 88°C 停机冷却 10 分钟，确认双温都低于 82°C、限额可安全降低 10 W（通常到 132 W）并读回后重启一次。再次过热要手动启动。正常退出尝试恢复功耗，异常退出请自行检查。
6. 网络断开自动重连。计算进程崩溃或有任务但连续 120 秒无完成批次时，等待 10 秒重试，10 分钟内最多 3 次。手动关闭监控窗口后不会自动启动。

## Distribution

Independent of Intel and PowMachina. See LICENSE, NOTICE and THIRD-PARTY.txt. The optimized plugin source is private. Never upload wallet files, private keys or unredacted logs when reporting issues.
