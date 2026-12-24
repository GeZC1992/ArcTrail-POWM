# MineLite-POWM · NVIDIA 功耗控制 / GPU power limits

- 官网打开当前币种的中英文指南。每天首次启动时静默检查 GitHub。仅有更高正式版时弹窗，任务中延后提醒。无新版或检查失败均不弹出，可随时点“更新”手动查看。仅在确认后下载正式版并校验 GitHub 报告的 SHA-256，安装至相邻新目录并打开，不覆盖原目录。
- 勾选 NVIDIA 卡才显示功耗上限。初始值取自驱动，拖动或输入瓦数，双击左侧标签重置。选择的值仅本次打开有效。请先停止同卡任务。启动测速或联网任务时应用，停止后恢复之前的上限。驱动拒绝调节时不会带着错误功耗开挖。强制结束主界面、驱动故障或断电后请自行核对功耗。
- 服务端更新检查独立于离线测速。离线使用可在更新里关闭自动检查。不提供外部热点脚本。

- Select an NVIDIA card to see the driver range and current limit. Adjust before starting. Double-click the label to reset. Changes apply only to selected GPUs when starting a job. A normal stop restores the prior limit. After forced termination or a driver failure, check the card manually. Stop other workloads on that GPU first.
- Site opens the coin guide. The daily check only prompts for a newer stable release while idle. No prompt on errors or when current. Check manually via Update. Confirm to download, validate SHA-256 and launch a newer stable release in a sibling folder. The original stays intact.

# MineLite-POWM v0.1.5 · Windows x64

**PowMachina · Mainnet / 主网** · Intel Arc / NVIDIA GeForce

Mining Made Simple · 简单挖矿

[Windows ZIP](https://github.com/GeZC1992/MineLite-POWM/releases/download/minelite-v0.1.5/MineLite-POWM-v0.1.5-windows-x64.zip) · [中文教程](https://gezc1992.github.io/ArcTrail-A770/zh/powm/#setup) · [English guide](https://gezc1992.github.io/ArcTrail-A770/powm/#setup) · [SHA-256](https://github.com/GeZC1992/MineLite-POWM/blob/main/checksums/minelite-v0.1.5/SHA256SUMS.txt)

完整解压后双击最外层的 **MineLite-POWM.exe**。点击右上角切换语言。离线测速无需钱包，联网计算收取 1% 开发者费。程序未签名，请先核对下载包的 SHA-256。

Extract the entire ZIP into a fresh folder. Open **MineLite-POWM.exe** at the top level. Use the language button at the top right. Offline benchmarks require no wallet. Online work includes a 1% developer fee. Check the ZIP checksum before running this unsigned build.



默认矿池为 stratum-1.powmachina.com:7699 · 明文 TCP / unencrypted TCP。矿池可见 IP、公开收款标识和矿机名。开发者会话可能使用另一节点。开发者配置由 CloudBase 提供，本地验证签名和有效期，联网计算每 100 批至多分配一批给 MineLite。请勿分享首次运行可能生成的本机 finality 密钥。

Intel Arc A770 16 GB 和 GeForce RTX 4080 已分别完成离线实机验证。其他 Arc A 系列可先测速，B570 和 B580 的 Xe2 支持为实验性，尚未真卡验证。不要沿用其他型号的功耗和散热设置。

## 选择显卡

在小窗勾选显卡。只用 NVIDIA 时请取消勾选 Intel。RTX 4080 使用官方 PowMachina v1.0.5 的 powm-cuda.dll。硬件位置或温度无法确认时不会切换到其他显卡。

NVIDIA 需要可用的驱动和 NVML，核心 80°C 停机。请保留默认显存频率，测试时不要同时运行 PRL 的显存锁频脚本。NVIDIA 功耗可按卡设置，频率和风扇不变。4080 真机验证还使用了本机外部热点保护，安装包不包含外部保护脚本。其他 NVIDIA 型号未实测。

## 使用方法

1. 将 ZIP 完整解压到新目录，保留 runtime 文件夹，双击 MineLite-POWM.exe。
2. 勾选显卡，调整需要的功耗上限。先停止同卡其他计算任务。
   实挖时每张卡右侧显示算力、核心温度及可用的显存温度。预热时等待第一次算力上报。传感器异常时优先显示保护状态。

3. 离线测速无需钱包，不联网、不收取费用、不产币。多张卡依次测速。
4. 点击「开始挖矿」，输入 powm1q 开头的主网公开收款地址，按回车即可启动。多卡共用一次输入。黑色窗口显示运行状态，不需要再输入确认词。点击「停止任务」结束。

## 离线测速

点确认后，每张卡目标约 50 秒，包含预热和自检。多张卡按顺序测。小窗上方显示有效计算期间的平均算力，显卡旁显示最近一个采样区间的实时算力。黑色窗口约每两秒汇总一次，可用时会显示温度、风扇转速和功耗。预热时不显示虚构算力。离线模式不连接矿池，没有有效或拒绝份额，也不产生收益。

完成后保留最后的平均算力。显卡忙碌、驱动首次编译或准备过久时会在约 56 秒请求安全停止，退出时间取决于驱动响应。有效数据不足会显示未完成。

## 费用与隐私

联网计算的开发者费为 1%，使用独立的开发者任务。用户批次与开发者批次分开统计，预估不会再次扣除 1%。矿池和网络费用另计。启动时和持续运行时每 24 小时获取签名配置，签名及网络检查保留。

只在自己的设备或获授权的设备上使用。矿池会收到公开收款信息。主程序对日志中的地址与公开 Key Hash 做遮盖。公开收款标识仍用于协议和签名配置。不要输入私钥、密码或助记词。

## 本次预估

按用户完成的计算量和官方 GPU 计算器的在线参考值累计。不使用写死的历史值。预估为工作量的统计期望，不代表已记账或已支付。参考数据不可用时显示「暂无数据」。完成统计后冻结结果，停止时可能补入最后一组有效工作量。

温度读取异常时，监控先暂停该卡的计算。每隔 1 秒重试一次，最多重试 2 次。核心和显存都恢复有效、温度和功耗检查通过后自动继续。连续 3 次读取失败则停止该卡，需手动启动。任一有效读数达到 88°C，立即按原有过热规则处理。黑色窗口会标出异常传感器和驱动返回码。

Intel 功耗滑块为 95–168 W，上限不超过驱动当前限制。双击功耗标签可恢复默认值。运行期间锁定，结束时尝试恢复原设置。Intel 核心或显存 80°C 预警。88°C 停机，满足冷却条件后最多降 10 W 重试一次。NVIDIA 调节范围由驱动提供。新版估算已做单张 A770 16 GB 短测。未做长期或多卡实机验证。

## English

Default pool · stratum-1.powmachina.com:7699 · 明文 TCP / unencrypted TCP. The pool sees your IP, public payout identifier and worker name. Developer work can use a separate endpoint. At startup and every 24 hours during online work, the miner requests signed developer settings from CloudBase and checks their signature and expiry. At most one in every 100 completed batches goes to MineLite. Keep the finality credentials created on first use private.

The Intel Arc A770 16 GB and RTX 4080 were benchmarked separately. Other Arc A-series cards should be checked with the offline benchmark first. B570 and B580 support is experimental and has no hardware validation here.

For online work use a public PowMachina mainnet address starting with powm1q.

Extract all files, keep runtime beside MineLite-POWM.exe and open the outer EXE. Select cards and stop other jobs on them. Benchmark is free and offline. To mine, enter only your public payout information and press Enter. No extra console input is needed. Use Stop to end the session. RQT is testnet only.

Live work allocates 1% to the developer. Network and pool charges are separate. The displayed estimate counts user work only, so there is no second deduction. Estimates are not payout statements. The main launcher masks payout identifiers in logs. Signed routing still uses public addresses. Never enter secrets.

If Intel temperature telemetry fails, the affected GPU pauses. The monitor retries twice at one-second intervals. Both readings and the power check must pass before work can resume. Three consecutive failures require a manual restart. A valid 88°C reading on either sensor still triggers thermal protection immediately. If a worker cannot acknowledge the pause, it is stopped and can be relaunched only after recovery.

While mining, each GPU row shows its hashrate and reported temperatures. Missing sensor values are omitted. Pause and stop messages take priority.

The GUI targets 50 seconds per GPU, including preparation. The device row shows the recent rate. The top shows the average based on completed work after warm-up. The console prints both. Multi-GPU tests run in sequence. Delayed runs request a safe stop around 56 seconds. Driver cleanup can take longer.

## Device support

RTX 4080 tested offline using PowMachina v1.0.5 CUDA. Use current drivers and NVML. The NVIDIA core cutoff is 80°C. Stop other workloads and memory locks first. The external hotspot guard used in the lab is not bundled. Other NVIDIA models remain unverified.

## CLI · 命令行

命令行选项供高级用户使用，图形界面无需这些步骤。

```powershell
.\MineLite-POWM.exe --benchmark=40s
.\MineLite-POWM.exe --thermal-status
.\MineLite-POWM.exe --fee-info
.\MineLite-POWM.exe --interactive --pool=stratum+tcp://stratum-1.powmachina.com:7699 --worker=Arc
```

## Credits / 许可

See [LICENSE](LICENSE), [NOTICE](NOTICE) and [THIRD-PARTY.txt](THIRD-PARTY.txt). Additional runtime licenses are bundled in the download. MineLite is independent of Intel, NVIDIA and the upstream projects.


File hashes inside the ZIP are in runtime/SHA256SUMS.txt. The GitHub repository contains documentation and licenses. Download the Windows ZIP from Releases for the compiled application.

安装包内的文件清单位于 runtime/SHA256SUMS.txt。请从 Releases 下载 Windows ZIP，仓库只提供说明与许可文件。