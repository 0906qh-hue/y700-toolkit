# Y700 Termux Toolkit

Lenovo Legion Y700 Gen3 (TB321FU) 解锁工具箱 —— Termux 版本。

移植自 Windows 版 bat 脚本，纯 shell 实现，仅依赖 `android-tools`。

## 功能
- 解锁 BL（含 SN 写入算法）
- 清除回滚计数
- 关闭 AVB 校验
- 刷单分区
- 设备状态检测

## 用法
```sh
pkg install android-tools
cd ~/y700
sh y700.sh
```

下载最新版见 Releases。
