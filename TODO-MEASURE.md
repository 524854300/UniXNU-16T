# 16T 待实测参数 + 手机操作步骤

> 本文件是**手机操作对照手册**。PC 端已准备就绪，以下步骤需要你操作手机时照着做。
> 所有命令在 `D:\m928q-9008\refs\oosexgang\platform-tools\` 目录下执行（adb/fastboot 已就位）。

---

## 一、待实测参数（按优先级）

### P0 — framebuffer 物理地址（决定屏幕能不能显示）
- **现状**：16T stock DTB 里 `memory` reg 是 `<0 0 0 0>`（bootloader 动态填），无 `cont_splash_region`。
- **占位值**：`0x9c000000`（ nabu/cepheus 的值，16T 未验证）
- **获取方法**（二选一）：
  - A. 按七层信号法启动，第 D 层会打印 `video pa=0x...`（patch 0003 从 `boot_args->Video` 读）
  - B. 临时 root 后 `cat /sys/firmware/fdt | ...` 或 TWRP 里读 `/proc/fb`
- **得到后**：更新 `board.toml` 的 `fbcon_reg` 和 CI workflow 的 `--fbcon-reg`

### P1 — userdata LBA（决定能否挂根）
- **现状**：占位用 cepheus 的 `0x7C000` / `0x1C47FFA`
- **获取方法**（进 TWRP 或已 root 的 system）：
  ```bash
  adb shell 'cat /sys/block/sda/sda16/start; cat /sys/block/sda/sda16/size'
  # 512B 扇区值 /8 = 4K LBA
  # first_lba = start/8
  # last_lba  = (start+size)/8 - 1
  ```
- 交叉验证：`fastboot getvar partition-size:userdata`

### P2 — 面板 / 触摸驱动
- 16T 屏 1080×2232，面板 IC 未知（cepheus 是 Samsung s6e3fc2x01）
- bringup 阶段先不管（内核 framebuffer console 用通用 fbcon）
- 后续进桌面才需要触控，patch 0063 (goodix) / 0071 (touch edge) 可能要调

---

## 二、手机操作步骤（按顺序）

### 步骤 0：确认连接
```bash
cd D:\m928q-9008\refs\oosexgang\platform-tools
adb devices          # 应显示 928QAEVM227CM device
adb shell getprop ro.boot.slot_suffix
```

### 步骤 1：进 fastboot
```bash
adb reboot bootloader
fastboot devices     # 确认进入 fastboot
fastboot getvar unlocked   # 确认 yes
```

### 步骤 2A：刷 payload 到 custom 分区（若走分区方案）
```bash
fastboot flash custom cust-payload.img
# 注意：16T 无 cust 分区，用 custom (/dev/block/sda15)
```
⚠️ 这一步写 `custom` 分区，不影响 Android 系统启动。

### 步骤 2B：纯 RAM 启动（推荐，不写任何分区）
```bash
fastboot boot boot.img
# boot.img 内需含 UEFI/DarwinBoot + payload（云端编译产物打包）
```

### 步骤 3：观察七层诊断信号
| 层级 | 画面 | 说明 |
|---|---|---|
| A | UEFI 菜单 | 固件正常 |
| B | DarwinBoot 日志 + 底部绿条 | 交接桩执行 |
| C | 左下角 64×32 白/绿小方块 | start.s 第一条指令执行 |
| C1–C4 | 白块上方红/绿/蓝/品红 4 条色带 | 汇编检查点 A–D |
| D | `video pa=0x... w=1080 h=2232` | **记录这里的 pa！** = framebuffer 真实地址 |
| E | 底部 20 格色块推进 | 内核逐段执行，停在第几格=卡点（8/9 间是 TTBR0→physmap 切换） |
| F | 深蓝底 + `fbcon ready: pa=0x...` | framebuffer 控制台成功 |
| G | 蓝底内核日志/panic | 后续输出可见 |

**看到第几层就截图发我，我据此判断卡点和下一步。**

### 步骤 4：退出
- 卡死：长按电源 10 秒强制重启回 Android
- 正常：重启即回 Android（RAM 启动不写盘）

---

## 三、PC 端已就绪的命令（等你给参数后我来改）

拿到 framebuffer pa 和 userdata LBA 后：
1. 我更新 `board.toml` + CI workflow 参数
2. 重新触发云端编译
3. 你下载新产物 → `fastboot boot` 验证

---

## 四、安全边界（重要）

- ✅ `fastboot boot` = 纯 RAM，重启即恢复，**不会变砖**
- ✅ `fastboot flash custom` = 只写 custom 分区，不影响 Android
- ❌ **不要**刷 `boot` / `abl` / `xbl` / `tz` 分区
- ❌ 不需要 9008（那是变砖救回才用）
- 劣质 USB 线会导致大镜像传输报 `Load Error`，换线重试
