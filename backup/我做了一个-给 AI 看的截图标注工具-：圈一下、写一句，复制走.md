

最近在工作里做原型和写蓝图方案，页面和文档要频繁调整格式。每次跟 AI 提修改需求，都是同一个流程：先巴拉巴拉说一大堆，描述不清楚；截个图发过去，又得再说半天"是这块有问题"。

痛点很明确：**截图能定位，但 AI 不知道你圈的是哪里、想改成什么样；文字能说清动作，但定位又得靠嘴描述。** 两者割裂，来回拉扯。

于是我想要的工具很简单：**在图上圈出要改的地方，打上编号，再按编号写清楚要改什么，最后整个喂给 AI。** 图形负责定位，编号负责对应，一句话负责说明动作。

正好现在 AI 工具发展得快，有想法分分钟就能做出来。于是我用 AI 做了这款工具，现在发出来和家人们分享。

项目地址：[https://github.com/xiuji008/xj-snapnote](https://github.com/xiuji008/xj-snapnote)


## SnapNote 是什么

一句话：**给 AI 看的截图标注工具。按一个热键，拖一下，写一句，复制走。**

本地优先，不联网、不上传、不需要账号。

## 它怎么解决问题

核心是「**一个圈 + 一句话**」组合成可传递的指令：

- **图形负责定位**——框、圆、箭头、画笔、写字，圈出问题区域
- **编号负责对应**——每个标注自动编号，图上显示徽标，右侧清单同步
- **一句话负责说明动作**——每条标注配一句说明，动作可选「修改 / 新增 / 删除 / 替换 / 说明」

最后 `完成并复制`，Markdown 说明进剪贴板，图片也能一键复制，文字和图片一起粘给 AI 就行。

## 主要功能

- **跨屏截取**：拖拽框选、点击窗口、全屏截图；支持多显示器，自动排除软件自身窗口
- **可视化标注**：方框 / 圆框、箭头、画笔、写字，可调颜色与线宽，标注可移动、改色、删除，支持撤销 / 重做
- **编号与说明清单**：标注自动编号，右侧清单同步展示，可直接改字
- **一键复制**：`完成并复制` 把 Markdown 写入剪贴板并存入历史；另可一键复制标注图片
- **导出与历史**：可导出 `shot.png`、`shot.original.png`、`shot.md`、`shot.json`；历史抽屉支持继续编辑、删除、在文件夹中显示

- **系统托盘**：常驻托盘，菜单含「开始截取 / 历史 / 设置 / 退出」

## 快速开始

在github release 页面下载此软件，仅支持windows ,暗转之后打开软件，快捷键 `Ctrl+Shift+A` 即可使用

下载地址：[https://github.com/xiuji008/xj-snapnote/releases/tag/v1.0.0](https://github.com/xiuji008/xj-snapnote/releases/tag/v1.0.0)

![_20261223_074532.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/23/_20261223_074532.png)


## 使用流程

1. **截一下**：按 `Ctrl+Shift+A` 或点托盘「开始截取」，屏幕变暗；拖拽框选、点击窗口选择，或点「全屏截图」，`Esc` 取消

![_20261223_074924.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/23/_20261223_074924.png)

2. **标一下**：编辑器默认选中「框」，拖出一个框后旁边立刻出现说明输入框，写一句后按 `Enter` 或点「下一条」继续。右侧清单同步显示编号与说明
![_20261223_075353.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/23/_20261223_075353.png)
3. **复制走**：点右下角「完成并复制」（或 `Ctrl+Enter`），Markdown 说明进入剪贴板并存入历史；需要图片时点「复制图片」或「保存文件夹」，把文字和图片一起粘给 AI，粘贴的文本如下图：

![_20261223_075531.png](http://chevereto.xiuji.mynatapp.cc/images/2026/12/23/_20261223_075531.png)


### 快捷键（均可选）

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl+Shift+A` | 开始截取（可在设置中修改） |
| `Esc` | 取消截取 / 关闭输入框 |
| `Enter` | 确认当前标注说明（`Shift+Enter` 换行） |
| `Ctrl+Enter` | 完成并复制 |
| `Ctrl+Z` / `Ctrl+Shift+Z` | 撤销 / 重做 |
| `Delete` | 删除选中的标注 |

所有关键操作都有带文字的按钮，不看快捷键也能全程用鼠标完成。

## 技术栈

Electron + React 19 + TypeScript + Konva.js（`react-konva`）+ Zustand + Vite，打包使用 electron-builder。

历史数据默认保存在系统 `userData/library/`，每条记录一个目录，包含 `shot.png`、`shot.original.png`、`shot.md`、`shot.json`。

## 构建与打包

```bash
npm run build     # TypeScript 类型检查 + Vite 构建
npm run package   # 构建并用 electron-builder 产出 Windows NSIS 安装包
```

安装包输出到 `release/`。首版未配置代码签名，`package.json` 已设置 `win.signAndEditExecutable: false`，避免 electron-builder 下载 `winCodeSign` 时因 Windows 软链接权限不足而失败；代价是不会用 rcedit 写入 exe 图标/元数据。需要签名或写入图标时，请以管理员身份运行（或开启 Windows 开发者模式）并改回该选项。


## 最后

这个工具解决的其实是一个很小的痛点，但每天都要重复几十次，省下来的时间就很可观。现在 AI 让"有想法就能做出来"变成现实，做个小工具不再需要多大成本。

如果你也在频繁跟 AI 提界面修改需求，欢迎试试，也欢迎提 issue 和 PR：

**https://github.com/xiuji008/xj-snapnote**




