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



如果执行命令都要很久 那应该如何解决

● 连 diskutil list 都卡，说明 macOS 在探测磁盘信息时就被坏道卡住了。系统层面一碰就死，需要绕过它。

  解决方法：禁止自动探测，手动最小化访问

  第一步：先不插硬盘，准备好命令

  # 打开终端，先确认当前磁盘列表（没插坏盘的状态）
  diskutil list
  # 记住现有磁盘编号，比如只有 disk0

  第二步：关闭自动挂载

  # 禁止系统自动挂载新插入的磁盘
  sudo defaults write /Library/Preferences/SystemConfiguration/autodiskmount AutoMount -bool false

  第三步：插上硬盘，等 10 秒，然后快速操作

  # 不要打开磁盘工具，不要点任何东西
  # 直接在终端执行，只看设备文件
  ls /dev/disk*

  ls /dev/disk* 只是列出设备文件，不会读取磁盘内容，不会卡。对比之前记的编号，多出来的就是你的硬盘，比如 disk2。

  第四步：直接 ddrescue，跳过一切系统探测

  不走 diskutil，不走磁盘管理，直接裸读：

  # 用原始设备路径，加 noerror 和 sync 参数
  # 先试只读前 1GB，看看会不会卡
  sudo ddrescue -d -n -i0 -s1G /dev/disk2 /dev/null ~/test_mapfile

  - 这行命令只读前 1GB，写到 /dev/null（不占空间）
  - 如果 1GB 都能顺利读完，说明大部分盘面还行，可以继续做镜像
  - 如果 1GB 就卡住，硬盘物理状况很差

  如果以上都卡

  说明硬盘 磁头或固件严重故障，软件层面已经无能为力了。这时候：

  最后的办法（有风险但有时有效）：

  1. 把硬盘装进密封袋（防潮），放冰箱冷冻 2-3 小时
  2. 取出后快速接上，趁低温立即用 ddrescue 读
  3. 物理原理：低温收缩轴承，有时能让卡住的磁头暂时恢复
  4. 每次可能只撑几分钟到几十分钟，抓紧读多少算多少

  如果数据值钱，直接找专业恢复。 到了这个程度，自己折腾的成功率很低，还可能越搞越糟。

  ---
  先试试前三步，ls /dev/disk* 不会卡，告诉我结果，我再帮你判断下一步。



   如果我这个是2T的硬盘 需要建2t的镜像吗

● 对，ddrescue 做的是 原始镜像，2T 硬盘就会产生 2T 的镜像文件。

  你的 MacBook 大概率装不下

  几个替代方案，按推荐顺序：

  方案一：买个便宜 U 盘/移动硬盘存镜像（最稳妥）

  - 买一个 2T 移动硬盘专门存镜像，大概 300-400 元
  - 好处是镜像可以反复操作，不用再碰原盘

  方案二：跳过镜像，直接恢复文件

  ddrescue 可以把文件直接提取出来，不经过镜像：

  # 先看看能不能识别到分区
  sudo diskutil list

  如果能看到分区（比如 /dev/disk2s1），试试直接挂载读取：

  # 如果是 NAS 常见的 ext4 格式，macOS 原生不认
  # 但可以装 FUSE 支持
  brew install --cask macfuse
  brew install ext4fuse

  # 挂载分区（只读）
  sudo ext4fuse /dev/disk2s1 /mnt/nasdisk -o ro

  然后直接把文件拷到 Mac 或其他外接硬盘上，不需要 2T 镜像。

  方案三：只镜像数据分区而非整盘

  如果 diskutil list 能看到分区结构，可以只镜像有数据的那个分区，而不是整块盘：

  # 比如数据在 /dev/disk2s2，只镜像这个分区
  sudo ddrescue -d -n /dev/disk2s2 ~/partition_image.img ~/mapfile

  分区通常比整盘小很多。

  方案四：在 Windows 侧用更轻量的方式

  回到你的 Windows 系统，试试用 PhotoRec 直接按文件签名恢复到另一个目录：

  - 不需要做镜像
  - 不依赖分区表
  - 直接把文件扫出来存到别处
  - 缺点：文件名和目录结构丢失

  ---
  最实际的建议：先切到 macOS 执行 diskutil list，把结果发给我，我帮你判断分区是否还在、数据大概多大、走哪条路最省空间。
