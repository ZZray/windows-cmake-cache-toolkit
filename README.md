# Windows CMake 缓存检查工具包

工程搬了目录、切了生成器或改了目标架构后，可以先检查旧的 `CMakeCache.txt`，再决定是否使用新构建目录。

PowerShell 工具包售价 **49 元，一次购买**。付款和邮件交付在购买前与买家确认；目前没有自动结账。

## 检查范围

- 检查构建目录中的 `CMakeCache.txt` 是否存在，是否包含源码目录和生成器字段。
- 对照指定源码目录，以及可选的预期生成器和目标平台。
- 输出 JSON 检查结果，并查询 PATH 上可识别的 CMake、Ninja 版本。

脚本只读项目文件，不运行 CMake 配置、编译或安装，也不重建缓存。空的 `findings` 仅表示本次检查未发现上述问题，不能证明编译器、依赖或整个构建过程没有问题。

[查看示例报告](sample-report.json)：由合成缓存生成，展示源码目录、生成器和平台错配时的输出，不包含客户项目。

[免费的单文件 HTML 源码目录预检](source-check.html)：保存后用浏览器打开，功能仅对照源码目录。页面内的扩展阅读链接指向 Gist，访问情况因网络而异。

## 运行条件与交付

工具需要 Windows 和 PowerShell 7.2 或更新版本；系统自带的 Windows PowerShell 5.1 不满足要求。源码目录须包含 `CMakeLists.txt`。交付包包含检查脚本、中英文使用说明和合成缓存生成的示例报告。

## 咨询购买

请通过本仓库的 [Issues](https://github.com/ZZray/windows-cmake-cache-toolkit/issues) 说明希望购买 CMake 工具包；也可以使用[购买咨询表](https://tally.so/r/EqW6ko?entry=cmake_toolkit&inquiry=%E8%B4%AD%E4%B9%B0%2049%20%E5%85%83%20Windows%20CMake%20%E5%B7%A5%E5%85%B7%E5%8C%85)。请勿在公开 Issue 中填写联系方式，也不要在 Issue 或表单中发送源码、原始日志、密钥或付款资料。付款前双方确认付款方式、实际应付总额、手续费和预计交付时间；付款后通过邮件交付文件。
