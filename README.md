# Hermes Desktop

一个简洁、现代的 Hermes AI 桌面客户端，专为 Mac 用户设计。

## 功能特性

- 🤖 **本地 AI 对话** - 与 Hermes AI 模型进行本地对话，数据完全私有化
- 💬 **实时聊天** - 流畅的实时聊天体验，支持 Markdown 格式输出
- 🌓 **主题切换** - 支持深色/浅色主题
- ⚡ **快速响应** - 发送消息后显示"正在思考..."状态，让你知道程序正在处理
- 📦 **一键安装** - 提供 DMG 安装包，轻松安装使用

## 系统要求

- macOS 10.15+
- 已安装 Hermes AI（版本 0.12.0+）

## 安装步骤

### 方法一：使用 DMG 安装包（推荐）

1. 下载最新的 `Hermes-xxx.dmg` 文件
2. 双击打开 DMG 文件
3. 将 Hermes 图标拖到 Applications 文件夹
4. 启动应用即可开始聊天

### 方法二：从源码构建

```bash
# 克隆仓库
git clone <repository-url>
cd hermes-desktop

# 安装依赖
npm install

# 构建应用
npm run build

# 构建完成后，安装包位于 release/ 目录
```

## 使用说明

1. **启动应用** - 打开 Hermes Desktop
2. **开始对话** - 在欢迎页面点击输入框开始聊天
3. **模型选择** - 点击顶部的模型选择器选择使用的模型
4. **主题切换** - 点击左上角的太阳/月亮图标切换主题
5. **设置** - 点击右上角设置图标打开 Hermes Web 管理页面

## 技术栈

- Electron.js - 桌面应用框架
- React 18 - UI 框架
- TypeScript - 类型安全
- Vite - 构建工具

## 项目结构

```
hermes-desktop/
├── src/                      # React 源码
│   ├── components/           # 组件
│   │   └── ChatArea.tsx      # 聊天区域组件
│   ├── styles/               # 样式文件
│   │   └── global.css        # 全局样式
│   ├── types/                # TypeScript 类型定义
│   ├── App.tsx               # 主应用组件
│   ├── main.tsx              # 入口文件
│   └── index.css             # 入口样式
├── electron/                 # Electron 主进程代码
│   ├── main.ts               # 主进程入口
│   └── preload.ts            # 预加载脚本
├── build/                    # 构建资源
│   └── icon.png              # 应用图标
├── package.json              # 项目配置
├── tsconfig.json             # TypeScript 配置
├── vite.config.ts            # Vite 配置
└── README.md                 # 项目说明
```

## 注意事项

1. **首次运行**：由于这是未签名的开发者应用，首次运行时可能需要在系统设置 -> 隐私与安全性中允许打开
2. **Hermes 服务**：确保 Hermes AI 服务已启动（默认端口 9119）
3. **网络**：应用完全本地运行，无需网络连接

## 版本历史

- **v1.0.0** - 初始版本，支持基础聊天功能

## 许可证

MIT License