# Windows11 + Ubuntu 22.04 双系统安装小总结

## 一、安装前准备

### 1. 下载 Ubuntu 镜像

从官网下 ubuntu-22.04.5-desktop-amd64.iso，大概 4.4G，下完先放着。

### 2. 做启动盘

用 Ventoy 把这个 ISO 直接拷进 64G 的 U 盘。（询问 AI 后，Ventoy 跟 UltraISO 不一样，它只在 U 盘开头写一小块引导，ISO 直接拷进去就能用，一个 U 盘可以放好几个系统，剩下的空间照常存文件，不用每次换系统都重新格式化，所以这里选择用 Ventoy 的方法。）

![Ventoy 盘里的 Ubuntu 镜像](assets/ventoy-iso.png)

### 3. 关 BitLocker

装之前先看一下设备加密。关闭设备加密开关。

### 4. 关独显直连

装之前在 Windows 的 Legion Zone 里切到混合模式，独显切换到智能，不然安装过程容易黑屏。

### 5. 压缩 Windows 分区腾空间

在 Windows 的磁盘管理里看了一下分区。挑选剩余空间比较大的磁盘做分区，本来打算给 Ubuntu 分 150G。压缩 E 盘的时候发现，因为盘尾有不能移动的文件，只能压出 60.5G 左右，没到 150G，后续在 B 站中查询教程，通过使用 DiskGenius 软件对磁盘文件进行压缩整理，最后压缩出 160G 的空间供给 Ubuntu。

### 6. 安装时的引导参数

安装的时候在 GRUB 界面按 e，把 linux 那行里的 quiet splash 删掉，加上参数，这样不容易因为独显直连黑屏。这个参数只对这一次启动有效。因为我启动时并未出现此问题，暂时没有进行此操作。

## 二、BIOS 设置

开机按 F2 进到 Legion 的简化界面，点右下角 More Settings 进入完整的 BIOS。Security 页把 Secure Boot 设成 Disabled，不然第三方驱动加载不了。

![Secure Boot 设为 Disabled](assets/secure-boot-disabled.jpeg)

因为我的电脑是纯固态的新机器，BIOS 里没有 SATA/RST/AHCI/VMD 这些开关，老教程里改 RST 的步骤在这里用不上，直接跳过。

Boot 页把 EFI USB Device 调到第一位，F10 保存，好从 U 盘启动安装。

![Boot 页把 EFI USB Device 调到第一位](assets/boot-order-usb.jpeg)

## 三、系统安装

### 1. 从 U 盘启动

插好 U 盘开机，在 Ventoy 的菜单里选中 ubuntu-22.04.5 的 ISO 回车，进入 GRUB。

### 2. 进图形安装器

参数生效后会进到 Ubuntu 的图形安装界面，左边选中文，先点安装 Ubuntu，然后跟着教程走。连接 WiFi 那一步可以先跳过，装完再连也一样。后续安装选择跟着教程安装即可。

### 3. 后面的向导

Ubuntu Pro 选 Skip for now，系统信息上报选不发送，定位服务关掉。然后点继续等它把文件拷完、装完，装完提示重启的时候把 U 盘拔掉再重启。

### 4. 装完进引导和回 BIOS

重启之后会进 GRUB 菜单，可以选 Ubuntu 或者 Windows。这时安装完毕重启后的第一选择会是 Ubuntu。

![GRUB 引导菜单](assets/grub-menu.jpeg)

后续引导默认选项可以修改回 Windows。

## 四、踩过的坑

1. 因为教程发布时间比较早，再加上电脑版本不同，一开始没有找到进入 BIOS 的地方，后面跟着教程视频的弹幕方法和询问 AI 之后，找到了进入 BIOS 的方法，在重启 Windows 后进入系统的光标出现时一直按 F2，就可以进入 BIOS 了。
2. 后续安装好后，重启发现进入 Ubuntu 的时间非常长（我差点以为卡住，准备按电源重启了），后来通过询问 AI 后，发现是 NVIDIA 官方驱动没有安装，图形初始化拖慢了进程，之后跟着 AI 教程进入 Ubuntu 系统在终端先后输入 `ubuntu-drivers devices`、`sudo ubuntu-drivers autoinstall` 查看适配版本和自动安装后，重启，速度就快很多了。
3. 在终端输入某个命令时，可以通过按 Tab 键补全命令，这样命令不容易出错。
4. 之前在 Boot 页把 Ubuntu 调到第一位这个步骤时，由于怕出错所以让 AI 帮我检查了一下对或是不对，然后 AI 告诉我之后要把 Windows 调回第一位，然后我最后安装好后我又进入 Boot 页调整了 Windows 在第一位，后来重启就不进入选择页面了，直接跳入 Windows，后续又把 Ubuntu 调回了第一位。
5. 在修改引导菜单的默认项时，不要忘记最后一条指令 `sudo update-grub`，更新完没有报错就可以重启检验了。

## 五、心得体会

最大的感受是因为电脑版本不同不能照着老教程硬套。老教程里改 SATA/RST、Secure Boot 那些步骤，在自己上要么找不到选项，要么根本不适用，还是得看本机 BIOS 实际有什么，然后遇到不会的可以询问 AI 或者在各大平台上搜索教程，询问 AI 的时候也要注意判别它说的对不对，也不能盲目直接照抄 AI 的方法。

显卡是双系统最容易出问题的地方。先把官方驱动装好，我比较喜欢用 on-demand 按需模式，平时省电，要用独显的时候再调，对平常暂时还不需要用 Ubuntu 的时候来说比较合适。

教程视频中部分操作可以先不跟着，看看后面怎么做再考虑这些是不是必要项，观看教程时也可以打开弹幕和看看评论区，有部分视频中没有讲到的问题，弹幕和评论区可能可以找到答案。

（安装完后的 Ubuntu 如下图）

![安装完后的 Ubuntu 桌面](assets/ubuntu-desktop.jpeg)
## 

