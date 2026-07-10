不需要 Ubuntu。你已经有 macOS，直接用 macOS 就行。

  最简方案：macOS + ddrescue

  第一步：切回 macOS，安装 Homebrew 和 ddrescue

  # 安装 Homebrew（如果没有的话）
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

  # 安装 ddrescue
  brew install ddrescue

  第二步：给终端磁盘访问权限

  macOS 默认限制终端访问原始磁盘：

  1. 系统设置 → 隐私与安全性 → 完全磁盘访问权限
  2. 把 终端 (Terminal) 加进去

  第三步：确认硬盘识别

  # 查看磁盘列表
  diskutil list

  # 找到你的硬盘，比如 /dev/disk2（看容量判断，别选错）
  # 记住编号

  第四步：确保硬盘没有被自动挂载

  # 如果磁盘已挂载，先卸载（不是弹出，是卸载）
  sudo diskutil unmountDisk /dev/diskX

  第五步：做镜像

  # 第一轮：跳过坏道快速读取大部分数据
  sudo ddrescue -d -n /dev/diskX ~/disk_image.img ~/mapfile

  # 如果顺利，第二轮回头尝试坏道
  sudo ddrescue -d -r1 /dev/diskX ~/disk_image.img ~/mapfile

  注意：
  - /dev/diskX 的 X 换成你实际的磁盘编号
  - disk_image.img 会保存到你的 Mac 主盘，确保有足够空间（硬盘多大镜像就多大）
  - 如果 Mac 本身存储不够，镜像保存路径改成外接的另一个硬盘

  第六步：对镜像恢复数据

  镜像做好后，在 macOS 上直接挂载查看，或者切回 Windows 用 DiskGenius 打开镜像文件恢复。

  ---
  比 Ubuntu Live USB 简单多了，你现有的环境就够用。

✻ Sautéed for 31s
