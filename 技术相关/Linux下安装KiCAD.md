---
title: Linux下安装KiCAD
date: 2026-10-16 08:28:57 +0800
author: wildcat
tags:
  - KiCAD
  - Agent
---
现在KiCAD在Linux下已经只提供AppImage形式的安装包了，正常使用没啥问题，但是如果是要用到安装包里面的文件，那就得自己想办法还原成本地的。这时候就要用到`--appimage-extract`参数了。

```
./kicad-10.0.7-x86_64.AppImage --appimage-extract
sudo mkdir -p /opt/kicad
sudo mv squashfs-root /opt/kicad/
sudo mv AppDir/ /opt/kicad/
cd /opt/kicad/
sudo mv squashfs-root kicad-10.0.7
sudo ln -s /opt/kicad/kicad-10.0.7/AppRun /usr/local/bin/kicad
```
解出来塞到`/opt/kicad`下面去，然后建好软链接，就可以直接`kicad`启动了。

这时候还要设置一下PYTHONPATH

```
export PYTHONPATH=/opt/kicad/AppDir/lib/python3.11/dist-packages
/opt/kicad/AppDir/sharun python3.11 -c "import pcbnew; print(pcbnew.GetBuildVersion())"
10.0.7
```
能看到版本号，说明python操作KiCAD这条路也已经准备好了，后面就上Agent吧。


