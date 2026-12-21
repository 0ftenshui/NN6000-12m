***

## 1. 项目信息

- **参考脚本**：<https://github.com/ZqinKing/wrt_release.git>
- **源码来源**：<https://github.com/VIKINGYFY/immortalwrt.git> - main
- **设备支持**：Link\_NN6000V2，内核分区 12m（固件包含带 WiFi 和不带 WiFi 版本）
- **固件发布**：[点击下载](https://github.com/zk6685/zk_NN6000-12m/releases/latest)
- **包 管 理**：2026-10-09 已经切换到APK，不在支持IPK。
- **Build by**：zk6685二改

***

## 2. 固件配置

### 2.1 系统配置

| 配置项          | 默认值         | 说明                                       |
| ------------ | ----------- | ---------------------------------------- |
| **LAN IP**   | `192.168.1.1`  | (nn6000v2/scripts/update.sh) |
| **WiFi 名称**  | `500/5`     | (nn6000v2/patches/992\_network\_config.sh) |
| **WiFi 密码**  | `147258369` | 无线密码                                     |
| **WiFi 状态**  | **禁用**      | 首次启动需手动开启                                |
| **PPPoE 账号** | **未配置**     | (nn6000v2/patches/992\_network\_config.sh)    |
| **PPPoE 状态** | **自动拨号**    | 配置账号密码后自动拨号，无需手动开启  |
| **主界面固件版本后缀** | **by 常水**    | (nn6000v2/scripts/update.sh/system.sh)  |

***

### 2.2 精简预装插件（9 个）

| 插件名称                     | 功能说明          |
| ------------------------ | ------------- |
| **luci-theme-argon**     | Argon 主题      |
| **luci-app-istorex**     | 应用商店          |
| **luci-app-dockerman**   | Docker        |
| **luci-app-sqm**         | QoS 智能队列      |
| **luci-app-upnp**        | UPnP 端口映射     |
| **luci-app-ttyd**        | 终端            |
| **luci-app-quickfile**   | 文件管理          |
| **luci-app-samba4**      | SMB 文件共享      |
| **luci-app-honk**        | eBPF 高性能透明代理（honk，内嵌 doona Web 面板） |

### 2.3 honk 使用说明

- **安装方式**：不使用 kenzok8 的 `luci-app-daede`，改为官方 honk：`honk` 使用 daeuniverse 官方 GitHub Release 的 `aarch64-unknown-linux-musl-full` 静态二进制（版本 `v0.1.0-beta.7`，内置 Clash API、Native API、doona / doona lite 网页）；`luci-app-honk`、`luci-lib-daeuniverse`、中文翻译与 init/UCI 配置来自 <https://github.com/daeuniverse/openwrt-packages>。
- **内核依赖**：内核 BTF（`CONFIG_KERNEL_DEBUG_INFO_BTF=y`）以及 `kmod-sched-core`、`kmod-sched-bpf`、`kmod-veth`、`kmod-nft-core`、`kmod-nft-queue`、`kmod-nfnetlink-queue`、`kmod-nf-conntrack`；固件内 `vmlinux-btf-builtin` 提供 `vmlinux-btf` 虚拟依赖。
- **APK 软件源**：固件已导入签名公钥 `/etc/apk/keys/daeuniverse.pem`，首次启动由 `/etc/uci-defaults/995_daeuniverse_repo` 写入 `/etc/apk/repositories.d/daeuniverse.list`：
  `@daeuniverse https://openwrt.daeuniverse.org/25.12/packages/aarch64_cortex-a53/packages.adb`
  之后可在 **服务 → honk** 中检查更新/升级，或执行：
  ```sh
  apk update
  apk upgrade honk luci-app-honk luci-lib-daeuniverse luci-i18n-daeuniverse-zh-cn v2ray-geoip v2ray-geosite
  ```
- **启用服务**：honk 默认关闭开机自启动（首次启动 `uci-defaults` 写入 `honk.config.enabled=0`）。按网络环境修改 `/etc/honk/config.dae`（默认 LAN 接口为 `br-lan`，初始为全直连）后，在 **服务 → honk** 启动；或执行：
  ```sh
  uci set honk.config.enabled=1
  uci commit honk
  /etc/init.d/honk start
  ```
- **打开 doona 面板**：在局域网电脑访问 `http://10.0.0.1:9527/`（必须使用路由器 LAN IP，honk 拒绝 `openwrt.lan` 等主机名；首次访问创建管理员账户，之后添加节点/订阅并配置路由规则）。端口 9527 默认不对 WAN 开放。
- **配置保存方式**：默认 `store=file`，每次启动读取 `/etc/honk/config.dae`；在 **服务 → honk** 打开“将配置保存在数据库中”后，配置以修订历史保存在 `/etc/honk/data`（sysupgrade 会保留），之后在 doona 中编辑。
- **互斥说明**：honk 与 dae 不能同时运行；本固件未预装 `dae`/`luci-app-dae`。

***

## 3. 插件来源

- 官方 feed：<https://github.com/VIKINGYFY/immortalwrt>
- 部分插件源自：<https://github.com/kenzok8/openwrt-packages>
- honk：<https://github.com/daeuniverse/honk>（官方静态二进制），LuCI/init 配置：<https://github.com/daeuniverse/openwrt-packages>


***

## 4. 项目结构

```
NN6000-12m/
└── nn6000v2/              # 设备专用目录
    ├── configs/           # 固件配置文件目录
	├── packages/          # honk补丁
    ├── patches/           # 设备补丁目录
    │   ├── cpuusage       # CPU 使用率补丁
    │   ├── hnatusage      # HNA 使用率补丁
    │   ├── smp_affinity   # SMP 中断平衡补丁
    │   └── tempinfo       # 温度信息补丁
    └── scripts/           # 编译脚本目录
        ├── build.sh       # 编译脚本
        ├── feeds.sh       # feeds 配置脚本
        ├── general.sh     # 通用设置脚本
        ├── packages.sh    # 包管理脚本
        ├── system.sh      # 系统配置脚本
        └── update.sh      # 更新脚本
```

***
## 5. 本地构建指南

## 5.1 机器要求

表格

| 项目 | 最低 | 推荐 |
| --- | --- | --- |
| 系统 | Ubuntu 22.04 / 24.04 x86_64 | Ubuntu 24.04（和 GitHub Actions 一致） |
| CPU | 4 核 | 8 核 |
| 内存 | 8GB + 8GB Swap | 16GB |
| 磁盘 | 80GB | 100GB 以上 |
| 网络 | 能访问 GitHub 和 OpenWrt 下载源 | 香港 / 新加坡 / 日本区域的按量计费云服务器最省事 |

## 5.2 以 root 登录 Ubuntu 后执行

apt-get update
apt-get install -y sudo

adduser builder

# 按提示设置密码，其他信息可直接回车

usermod -aG sudo builder

如果系统没有 `adduser`，可以改用：
useradd -m -s /bin/bash -G sudo builder
passwd builder

确认 sudo 已生效：
su - builder
sudo whoami
输出 `root` 就正常。

把项目克下来 并CD目录 
git clone https://github.com/0ftenshui/NN6000-12m.git

cd ~/NN6000-12m
sudo chown -R builder:builder nn6000v2

## 5.3 以 builder 用户安装编译依赖
sudo apt update
sudo apt install -y curl git tmux dos2unix libfuse-dev

sudo bash -c 'bash <(curl -sL https://build-scripts.immortalwrt.org/init_build_environment.sh)'

## 5.4 启动构建

git clone --depth 1 -b main https://github.com/VIKINGYFY/immortalwrt.git ./action_build

tmux new -s nn6000

在 tmux 里执行：
./nn6000v2/scripts/build.sh link_nn6000v2_immwrt 2>&1 | tee build.log  或 ./nn6000v2/scripts/build.sh link_nn6000v2_immwrt 2>&1 | tee -a ~/build-final.log

按 `Ctrl+B`，再按 `D` 可以退出 tmux挂在后台跑；之后想重新进入就输入：
tmux attach -t nn6000

构建产物位于：
/home/builder/build/NN6000-12m/firmware

## ImmortalWrt

<div align="center">

![ImmortalWrt](immortalwrt.png)

</div>

***
