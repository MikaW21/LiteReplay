# LiteReplay Retro Edition 1.0

软件由 Yuzi_Lj 制作。

先从托盘退出旧版，再运行 `bin/windows-x64/LiteReplay.exe`。从桌面快捷方式或「开始」菜单打开回放控制台、媒体资源管理器、视频剪辑、性能监视器、控制面板等工具。

完整操作、迁移与兼容性说明见 [Retro Edition 使用说明](docs/RETRO_EDITION.md)。原性能覆盖层操作见 [Editor7 布局说明](docs/EDITOR_PREVIEW_7.md)。

## 下载和构建

Windows x64 完整运行包名为 **LiteReplay-Retro-Edition-1.0.zip**。解压后保留整个目录，再运行上方的启动程序。包内可用 SHA256SUMS 逐项核对文件。

此源码快照保留 C++ 源码、测试、构建脚本和第三方许可。需要从源码构建时，请先从同版完整运行包将 bin/windows-x64 下的 save.wav、editor-tools 和 performance-tools 复制到源码中的对应位置。第三方依赖的原始源码归档也在完整运行包的 third_party_sources 目录中。

在安装了 Visual Studio 2022 C++ 桌面开发工具、CMake 和 Windows SDK 的 x64 Windows 系统上，使用 PowerShell 在项目根目录运行以下命令。请将 vcpkg 路径换成本机的安装目录。

~~~powershell
.\scripts\build-windows.ps1 -VcpkgRoot C:\src\vcpkg
~~~

构建脚本会运行测试和编解码器检查。实际录制、硬件加速和音画同步仍需在目标机器上验证。
