## 金山云H.265 patch使用说明

### 1. clone FFmpeg
```
git clone https://github.com/ksvc/FFmpeg.git FFmpeg
```

### 2. 切换release分支

```
cd FFmpeg
git reset --hard origin/release/3.2
```

切换到release 3.2，可以看到针对3.2的patch已经打上去了

当前已经支持的release分支包括：
* 2.8 [patch](https://github.com/ksvc/FFmpeg/commit/bd52982e0ef36a60b14df946e8464679c4328b63.patch)
* 3.0 [patch](https://github.com/ksvc/FFmpeg/commit/b1b6e683a96ef5d23a45762a07f8dda5417177bc.patch)
* 3.1 [patch](https://github.com/ksvc/FFmpeg/commit/229e847cf3431ae2bb1b45f5dc427eefe21adb73.patch)
* 3.2 [patch](https://github.com/ksvc/FFmpeg/commit/975fde5b89e099c8481fcbaacf20f0a8a295f2a5.patch)
* 3.3 [patch](https://github.com/ksvc/FFmpeg/commit/88287f270df660645b3f6c813ab3fd7ad522e64c.patch)
* 3.4 [patch](https://github.com/ksvc/FFmpeg/commit/e40fcb1113cb1c93c48b8ef74b8aec6437f23d84.patch)

### 3. 获取patch
1. 在以上分支后的链接上点击右键,选择"另存为"(Save Link As...)
2. 按照如下命令获取
```
cd FFmpeg
git reset --hard origin/release/3.2
git format-patch HEAD^
```
以上可以获取到针对release 3.2的金山云关于RTMP/FLV的扩展，patch会出现在

**0001-The-RTMP-protocol-extensions-for-H.265-HEVC.patch**

### 4. patch说明
涉及的改动包括：
* libavform/flv.h
* libavform/flvenc.c
* libavform/flvdec.c

在关于H.264的分支判断处，加入了HEVC判断。具体协议说明请见[wiki](https://github.com/ksvc/FFmpeg/wiki)


