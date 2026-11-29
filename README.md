# Nova Explorer v0.2

**高性能 · 高质感 Windows 文件管理器**

目标：响应速度对标甚至超越 Listary，视觉质感高级，融合 Arke 流畅体验 + Listary 极致搜索。

---

## 已实现功能

### 核心
- 多标签页 · 双栏 · 虚拟滚动列表 · 预览面板（文本/图片）
- 高级深色质感 UI · 类型彩色图标 · 列头排序
- 可编辑路径栏（点击输入路径回车跳转）
- 盘符侧边栏 · 收藏夹持久化

### 文件操作
- 复制 / 剪切 / 粘贴 / 重命名 / **批量重命名** / 删除 / 新建文件夹
- 双栏：复制到对面 / 移动到对面
- 在此处打开终端（PowerShell）
- 快捷键：`Ctrl+A` 全选 · `Ctrl+C/X/V` · `Delete` · `F2` · `Ctrl+Shift+N` · `↑↓`

### 搜索与性能
- `Ctrl+F` · **全局热键**（默认 `Alt+Space`，可设置）
- 智能排序 + 会话级文件索引
- 状态栏显示「索引就绪 / 构建中」
- **MFT 索引脚手架**（`mft_index.rs`）：Windows 下已预留真正 NTFS MFT + USN 接入点

### 设置
- 热键 / 隐藏文件 / 默认双栏 · 本地持久化

---

## 结构

```
src/                  React 前端
src-tauri/src/
  lib.rs              命令入口
  indexer.rs          通用内存索引
  mft_index.rs        Windows 高性能索引脚手架（待接 MFT）
.github/workflows/    Windows 自动构建
```

---

## 编译（Windows）

1. Node.js LTS  2. Rust  3. VS Build Tools（C++ 桌面开发）并重启

```powershell
npm install
npm run tauri dev
npm run tauri build
```

或推送到 GitHub 使用 Actions 自动打包。

---

## 下一阶段

1. 实现真正的 NTFS MFT + USN Journal 瞬时全盘索引
2. 双栏列表虚拟滚动统一
3. 全面稳定性测试
4. 安装包与交付文档定稿

持续开发中。
