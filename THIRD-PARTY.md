# Muse 1.0 · 第三方组件与源码

Muse 1.0.1 与 [1.0.0](https://github.com/Molinabcd/Muse/releases/tag/v1.0.0) 使用相同的第三方组件。以下资料适用于这两个 Windows x64 版本。解压便携版或打开安装目录，在 `current` 下可以找到 `Licenses`、`Models` 和 `tools`。其中 `Licenses/ThirdParty.txt` 列出了其余依赖的版本、版权声明和来源。

## FFmpeg 与 FFprobe

Muse 通过独立进程调用 [Gyan 的 Windows Essentials 构建](https://www.gyan.dev/ffmpeg/builds/)。随附的两个程序均为 9.0.1 原版，采用 GPL v3。许可全文在 `tools/LICENSE`，原构建说明在 `tools/README.txt`。

- [下载该构建所用的 FFmpeg 源码 ZIP](https://github.com/FFmpeg/FFmpeg/archive/bf1b838f2ab88b4f8fd83443325c782ea0e0f7fa.zip)
- [查看源代码、配置和构建文件](https://github.com/FFmpeg/FFmpeg/tree/bf1b838f2ab88b4f8fd83443325c782ea0e0f7fa) · [Windows 构建说明](https://ffmpeg.org/platform.html#Windows)
- [查看外部库及上游来源](https://www.gyan.dev/ffmpeg/builds/#libraries) · [FFmpeg 的外部库说明](https://ffmpeg.org/general.html#External-libraries)

按下方版本准备所需的外部库与头文件。在源目录运行配置和编译命令。可用 `tools/ffmpeg.exe -buildconf` 核对随包程序的配置参数。

<details>
<summary>FFmpeg 配置参数与构建目标</summary>

```sh
./configure \
  --enable-gpl --enable-version3 --enable-static --disable-w32threads \
  --disable-autodetect --enable-cairo --enable-fontconfig --enable-iconv \
  --enable-gnutls --enable-libxml2 --enable-gmp --enable-bzlib \
  --enable-lzma --enable-zlib --enable-libsrt --enable-libssh \
  --enable-libzmq --enable-avisynth --enable-sdl2 --enable-libwebp \
  --enable-libx264 --enable-libx265 --enable-libxvid --enable-libaom \
  --enable-libopenjpeg --enable-libvpx --enable-mediafoundation --enable-libass \
  --enable-libfreetype --enable-libfribidi --enable-libharfbuzz --enable-libvidstab \
  --enable-libvmaf --enable-libzimg --enable-amf --enable-cuda-llvm \
  --enable-cuvid --enable-dxva2 --enable-d3d11va --enable-d3d12va \
  --enable-ffnvcodec --enable-libvpl --enable-nvdec --enable-nvenc \
  --enable-vaapi --enable-openal --enable-libgme --enable-libopenmpt \
  --enable-libopencore-amrwb --enable-libmp3lame --enable-libtheora --enable-libvo-amrwbenc \
  --enable-libgsm --enable-libopencore-amrnb --enable-libopus --enable-libspeex \
  --enable-libvorbis --enable-librubberband
make ffmpeg.exe ffprobe.exe
```

</details>

<details>
<summary>构建方列出的外部库版本</summary>

```text
AMF v1.5.2-2-gc35f613
aom v3.14.1-147-gec0dedc1a2
AviSynthPlus v3.7.5-362-gf4628d0a
cairo 1.18.5
ffnvcodec n13.1.15.0-1-geddcea9
fontconfig 2.18.3
freetype VER-2-14-3
fribidi v1.0.16-5-g069a7e3
gmp 6.3.0-2
gnutls 3.8.13-1
gsm 1.0.24
harfbuzz 14.3.0-10-g9f2f0317
lame 3.100
libass 0.17.5-3-g89cc0f4
libgme 0.6.6
libiconv 1.19-1
libopencore-amrnb 0.1.6
libopencore-amrwb 0.1.6
libssh 0.12.0
libtheora v1.2.0
libwebp v1.6.0-199-g94d3c4a
libxml2 v2.15.0-122-gddcb79dc
openAL 1.25.2
openjpeg 2.5.4
openmpt libopenmpt-0.6.28-40-gefc11a27
opus v1.6.1-50-g3da9f7a6
rubberband v4.0.0
SDL release-2.32.0-228-ga2e7c76bd
speex Speex-1.2.1-51-g0589522
srt v1.5.6-2-gfcae571
VAAPI 2.25.0.
vidstab v1.1.2-105-gc7a720a
vmaf v3.2.0-9-g4991d2b5
vo-amrwbenc 0.1.3
vorbis v1.3.7-37-g1b75110b
VPL 2.17
vpx v1.16.0-184-g0cfc6da39
x264 v0.165.3223
x265 4.3-6-g9ddc216
xvid v1.3.7
zeromq 4.3.5
zimg release-3.0.6-252-gf6cc75a
```

</details>

## TagLibSharp

Muse 通过独立的 `TagLibSharp.dll` 读取音乐标签。随附 [TagLibSharp 2.3.0](https://www.nuget.org/packages/TagLibSharp/2.3.0) 保持原样，采用 LGPL 2.1。许可全文在 `Licenses/LGPL-2.1.txt`。

- [下载对应源码 ZIP](https://github.com/mono/taglib-sharp/archive/b5ae84f2e84087bf160bb0471420200dd2b5d809.zip) · [构建说明与项目文件](https://github.com/mono/taglib-sharp/tree/b5ae84f2e84087bf160bb0471420200dd2b5d809)
- 按上游说明在项目目录执行 `dotnet build -c Release`。完全退出 Muse 并保留原文件的副本后，可将兼容版本的 DLL 放到 `current/TagLibSharp.dll` 进行替换和调试。后续更新可能会还原随包版本。

## 音乐分类模型

模型来自 Universitat Pompeu Fabra 的 [Music Technology Group](https://essentia.upf.edu/models.html)，采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)。本发布包所含模型仅供非商业使用。模型权重与配套元数据未修改，仅简化了文件名。各模型的作者、引用和源地址见 `Models` 下的 JSON 文件及 `Licenses/ThirdParty.txt`。

[返回 Muse 主页](./README.md)
