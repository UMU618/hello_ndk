#  在 Debian 下编译 NDK 的 Hello World

## 1. 安装 NDK

```sh
apt search google-android-ndk-r
```

找到最高版本，install。比如：

```sh
sudo apt install google-android-ndk-r28c-installer
```

## 2. 编译

进入本仓库：

```sh
cd src
bash build.sh
```

## 3. 在 Android 设备运行

### 3.1 Android 设备开调试模式

### 3.2 连接 Android 设备

USB 线连接，或无线……保证电脑能看到设备：

```sh
adb devices -l
```

复制程序到设备：

```sh
adb push build/hello /tmp
```

进 shell 运行程序：

```sh
adb shell
/tmp/hello
```
