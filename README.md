# TL-WR703N (16M + 64M) OpenWrt 23.05 云编译

适用于硬改 **16M Flash + 64M RAM**、已刷 **Breed** 的 **TP-Link TL-WR703N**，基于 `openwrt-23.05` 分支通过 GitHub Actions 自动编译。

## 固件默认信息
- **管理地址**：`192.168.10.1`
- **默认用户名 / 密码**：`root` / `admin`
- **默认主机名**：`WR703n`
- **默认 Wi-Fi**：SSID `WR703N` / 密码 `12345678`（WPA2-PSK）
- **SSH**：已开启（支持密码登录）
- **软件源**：已预设替换为中科大镜像源（`mirrors.ustc.edu.cn/openwrt`）

## 16M 闪存分区布局
- `u-boot`：`0x000000` - `0x020000`（128 KB）
- `firmware`：`0x020000` - `0xff0000`（`0xfd0000`，约 15.8 MB）
- `art`：`0xff0000` - `0x1000000`（64 KB）

> **⚠️ Breed 刷机提示**：刷机前请确认你的原机无线校准数据（ART）已刷入到 16M 闪存末尾的 `0xff0000` 位置，否则无线可能无法正常工作。

## 下载与刷机
1. 前往本仓库右侧 **[Releases](../../releases)** 页面，直接下载 `...-squashfs-factory.bin`。
2. 路由器断电按住 Reset 键上电进入 Breed（`192.168.1.1`）。
3. 进入 **固件更新** → 勾选 **固件** → 上传 `factory.bin`（闪存布局选公版 / TP-Link，**不要**勾选保留配置），刷完重启即可。

## 自行定制与云编译
1. **Fork** 本仓库。
2. 按需修改 `wr703n-backup/openwrt.config`（编译选包）或 `wr703n-backup/files/etc/uci-defaults/99-custom`（默认 IP / 密码 / Wi-Fi 等）。
3. 进入仓库顶部 **Actions** → 选择 **Build WR703N 16M OpenWrt 23.05** → 点击 **Run workflow**，等待编译完成后即可在 **Releases** 下载专属固件。
