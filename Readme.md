# GwmKey & BearKit（iOS Scripting PRO 桌面小组件套件）

> **当前版本**：**GwmKey v7.9**（独立车控纯净版） · **BearKit v5.8**（10 合 1 聚合看板纯净版）  
> **运行环境**：iOS **Scripting PRO** · 零 npm 依赖 · 无需自建云服务器 · 纯本地 Keychain 凭据存储

本仓库包含两套面向 iOS **Scripting PRO** 的透明桌面小组件与后台管理脚本，可根据使用场景任选其一安装（两者可独立运行，车控核心能力保持 1:1 同步）：

| 发行包 | 当前版本 | 定位与适用人群 | 核心包含内容 |
| :--- | :---: | :--- | :--- |
| **`GwmKey.zip`** | **v7.9** | 专注长城汽车（坦克 300 燃油版等）的轻量独立车控脚本 | 全尺寸车控小组件（小/中/大/超大）+ 控制中心/锁屏快捷控件 + 独立车控后台、行程统计与诊断日志 |
| **`BearKit.zip`** | **v5.8** | 一站式全能桌面看板与车控中心 | 内置完整 **GwmKey v7.9** 车控 + 跨模块「通用参数设置」中心 + 天气、通勤限行、日历 IP、启动台（Launch）、QuanX、国家电网、移动/电信、油价、全能聚合看板共 **10 款组件** |

---

## 一、GwmKey（v7.9）— 长城汽车中国区直连车控

完整实现长城汽车中国大陆区直连协议（**手机号 + 短信验证码登录**、G-App AES-256-CBC 加密信封与动态签名、**仙豆 BeanTech / GWM Cloud T5 / 四维 NavInfo** 多平台会话与指令通道）。

### 1. 桌面大号（4×4）全景 HUD
- **紧凑双行顶栏**：首行展示车名、车锁/运行状态胶囊及右侧统一交互反馈槽（刷新结果 / 防误触确认 / 执行进度）；次行展示高德逆地理中文地址（自动补全栋/幢/号后缀，点击直达高德地图）与右侧常驻 **4 柱阶梯 4G 信号 + 车机在线/休眠** 徽章。
- **等高双玻璃仪表卡（66pt）**：
  - **左卡（2×3 全中文字段）**：`续航`、`剩油`、`满油需`（结合实时油价估算加满费用）、`车内`、`电瓶`、`里程`，等宽粗体排版。
  - **右卡（经典竖排底盘四轮胎压）**：四轮胎压（`bar`）与胎温（`℃`），异常自动标红/橙，支持点击刷新。
- **1.24× 放大透视车身 + 1:1 精准四区热区**：
  - 自动裁去透明留白并收紧顶部边界防误触，四区精准对齐实车结构：左上机盖（**远程启动/熄火**）、左下大灯（**寻车闪灯鸣笛**）、右上车窗（**开窗通风/一键关窗**）、右下车门（**解锁/上锁**）。
  - **高区分度远近光视觉**：近光暖白金短距下倾光束 + 绿色 `近光` 徽章；远光高亮电光蓝长距光束 + 蓝色 `远光` 徽章，与琥珀橙寻车闪灯一眼区分。
- **底部 5 枚快捷按键**：`降温`、`升温`、`方向盘`、`换气`、`刷新`；一键升温/降温成功后立即同步方向盘加热、座椅加热/通风、前除霜、空调与发动机运行态。

### 2. 全尺寸、控制中心与实车可靠性
- **多入口全覆盖**：支持小号（2×2）、中号（4×2）、大号（4×4）、超大号全功能驾驶舱，以及适配 Scripting 3.3.0 `tint` 语义动态配色的 iOS 控制中心与锁屏控件。
- **真实车况零伪造 & 锁态三态化**：解耦实车与演示数据，`tboxState` 只认云端实测；车锁状态采用 `true / false / null` 三态模型，无快照或字段缺失时明确显示中性「锁态未知 / 待刷新」并支持点击刷新，绝不假报「已上锁」；自动区分正常行车与远程启动倒计时，`28.5s / 4-pass` 尾段抢救与冷唤醒无损实车核对。
- **26 项逐功能防误触**：全部 26 项远控指令支持独立开关二次确认与快捷预设，接入 `presentTimeline` 实现待确认态零唤醒自动回常态。

---

## 二、BearKit（v5.8）— 10 合 1 聚合桌面看板

通过桌面长按 **「编辑小组件 → 参数」** 自由切换 10 大模块，未启用的组件与重型设置页全部按需懒加载，严控 iOS WidgetKit 内存占用。

### 1. 支持的小组件参数与尺寸

| 参数（支持中英文） | 展示模块 | 支持尺寸 |
| :--- | :--- | :--- |
| `car` / `gwm` / `车辆` | 车辆组件（1:1 同步 GwmKey v7.9） | 小号 / 中号 / 大号 / 超大号 |
| `weather` / `天气` | 天气预报（实况、参数化温差曲线、节气/黄历、AQI） | 中号 / 大号 |
| `commute` / `通勤` | 实时通勤 HUD + 成都当日限行 + 常用导航 + 快捷直开 | 中号（4×2） |
| `calip` / `ip` / `日历` | 日历与网络 IP 信息 | 中号 |
| `launch` / `启动台` / `launch:profile=<名称>` | 启动台（自定义 App / 文件夹 / 快捷按钮 / 多方案） | 小号 / 中号 / 大号 |
| `qx` / `quanx` / `圈x` | Quantumult X 流量与策略状态 | 中号 |
| `sgcc` / `电网` / `电费` | 国家电网电费、余额与月度季节阶梯 | 中号 |
| `carrier` / `移动` / `电信` | 中国移动 / 中国电信余量 | 中号 |
| `oil` / `油价` | 实时油价与调价预测 | 中号 |
| `hub` / `all` / `信息` | 全能信息聚合看板 | 大号 / 超大号 |

> **默认规则**：参数留空时，大号 / 超大号默认展示「全能信息看板」，小号 / 中号默认展示「车辆组件」。

### 2. 核心模块亮点
- **启动台（`launch`）**：支持自定义应用图标、文件夹、快捷脚本按钮、多桌面配置方案（`launch:profile=<名称>`）与 iCloud 同步；内置 5,198 条离线锤子图标库（无损瘦身 `-131 KB`，中文/英文/拼音/首字母毫秒检索），设置页 `LaunchAppView` 动态懒加载（主入口静态包直降 `22.3%`）。
- **天气预报（`weather`）**：彩云实况、分钟级降水、节气/黄历与 AQI；温差曲线支持参数化步长（`1 / 2 / 3 / 4 / 6 / 12` 小时可选，默认 `2` 小时 = 12 小时趋势窗口）。
- **通勤助手（`commute`）**：4×2 三列全高布局，左列实时通勤耗时/拥堵路段 + 成都三源实时限行（法定节假日、调休、重污染预警与本车通行状态），中列 3 个常用地点一键导航，右列 2 枚快捷直开卡片。
- **跨模块通用参数设置中心**：在「参数」Tab 顶部新增统一配置入口，一次填写**高德 Web 服务 Key**、**彩云天气 Key**、**默认城市与经纬度**，自动同步至通勤助手、天气预报与车控定位三大模块，全部存入本机私有存储，升级覆盖纯净版不丢失。
- **国家电网与信息中枢（`sgcc` / `qx` / `carrier` / `oil` / `hub`）**：国网支持月度季节阶梯（默认成都/四川电网 2026 标准：夏季 7–9 月 260/460 度、非夏季 180/280 度）；四大统一后台分页（「车辆 / 看板 / 参数 / 系统」）集中管理参数、刷新配额与白名单脱敏备份中心。

---

## 三、快速上手与 API Key 配置

开源纯净版已清空全部个人 API Key、账号凭据与隐私信息，按需导入配置即可：

1. **导入脚本**：下载 `GwmKey.zip` 或 `BearKit.zip`（均已统一为纯净版命名，零个人隐私硬编码），解压后导入 iOS **Scripting PRO** App。
2. **通用参数与 API Key 配置（无需改代码）**：
   - **BearKit**：进入底部 **「参数」Tab → 顶部「通用参数设置（跨模块共享）」**，一次填写**高德 Web Key**（通勤必填，天气/车控选填；天气与车控留空时自动回退 iOS 系统原生定位解析）、**彩云天气 Key**（天气必填）及默认城市/坐标，点击「保存并同步全部模块」即可自动同步至天气、通勤与车控。
   - **独立版 GwmKey**：进入 **「账号与设置 → 高德定位 Key（选填）」** 即可在界面内完成配置，留空自动回退系统定位。
3. **车辆账号登录**（GwmKey 与 BearKit 通用）：
   - 进入 **「账号与设置」**，输入中国大陆手机号（建议使用**副手机号**并在官方坦克 App 中共享控车权限，避免与官方 App 互踢下线）。
   - 点击 **「1. 获取验证码」** → 输入短信验证码完成登录（若提示风控码 `1013`，先在官方坦克 App 完成一次登录校验再重试）。
   - 进入 **「BeanTech 安全码 → 输入 6 位 PIN 本地生成」** 一键完成 64 位安全码生成、钥匙串写入与云端校验（也支持手动粘贴或离线脚本兜底，见下方第四节）。
4. **添加桌面小组件**：返回主屏幕添加 Scripting 小组件；使用 BearKit 时长按「编辑小组件」填入对应模块参数即可。

---

## 四、BeanTech 64 位安全码生成指南（免抓包）

### 1. 为什么需要离线生成？
仙豆（BeanTech）平台执行车锁、车窗、远程启停等敏感远控指令前，会向 `/app-api/api/v1.0/vehicle/security/auth` 提交 `securityPwd` 以换取短效 `securityToken`。该字段并不是普通的明文 MD5 或常规 AES，而是通过长城官方 Android 客户端内置的 **ARM64 白盒加密库**（`beantech_lock_encoder.bin`，SHA-256：`741c5d031404643b18b8d3efb8e42715a58e4875bcf9071a213313a9c678f687`）生成的：

1. 将你的 **6 位数字控车 PIN** 先计算 32 位小写 `MD5` 十六进制字符串；
2. 读取 `beantech_lock_encoder.bin` 前 16 字节作为 CBC IV，其余字节作为 ARM64 白盒加密代码段；
3. 使用 **Unicorn Engine**（`unicorn==2.1.4`）在隔离沙盒内存中模拟执行该 ARM64 函数，输出 **48 字节**密文；
4. 将 48 字节密文进行标准 Base64 编码，得到最终 **64 位 Base64 安全码**（正则：`^[A-Za-z0-9+/]{64}$`）。

> **现已支持手机端一键本地生成（v7.8 / v5.7+，v7.9 / v5.8 进一步加固）**：在脚本后台「账号与设置 → BeanTech 安全码 → 输入 6 位 PIN 本地生成」中，内置纯 TypeScript ARM64 子集解释器可在手机本地约 25–50ms 完成计算；首次使用从固定提交 `c9088393901fcd5c0bd92deb1e31c86af7fa9384` 双镜像下载 235 KB 开源编码器并强制校验 SHA-256，本地生成与云端校验异常捕获完全分离，PIN/MD5 不出设备，且前台桌面小组件与控制中心零加载。下方同时保留 Google Colab 与离线 ZIP 两种 Python 兜底方案。

### 2. 在线执行网址（手机浏览器也可直接运行）
- **Google Colab（推荐，免费免配环境）**：https://colab.research.google.com/ （点击「新建笔记本」粘贴下方代码运行即可）
- **GitHub Codespaces**：https://github.com/codespaces
- **上游开源参考仓库**：https://github.com/moryoav/ha-gwm-ev

### 3. 方式 A：在线自动拉取编码器并生成（推荐，支持 Google Colab 与本地 Python 3.10+）

> 在 **Google Colab** 中，先在第一个单元格执行 `!pip install -q unicorn==2.1.4`，再在第二个单元格运行下方代码；本地运行请先在终端执行 `pip install unicorn==2.1.4`。

```python
import base64
import getpass
import hashlib
import re
import struct
import urllib.request

from unicorn import UC_ARCH_ARM64, UC_HOOK_CODE, UC_MODE_ARM, Uc
from unicorn.arm64_const import (
    UC_ARM64_REG_LR,
    UC_ARM64_REG_PC,
    UC_ARM64_REG_SP,
    UC_ARM64_REG_X0,
    UC_ARM64_REG_X1,
    UC_ARM64_REG_X2,
    UC_ARM64_REG_X3,
    UC_ARM64_REG_X4,
    UC_ARM64_REG_X5,
)

ENCODER_URL = (
    "https://raw.githubusercontent.com/moryoav/ha-gwm-ev/c9088393901fcd5c0bd92deb1e31c86af7fa9384/"
    "custom_components/gwm_ora/resources/beantech_lock_encoder.bin"
)
ENCODER_SHA256 = "741c5d031404643b18b8d3efb8e42715a58e4875bcf9071a213313a9c678f687"

_IMAGE = 0x100000
_WORK = 0x200000
_RETURN = 0x300000
_CIPHER_SIZE = 48
_IMPORTS = {
    0xA30: "memcpy",
    0xA50: "malloc",
    0xA80: "calloc",
    0xAC0: "memset",
    0xAF0: "strlen",
    0xB10: "free",
}


def generate_beantech_security_code(pin: str, bundle: bytes) -> str:
    if not re.fullmatch(r"[0-9]{6}", pin):
        raise ValueError("控车 PIN 必须是 6 位纯数字")
    if hashlib.sha256(bundle).hexdigest() != ENCODER_SHA256:
        raise RuntimeError("beantech_lock_encoder.bin SHA-256 校验失败，已中止执行")

    iv, library = bundle[:16], bundle[16:]
    args = (
        UC_ARM64_REG_X0, UC_ARM64_REG_X1, UC_ARM64_REG_X2,
        UC_ARM64_REG_X3, UC_ARM64_REG_X4, UC_ARM64_REG_X5,
    )
    cpu = Uc(UC_ARCH_ARM64, UC_MODE_ARM)
    cpu.mem_map(_IMAGE, 0x60000)
    cpu.mem_map(_WORK, 0x100000)

    ph_offset, = struct.unpack_from("<Q", library, 0x20)
    ph_size, ph_count = struct.unpack_from("<HH", library, 0x36)
    for i in range(ph_count):
        kind, _, offset, addr, _, size, _, _ = struct.unpack_from(
            "<IIQQQQQQ", library, ph_offset + i * ph_size
        )
        if kind == 1:  # PT_LOAD
            cpu.mem_write(_IMAGE + addr, library[offset:offset + size])

    for addr, info, addend in struct.iter_unpack("<QQq", library[0x780:0x858]):
        if info == 1027:  # R_AARCH64_RELATIVE
            cpu.mem_write(_IMAGE + addr, struct.pack("<Q", _IMAGE + addend))

    cpu.mem_write(_IMAGE + 0x48FC8, struct.pack("<Q", _WORK))
    cpu.mem_write(_IMAGE + 0x49280, struct.pack("<II", 1, 1))

    src, out, length, iv_addr = _WORK + 0x100, _WORK + 0x200, _WORK + 0x300, _WORK + 0x400
    digest = hashlib.md5(pin.encode("ascii")).hexdigest().encode("ascii")
    cpu.mem_write(src, digest + b"\0")
    cpu.mem_write(length, struct.pack("<I", _CIPHER_SIZE))
    cpu.mem_write(iv_addr, iv)

    for reg, val in zip(args, (src, len(digest), out, length, iv_addr, len(iv))):
        cpu.reg_write(reg, val)
    cpu.reg_write(UC_ARM64_REG_SP, _WORK + 0xF0000)
    cpu.reg_write(UC_ARM64_REG_LR, _RETURN)

    heap = _WORK + 0x4000

    def libc_hook(machine, _address, _size, fn):
        nonlocal heap
        a, b, c = (machine.reg_read(r) for r in args[:3])
        res = 0
        if fn in ("malloc", "calloc"):
            sz = a if fn == "malloc" else a * b
            res = heap
            heap += (sz + 63) & ~63
        elif fn == "memcpy":
            machine.mem_write(a, bytes(machine.mem_read(b, c)))
            res = a
        elif fn == "memset":
            machine.mem_write(a, bytes([b & 255]) * c)
            res = a
        elif fn == "strlen":
            res = len(machine.mem_read(a, 512).split(b"\0", 1)[0])
        machine.reg_write(UC_ARM64_REG_X0, res)
        machine.reg_write(UC_ARM64_REG_PC, machine.reg_read(UC_ARM64_REG_LR))

    for addr, fn in _IMPORTS.items():
        cpu.hook_add(UC_HOOK_CODE, libc_hook, fn, _IMAGE + addr, _IMAGE + addr)

    cpu.emu_start(_IMAGE + 0x1824, _RETURN, count=1_000_000)
    if (
        cpu.reg_read(UC_ARM64_REG_PC) != _RETURN
        or cpu.reg_read(UC_ARM64_REG_X0) != 0
        or bytes(cpu.mem_read(length, 4)) != struct.pack("<I", _CIPHER_SIZE)
    ):
        raise RuntimeError("白盒编码执行异常")

    return base64.b64encode(cpu.mem_read(out, _CIPHER_SIZE)).decode("ascii")


if __name__ == "__main__":
    print("正在下载并校验官方编码器...")
    bundle_bytes = urllib.request.urlopen(ENCODER_URL, timeout=15).read()
    pin_input = getpass.getpass("请输入你的 6 位长城控车 PIN（输入不可见）：").strip()
    code = generate_beantech_security_code(pin_input, bundle_bytes)
    print("\n生成成功（64 位 BeanTech 加密安全码）：")
    print(code)
```

### 4. 方式 B：离线读取 `ha-gwm-ev-main.zip` 精简版代码（作者实测版）

若无法直接访问 GitHub Raw，可先从 https://github.com/moryoav/ha-gwm-ev 下载仓库源码包 `ha-gwm-ev-main.zip`，放在脚本同目录（或上传至 Colab 左侧文件栏），安装 `unicorn==2.1.4` 后运行以下精简脚本：

```python
PIN = "xxxxxx"  # ← 改成你自己的 6 位控车安全码

import base64, hashlib, struct, zipfile
from unicorn import UC_ARCH_ARM64, UC_HOOK_CODE, UC_MODE_ARM, Uc
from unicorn.arm64_const import (
    UC_ARM64_REG_LR, UC_ARM64_REG_PC, UC_ARM64_REG_SP,
    UC_ARM64_REG_X0, UC_ARM64_REG_X1, UC_ARM64_REG_X2,
    UC_ARM64_REG_X3, UC_ARM64_REG_X4, UC_ARM64_REG_X5,
)

with zipfile.ZipFile("ha-gwm-ev-main.zip") as zf:
    name = next(n for n in zf.namelist() if n.endswith("beantech_lock_encoder.bin"))
    bundle = zf.read(name)

IMAGE, WORK, RETURN, CIPHER_SIZE = 0x100000, 0x200000, 0x300000, 48
IMPORTS = {0xA30: "memcpy", 0xA50: "malloc", 0xA80: "calloc", 0xAC0: "memset", 0xAF0: "strlen", 0xB10: "free"}
ARGS = (UC_ARM64_REG_X0, UC_ARM64_REG_X1, UC_ARM64_REG_X2, UC_ARM64_REG_X3, UC_ARM64_REG_X4, UC_ARM64_REG_X5)
iv, library = bundle[:16], bundle[16:]
cpu = Uc(UC_ARCH_ARM64, UC_MODE_ARM)
cpu.mem_map(IMAGE, 0x60000); cpu.mem_map(WORK, 0x100000)
(ph_offset,) = struct.unpack_from("<Q", library, 0x20)
ph_size, ph_count = struct.unpack_from("<HH", library, 0x36)
for i in range(ph_count):
    kind, _, off, addr, _, size, _, _ = struct.unpack_from("<IIQQQQQQ", library, ph_offset + i * ph_size)
    if kind == 1: cpu.mem_write(IMAGE + addr, library[off:off + size])
for addr, info, addend in struct.iter_unpack("<QQq", library[0x780:0x858]):
    if info == 1027: cpu.mem_write(IMAGE + addr, struct.pack("<Q", IMAGE + addend))
cpu.mem_write(IMAGE + 0x48FC8, struct.pack("<Q", WORK))
cpu.mem_write(IMAGE + 0x49280, struct.pack("<II", 1, 1))
src, out, length, iv_addr = WORK + 0x100, WORK + 0x200, WORK + 0x300, WORK + 0x400
digest = hashlib.md5(PIN.strip().encode("utf-8")).hexdigest().encode("ascii")
cpu.mem_write(src, digest + b"\0")
cpu.mem_write(length, struct.pack("<I", CIPHER_SIZE))
cpu.mem_write(iv_addr, iv)
for reg, val in zip(ARGS, (src, len(digest), out, length, iv_addr, len(iv))): cpu.reg_write(reg, val)
cpu.reg_write(UC_ARM64_REG_SP, WORK + 0xF0000); cpu.reg_write(UC_ARM64_REG_LR, RETURN)
heap = WORK + 0x4000
def libc(m, _a, _s, fn):
    global heap
    a, b, c = (m.reg_read(r) for r in ARGS[:3])
    res = 0
    if fn in {"malloc", "calloc"}: res = heap; heap += ((a if fn == "malloc" else a * b) + 63) & ~63
    elif fn == "memcpy": m.mem_write(a, bytes(m.mem_read(b, c))); res = a
    elif fn == "memset": m.mem_write(a, bytes([b & 255]) * c); res = a
    elif fn == "strlen": res = len(m.mem_read(a, 512).split(b"\0", 1)[0])
    m.reg_write(UC_ARM64_REG_X0, res); m.reg_write(UC_ARM64_REG_PC, m.reg_read(UC_ARM64_REG_LR))
for addr, fn in IMPORTS.items(): cpu.hook_add(UC_HOOK_CODE, libc, fn, IMAGE + addr, IMAGE + addr)
cpu.emu_start(IMAGE + 0x1824, RETURN, count=1_000_000)
print(base64.b64encode(cpu.mem_read(out, CIPHER_SIZE)).decode("ascii"))
```

> **安全提示**：使用 Google Colab 等在线环境生成后，复制 64 位安全码粘贴至脚本「账号与设置 → BeanTech 加密安全码」，随后请清空输出单元格并不要将包含安全码的笔记本设为公开分享。

---

## 五、安全、隐私与性能架构

- **纯本机 Keychain 与私有域隔离**：车控会话、64 位安全码，以及 BearKit 的国网密码、电信密码、Quantumult X 订阅链接均存储于本机 iOS Keychain（`synchronizable: false`）；`hub` 与 `calip` 模块均已停写 `{ shared: true }` 共享域，通用参数与 API Key 均存于本机私有存储，升级纯净版不丢失。
- **敏感剪贴板本地限时**：调试日志、原始车况 JSON、定位坐标、账本导出、全量备份与电信排错 JSON 复制默认启用 `localOnly: true` + 3 分钟自动过期，不触发 iCloud 通用剪贴板同步。
- **WidgetKit 30 MB 内存红线治理**：
  - `app_intents.tsx` 极致零依赖壳化（`<1 KB` 瞬间注册），门禁逻辑拆入极简 `core/intent_lite.ts`，小组件渲染期零写盘。
  - 18 张车图 PNG 量化瘦身 `80.2%`（`1310.8 KB → 259.9 KB`），国网图标压缩至 `64×64`（解码内存降 `75%`），启动台设置页按需动态加载。
  - 全链路网络请求接入 `AbortController` 超时真取消，避免死连接堆积拖垮进程。

---

## 六、完整版本演进史

### GwmKey 版本史（v1.0 → v7.9）

| 版本阶段 | 核心里程碑与改动摘要 |
| :--- | :--- |
| **v1.0 – v3.67** | 从 `Tank 300 Key v1.0.0` 起步，历经 200+ 次实车迭代：打通长城中国区短信登录、G-App AES-256-CBC 加密信封与 BeanTech / T5 / NavInfo 多平台直连；搭建透视车图、四区热区与多尺寸小组件框架。 |
| **v4.0** | 统一车况快照模型、分级并发锁与错误码中文映射。 |
| **v5.0 – v5.2** | 旗舰暗黑玻璃座舱视觉定型：确立等高双玻璃仪表卡（2×3 全中文指标 + 经典竖排底盘四轮胎压/胎温）、常驻 4 柱阶梯 4G 信号与车机在线/休眠徽章。 |
| **v5.3** | 修复行车自动落锁误触发远程启动倒计时导致熄火后仍显示「运行中」的问题。 |
| **v5.4 – v5.6** | 对换信号与刷新位置、放大续航/油量字号并改标「满油需」、放大透视车身至 `1.24×` 并 1:1 校准四区热区；重绘暖白近光/电光蓝远光光效与仪表徽章；新增超大号全功能驾驶舱。 |
| **v5.7** | 上线纯端侧受控自动刷新引擎（60 秒安全线、15 秒跨尺寸单飞锁、429/551210 指数退避）。 |
| **v5.8 – v6.0** | 回归严格零网络 10ms 秒出防误触预备态；合并单次读盘 `BootCtx`；恢复 `await reloadAll` 保底提交与 6.5s 冷唤醒二次补推。 |
| **v6.1** | 18 张车辆与叠图 PNG 量化压缩 80.2%（`1310.8 KB → 259.9 KB`），显著降低 WidgetKit 解码内存。 |
| **v6.2 – v6.3** | 全面去伪造改造：禁止仅凭 `resultCode` 篡改实车状态、解耦实车与演示温度、`tboxState` 只认云端实测、远启中断自动复核。 |
| **v6.4 – v6.5** | 裁去车图顶部透明留白热区防误触，远程熄火纳入默认二次确认；升级为 26 项远控功能逐项参数化防误触。 |
| **v6.6 – v6.8** | 消除多余全局 `reloadAll` 连坐重绘；拆分极简零重依赖 `core/intent_lite.ts`，控制中心与 `bt_lite` 静态体积砍半，小组件渲染期零写盘。 |
| **v6.9 – v7.0** | 修复调试页状态回归与全尺寸无快照锁态一致性；`app_intents.tsx` 极致零依赖壳化（`33 KB → <1 KB`），确立 **v7.0 实机稳定回退基线**。 |
| **v7.1 – v7.2** | 适配 Scripting 3.3.0 控制中心 `tint` 语义动态配色，接入 `presentTimeline` 实现待确认状态零唤醒自动回常态。 |
| **v7.3** | 优化高德逆地理门牌号格式化（补全栋/幢/号后缀并清理异常尾数）。 |
| **v7.4** | 冷唤醒与启停并发锁扩展至 28–30s；前序指令执行中点击刷新改为无损实车核对，避免误清过渡态。 |
| **v7.5** | 修复远程启动/解锁「待核对」卡死、换气完成后按钮未更新、升温/降温成功后未联动发动机运行状态等问题。 |
| **v7.6** | 新增 `applyComfortConfigsToStatus`，一键升温/降温立即同步方向盘加热、座椅加热/通风、前除霜、空调等云端预设子项。 |
| **v7.7** | 敏感剪贴板升级为 `localOnly + 3 分钟过期`；`gwm_cloud.ts` / `fuel_price.ts` / `traffic_limit.ts` 接入 `AbortController` 超时真取消；移除 6 个死代码导出并统一版本。 |
| **v7.8** | 后台设置页新增「输入 6 位 PIN 本地生成 64 位 BeanTech 安全码」：内置纯 TS ARM64 子集解释器，首次按需下载并 SHA-256 校验开源编码器，PIN/MD5 不出设备、不落盘，且与前台小组件/控制中心/AppIntent 100% 物理隔离（零静态导入）；修复云端验密会话读取函数并拆分生成/校验异常捕获。 |
| **v7.9** | 统一纯净版命名为 `GwmKey`；车锁状态升级为 `true / false / null` 三态模型（清零 4 处 `locked ?? true` P0，未知锁态中性展示并支持点击刷新）；编码器双镜像固定至已校验 SHA-256 的提交 `c9088393901fcd5c0bd92deb1e31c86af7fa9384`；设置页新增「高德定位 Key（选填）」参数化配置；`script.json` 补齐 `clipboard` 权限声明、`package.json` 版本同步至 `7.9` 并清零全部 TypeScript 静态类型报错。 |

### BearKit 版本史（v1.2 → v5.8）

| 版本阶段 | 核心里程碑与改动摘要 |
| :--- | :--- |
| **v1.2 – v1.5** | 从 `全能中枢 v1.2` 整合升级为 `小熊看板 v1.5`：确立车辆独立优先进入与多栏统一配置架构，内置 Quantumult X 重写与脚本资源中心。 |
| **v2.1** | 全模块扁平化统一配置，移除旧版迁移入口，重构后台导航结构。 |
| **v2.2 – v2.9** | 通勤模块接入成都三源实时限行引擎（法定节假日/调休/重污染预警/单双号），定型为三列全高舒展布局（实时通勤+双行限行 / 3 常用地点 / 2 快捷卡片）。 |
| **v3.0 – v3.1** | 车辆模块 1:1 同步 GWMKEY v5.6–v5.7，新增超大号全功能车控驾驶舱与纯端侧受控自动刷新引擎。 |
| **v3.2** | 后台「看板 / 参数 / 系统」全面升级为动态深浅色 20pt 圆角暗黑液态玻璃视觉体系。 |
| **v3.3 – v3.6** | 同步 GWMKEY v5.8–v6.1：10ms 零网络防误触、`BootCtx` 单次读盘、车图 PNG 瘦身 80.2%。 |
| **v3.7 – v4.0** | 同步 GWMKEY v6.2–v6.5：全面去伪造改造、车图顶部热区收紧、26 项远控功能逐项参数化防误触。 |
| **v4.1 – v4.5** | 同步 GWMKEY v6.6–v7.0：消除跨模块全局 `reloadAll` 连坐重绘、`intent_lite` 瘦身、备份中心白名单脱敏与独立车控 Keychain 键、`<1 KB` 零依赖 `app_intents.tsx` 注册壳。 |
| **v4.6** | 国家电网新增月度季节阶梯参数（默认成都/四川电网 2026 标准：夏季 7–9 月 260/460 度、非夏季 180/280 度）。 |
| **v4.7** | 全组件深度内存优化（零功能删减）：国网图标压缩至 `64×64`（解码内存降 75%），信息/通勤/天气/日历 IP 四条组件链全面减重。 |
| **v4.8 – v4.9** | 适配 Scripting 3.3.0 控制中心 `tint` 语义动态着色与车控 `presentTimeline` 零唤醒自动回常态。 |
| **v5.0 – v5.3** | 同步 GWMKEY v7.3–v7.6（高德地址精修、冷唤醒无损核对、待核对与换气/温控联动修复、一键升温同步方向盘加热等云端预设子项）；同步优化天气模块地址格式化。 |
| **v5.4** | 集成第 10 款桌面组件 **启动台（Launch）**，支持自定义应用/文件夹/快捷按钮、iCloud 同步与 `launch:profile=<名称>` 多配置切换。 |
| **v5.5** | 天气模块温差曲线新增参数化步长设置（`1 / 2 / 3 / 4 / 6 / 12` 小时可选，默认 `2` 小时）。 |
| **v5.6** | Hub 敏感凭据（国网/电信密码、QX 订阅）迁入本机 Keychain 并停写 `{ shared: true }`；`LaunchAppView` 改为按需懒加载（`index.tsx` 静态体积 `-22.3%`）+ 图标库无损瘦身 `-131 KB`；敏感剪贴板本地 3 分钟过期；同步 GWMKEY v7.7（`28.5s / 4-pass` 尾段抢救、`AbortController` 超时取消、死代码清理）。 |
| **v5.7** | 车辆后台设置页同步 GwmKey v7.8「6 位 PIN 纯本地生成 64 位 BeanTech 安全码与云端校验」，全程仅在后台设置页按需动态加载，桌面小组件与控制中心零加载零影响；同步修复云端验密与异常拆分。 |
| **v5.8** | 统一纯净版命名为 `BearKit`；新增跨模块「通用参数设置」中心（高德 Web Key / 彩云天气 Key / 默认城市与经纬度一次填写，自动同步通勤、天气、车控三大模块，并在天气设置页补充密钥入口）；同步 GwmKey v7.9 锁态三态化、编码器固定提交与 TypeScript 类型清零；6 个子模块 `app_intents.tsx` 重命名为 `intents.tsx`（消除根目录同名冲突），移除 `calip` 剩余 2 处共享域写并补齐 `script.json` 的 `clipboard` 权限声明。 |
