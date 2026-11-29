# Nova Explorer 交付说明

## 你最终会得到什么

一套**完整可编译的 Windows 文件管理器源码**（Nova Explorer），包含：

- 多标签 + 双栏
- 高性能虚拟列表
- 完整文件操作（复制/剪切/粘贴/重命名/批量重命名/删除）
- 搜索（应用内 + 全局热键 Alt+Space）
- 会话索引 + MFT 脚手架
- 文本/图片预览
- 收藏夹、设置、打开终端
- 高级深色质感 UI
- GitHub Actions 自动打包配置

## 两种使用方式

### 方式 A：本地编译（完全掌控）

1. 安装 Node.js LTS：https://nodejs.org/
2. 安装 Rust：https://rustup.rs/
3. 安装 Visual Studio Build Tools，勾选「使用 C++ 的桌面开发」，然后**重启电脑**
4. 打开 PowerShell：

```powershell
cd 项目目录
npm install
npm run tauri dev      # 开发运行
npm run tauri build    # 生成安装包
```

成品在：`src-tauri\target\release\bundle\`

### 方式 B：GitHub 自动打包（推荐）

1. 把整个项目推到 GitHub 仓库
2. 打开仓库的 Actions 页面
3. 推送代码后会自动编译 Windows 版本
4. 在 Artifacts / Release 里下载即可，**无需本机安装编译环境**

## 当前版本说明（v0.2）

已达到「日常可用骨架 + 丰富功能」水平。

**尚未完成的终极目标：**
- 真正的 NTFS MFT + USN Journal 瞬时全盘索引（目前是增强版 WalkDir 会话索引）
- 双栏列表与主列表完全同一套虚拟滚动组件
- 更细的权限与错误边界测试

这些会在后续版本继续补齐。

## 主要快捷键

| 快捷键 | 功能 |
|--------|------|
| Alt+Space | 全局唤起搜索 |
| Ctrl+F | 应用内搜索 |
| Ctrl+T / W | 新建/关闭标签 |
| Ctrl+C/X/V | 复制/剪切/粘贴 |
| Ctrl+A | 全选 |
| Ctrl+Shift+N | 新建文件夹 |
| F2 | 重命名 |
| Delete | 删除 |
| Alt+←/→ | 前进/后退 |
| Backspace | 上级目录 |
| F5 | 刷新 |

## 技术栈

- 前端：React 18 + TypeScript + Tailwind + 虚拟列表
- 后端：Rust + Tauri 2
- 索引：`indexer.rs` + `mft_index.rs`（可替换为真正 MFT）
