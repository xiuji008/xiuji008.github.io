
最近我电脑C盘磁盘一直爆红，使用电脑管家天天清理，不见成效，逛github 的时候发现了这样一款软件 ，使用下来感觉挺不错的，

最近我电脑C 盘天天飘红，用了各种"电脑管家"清来清去，第二天又满了，很是烦恼，最近逛 GitHub 时发现了一个开源项目 **MangoDisk（芒果磁盘清理）**，用了一周，体验相当不错，决定推荐给家人们。它支持 **macOS、Windows 和 Linux**，基于 Tauri 2 + Rust 构建，GPL-3.0 开源，免费、无广告。

![_20261224_082014.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/24/_20261224_082014.png)

## 什么是MangoDisk？

一款安全优先的磁盘清理和空间分析工具，适用于macOS、Windows和Linux，具有重复文件清理、应用卸载、启动管理、系统优化和维护功能。

官网地址：[https://mangodisk.app/zh](https://mangodisk.app/zh)

github地址：[https://github.com/harry0703/MangoDisk](https://github.com/harry0703/MangoDisk)
![_20261224_081730.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/24/_20261224_081730.png)

该项目目前在github 已有 `7.6k` star

![_20261224_081256.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/24/_20261224_081256.png)


## 为什么"电脑管家"越清越没用？

我自己的情况很典型：C 盘 118GB，系统占一部分，剩下的被各种东西蚕食——

- 开发工具的缓存（Node.js、Rust、Gradle、Swift…）散落在十几个隐藏目录里
- 浏览器缓存、日志、更新包
- Docker 的构建缓存
- AI 工具留下的旧日志和临时下载
- 各种应用卸载后的残留

"电脑管家"们的问题在于：它们清理的往往是**表面可清理项**，对开发者工具、AI 模型这类"新型空间黑洞"基本无能为力，而且清理规则不透明，你根本不知道它删了什么、为什么删。

## MangoDisk 能做什么

### 1. 深度清理：把散落的缓存集中找出来

这是我觉得最实用的功能。它把清理项分成几大类：

- **系统与用户缓存**：临时文件、诊断数据、可重新生成的缓存
- **应用缓存**：常用应用的缓存、日志、更新包
- **浏览器数据**：Chrome、Edge、Firefox、Brave、Arc、Opera 等
- **开发工具与 Xcode**：包管理器、IDE、编译工具缓存，以及 Xcode 开发数据
- **容器缓存**：Docker 等闲置构建缓存
- **项目构建产物**：Node.js、Rust、Gradle、Swift、Python、.NET、Godot、CMake 等可重新生成的依赖和构建目录
- **AI 工具**：ChatGPT、Codex、Claude 等留下的缓存、旧日志和临时下载
- **AI 模型**：Ollama、LM Studio、Hugging Face、ComfyUI 的本地模型（需手动选择，删了要重新下载）

智能推荐可以一键选出适合清理的项目，也可以逐项确认，清理前能看到预计释放的空间。对我这种开发者来说，光"项目构建产物"和"AI 模型"这两项就值回票价。

![_20261223_224920.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/24/_20261223_224920.png)

### 2. 大文件清理 & 重复文件清理

- **大文件清理**：快速找出最占空间的文件，旧安装包、视频、归档文件一目了然
- **重复文件清理**：**按文件内容**识别重复项，不会把同名但内容不同的文件误判。智能选择为每组至少保留一份

### 3. 磁盘空间分析

支持**矩形图**和**旭日图**两种视图，可自定义显示层级，配合文件列表逐层浏览。

更实用的是**空间变化**功能：开启扫描记录后，对比同一磁盘的两次扫描，能看到哪些文件和文件夹的占用发生了变化。清理后再扫一次，还能确认空间到底是从哪儿腾出来的。

![_20261224_081526.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/24/_20261224_081526.png)

### 4. 隐私清理

清理浏览记录、搜索记录、Cookie、最近使用项目和剪贴板内容，减少使用痕迹。

### 5. 系统工具

- **应用卸载与残留清理**：卸载时一并清理缓存、设置和残留文件
- **启动项管理**：关闭不必要的自启动项，随时可恢复
- **系统优化**：调整影响性能或日常使用的不必要设置
- **系统维护**：修复搜索异常、图标错乱、无声或网络异常等常见问题
- **右键菜单（Windows）**：按菜单位置或所属应用管理菜单项，还能添加"复制路径""打开终端"等常用操作

### 6. 系统监控 & AI 解读

实时监控 CPU、GPU、内存、网络和磁盘，支持菜单栏、任务栏、系统托盘或桌面悬浮窗显示，外观可自定义。

**AI 解读**是个亮点：看不懂某个条目、不确定操作后的影响时，它会结合条目说明和当前扫描结果，解释用途与注意事项。深度清理、隐私清理、启动项管理、系统优化和系统维护都支持。

## 安全性：这是我敢推荐的关键

清理工具最怕的就是"清出问题"。MangoDisk 在这一点上做得比较克制：

具体来说：

- **默认只读扫描**，清理、删除、卸载或修改系统设置前会先列出内容，确认后才执行
- 操作结果保存在**历史记录**中，可追溯
- 系统优化**只执行内置且经过验证的设置项**，不支持任意注册表路径、终端命令或脚本
- 更改后会重新读取系统状态；高风险、需要管理员权限或重启的项目会提前提示
- 清理规则独立维护，第三方项目仅作线索，候选规则必须核对可靠来源、明确安全边界并通过真实系统验证才会收录
- **规则库和修改记录完全公开**：[github.com/harry0703/MangoDisk/tree/main/src-tauri/crates/mangodisk-core/rules](https://github.com/harry0703/MangoDisk/tree/main/src-tauri/crates/mangodisk-core/rules)

当然，官方也明确提示：清理、彻底删除和卸载后可能无法恢复，操作前请确认所选内容并备份重要数据。

## 安装方式

官网下载页：[mangodisk.app/zh/download](https://mangodisk.app/zh/download)  
GitHub Releases：[github.com/harry0703/MangoDisk/releases/latest](https://github.com/harry0703/MangoDisk/releases/latest)



## 还有命令行版（CLI）

适合终端党和脚本用户，和桌面版共用同一套安全清理引擎。macOS 用 Homebrew 装 `mangodisk-cli`，Windows 用 PowerShell 或 WinGet 装 `MangoDisk.CLI`。Linux 暂未提供独立预编译包，需从源码构建。

常用命令：

```sh
# 扫描并列出可清理内容，不做修改
mangodisk clean

# 按桌面版的智能推荐执行清理
mangodisk clean --apply

# 预览全部可选内容，不删除文件
mangodisk clean --apply --selection all --dry-run

# 输出 JSON，便于脚本处理
mangodisk clean --format json --no-progress
```

注意：`mangodisk clean` 默认只扫描不修改，非交互环境执行清理还需加 `--yes` 明确确认。



## 写在最后

用了一周，最大的感受是**"透明"**——每一项清理都能看到是什么、为什么、预计释放多少，而不是点一下"一键清理"然后听天由命。C 盘从爆红回到了 30% 左右的占用，开发工具缓存和 AI 模型是主要贡献项。

当然它也不是银弹：AI 模型删除后需要重新下载，项目构建产物清理后下次构建要重新拉依赖，这些都需要自己权衡。但至少，**选择权在你手里**。

