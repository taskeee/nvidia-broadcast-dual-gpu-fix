# NVIDIA Broadcast dual-GPU fix · 双显卡启动报错排查

[![License: MIT + NO CLAUDE](https://img.shields.io/badge/License-MIT%20%2B%20NO%20CLAUDE-red.svg)](LICENSE.md)

**“NVIDIA Broadcast needs to be updated to work with your new hardware configuration.”**  
**“NVIDIA Broadcast 需要更新才能与您的新硬件配置一起使用。”**

[中文排查](#zh) · [English guide](#en) · [Evidence / 实测](#evidence) · [Sources / 来源](#sources)

Independent field report, not an NVIDIA release. 本仓库原创内容采用 [MIT + NO CLAUDE (MITNC-1.0)](LICENSE.md)。

<a id="zh"></a>
## 中文排查

**先看 Broadcast 选了哪张卡，再决定要不要检查 NGX。** 我们这台机器装的是正确的 Ampere 离线包。软件已装好，报错出现在启动阶段。仅换到 RTX 卡，错误还在；让 NVIDIA NGX 能正常查询本地模型后，才进入主界面。整个过程没换显示驱动，也没禁用计算卡。

实测环境：Windows 11，Broadcast 2.3.0（71988672），RTX 3080 Ti + Tesla V100 32 GB，驱动 581.80。**这是一个案例，不是所有 `-7513` 报错的通用答案。** 如果安装器还没装完，或机器没有受支持的 RTX 卡，请先查 [NVIDIA 的系统要求](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-app/faq/)。

### 1. 查看日志，判断从哪里开始

在资源管理器地址栏粘贴 `%ProgramData%\NVIDIA Corporation\NVIDIA Broadcast\logs`，打开最近一次启动产生的 `NvBroadcastClientCore_log_*_info.txt`。每次测试都看**新**日志。

| 日志或现象 | 下一步 |
|---|---|
| `CUDA deviceGPU name` 或 `activeGPU:` 指向计算卡，或 `Failed to get gpu cuda device index` 提到 RTX | 先做第 2 步。CUDA 里的 `index = 0` 不一定是系统里的 0 号卡，要看型号。 |
| 已选中 RTX，仍出现 `OTAGetPath`、`[OTAU]Error -2`、`OTA validation failed`，本例最终为 `Overall Status: -7513` | 做第 3 步，只读检查开关。 |
| `Overall Status: 0`，主界面和降噪正常 | 到此为止，不改注册表。 |

### 2. 只给 Broadcast 指定 RTX，不改其他 AI 程序

从系统托盘**完全退出** Broadcast。打开新的命令提示符（`cmd.exe`，不是 PowerShell），运行 `nvidia-smi -L`，复制 RTX 那行括号内从 `GPU-` 开始的完整 UUID。不要复制 Tesla 的编号。把下面的 `GPU-REPLACE-ME` 整段替换掉，再执行：

```bat
set "CUDA_VISIBLE_DEVICES=GPU-REPLACE-ME"
start "" "%ProgramFiles%\NVIDIA Corporation\NVIDIA Broadcast\NVIDIA Broadcast.exe"
```

关闭这个命令窗口即可。`set` 只作用于这个命令窗口及之后由它启动的进程，**不要用 `setx`**。如果这样能打开，跳过第 3 步。要长期使用，可把替换好的两行保存为自己的 `.cmd` 文件，关闭 Broadcast 自带的登录启动，改从该文件启动。否则原版可能先运行，之后双击只会唤起那个旧实例。

### 3. 仅当 RTX 选对、模型路径仍失败时，检查 NGX

下面的命令只读。查询不到该值，或值已经是 `0x1`，**不要新建、删除或反复修改它**。这与本案例的第二个条件不同。

```bat
reg query "HKLM\SOFTWARE\NVIDIA Corporation\Global\NGXCore" /v EnableOTA /reg:64
```

**仅当现有类型为 `REG_DWORD`、值为 `0x0`，且你有权开启联网时**：记录原值，在注册表编辑器中找到上面路径（`HKLM` 即 `HKEY_LOCAL_MACHINE`），只把 `EnableOTA` 从 `0` 改成 `1`。这需要管理员权限，允许**全机** NVIDIA NGX 联系 `ngx.download.nvidia.com` 获取组件，不是只针对 Broadcast 的开关。若单位策略或离线要求禁止，请停在这里。不要更改驱动路径、权限或其他键值。

再次从托盘退出，再按第 2 步启动。确认日志选中 RTX，主界面能选麦克风，开启一次“噪音消除”检查效果是否成功加载。**回退**：若无效或不愿保持联网，退出应用，将之前为 `0` 的 `EnableOTA` 恢复成 `0`；不再用选卡命令启动即可撤销临时选卡。若调整过登录启动，也要恢复原设置。

<a id="en"></a>
## English guide

**Check the GPU name first. Only investigate NGX if the right RTX GPU is already selected and model lookup still fails.** This was a startup error after a successful offline installation, not an installer failure. We kept both GPUs enabled and did not change display drivers.

Tested on one Windows 11 machine: Broadcast 2.3.0 (71988672), Ampere offline installer, GeForce RTX 3080 Ti + Tesla V100 32 GB, driver 581.80. This is not a universal fix for `-7513` and does not make a V100 a supported Broadcast GPU. Check [NVIDIA's system requirements](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-app/faq/) first.

### 1. Identify the failing stage

Open `%ProgramData%\NVIDIA Corporation\NVIDIA Broadcast\logs` in Explorer. Check the newest `NvBroadcastClientCore_log_*_info.txt` **after each launch**.

- Wrong `CUDA deviceGPU name` / `activeGPU:` or `Failed to get gpu cuda device index` for the RTX? Try step 2. CUDA can renumber visible devices, so compare names, not just `index = 0`.
- Correct RTX, but `OTAGetPath`, `[OTAU]Error -2` or `OTA validation failed` followed by `Overall Status: -7513`? Check step 3.
- If the UI opens and effects work, stop. Do not change the registry.

### 2. Select the RTX GPU for this launch only

Quit Broadcast completely from the notification area. Open a fresh **Command Prompt** (`cmd.exe`, not PowerShell). Run `nvidia-smi -L`. Copy the entire UUID starting with `GPU-` for your **RTX** card. Replace the whole `GPU-REPLACE-ME` placeholder below before running:

```bat
set "CUDA_VISIBLE_DEVICES=GPU-REPLACE-ME"
start "" "%ProgramFiles%\NVIDIA Corporation\NVIDIA Broadcast\NVIDIA Broadcast.exe"
```

Close that prompt. `set` affects this shell and new child processes only. **Do not use `setx`** or change the global CUDA configuration. If it works, skip step 3. For reuse, save the two edited lines in a local `.cmd` file. Disable Broadcast's built-in login launch if it starts the wrong instance first; an existing instance will not inherit a new GPU selection.

### 3. Check NGX only if the RTX is selected but model lookup fails

This query is read-only. If the value is missing or already `0x1`, **do not create, delete or toggle it**. That is not the second condition tested here.

```bat
reg query "HKLM\SOFTWARE\NVIDIA Corporation\Global\NGXCore" /v EnableOTA /reg:64
```

**Only if the existing value is `REG_DWORD 0x0` and network access is permitted:** note the original value. In Registry Editor, navigate to the key above (`HKLM` means `HKEY_LOCAL_MACHINE`) and change only `EnableOTA` from `0` to `1`. This requires administrator rights and allows **system-wide** NVIDIA NGX requests to `ngx.download.nvidia.com` for components. It is not scoped to Broadcast. Do not override managed or offline policies. Do not edit driver paths or permissions.

Quit Broadcast and repeat step 2. Check the RTX name, open the microphone panel and test Noise Removal. **Rollback:** if it does not help or the network setting is unwanted, exit Broadcast and restore the original `0`. Launch normally to drop the per-process override. Restore the original login setting if you changed it.

<a id="evidence"></a>
## Evidence / 实测

| Test / 测试 | Result / 结果 |
|---|---|
| Original CUDA visibility / 原默认设置 | Only the Tesla V100 was visible to CUDA. Broadcast could not resolve the RTX CUDA index. |
| RTX UUID only, `EnableOTA=0` | `activeGPU: NVIDIA GeForce RTX 3080 Ti` · `Overall Status: -7513` |
| NVIDIA updater's local `getpath` query for `nvbcast` | `0`: exit 1, no path. `1`: exit 0, returned the installed model directory. The setting was reverted to `0` before the final test. |
| RTX UUID + `EnableOTA=1` | Video and audio validation passed. `MTC Core initialized. Overall Status: 0`. Foreground and background launches both worked. |
| Microphone Noise Removal / 麦克风降噪 | `denoiser_48k` loaded; 5.1 seconds of audio processed. The switch was restored to off. No subjective quality test or camera effect test. |
| Separate CUDA process / 独立计算进程 | Default CUDA visibility still selected the V100. A 4 KiB device memory write and readback passed with Broadcast running. |

The tested launcher set the RTX UUID before starting the official app. The `cmd.exe` example shows the same process-scoped setting without distributing a machine-specific executable. Please redact UUIDs, account names and device IDs before sharing logs.

<a id="sources"></a>
## Sources & credit / 参考与致谢

- [NVIDIA forum: Multi-GPU Support](https://www.nvidia.com/en-us/geforce/forums/broadcasting/18/583883/multi-gpu-support/?topicPage=1%2F) — honsontran previously demonstrated a per-launch CUDA override in Broadcast 2.1.0. The GPU selection technique is not new.
- [NVIDIA: CUDA_VISIBLE_DEVICES](https://docs.nvidia.com/deploy/topics/topic_5_2_1.html) — GPU identifiers, UUIDs and device renumbering.
- [NVIDIA: Windows vGPU NGX registry setting](https://docs.nvidia.com/vgpu/latest/known-issues/bug-4031840-windows-driver-calls-ngx-download-nvidia-com.html) — documents network behavior, **not** a general Broadcast fix. The local model lookup results above are observations from this machine.

Original material is licensed under [MITNC-1.0](LICENSE.md) ([license source](https://github.com/the-shop/mitnc)). Third-party materials retain their original terms. No NVIDIA drivers, models, binaries or raw logs are included.
