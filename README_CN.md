# BETAFPV Configurator

[English](README.md)

## 开发者

### 环境要求
- 安装 **Visual Studio Code**（或其他编辑器）：https://code.visualstudio.com/
- 安装 **node.js 22.12 或更高版本**（已在 Node.js 26 上测试）：https://nodejs.org/en/download/
- 安装 **nvm**（推荐，用于管理 Node.js 版本）：
  - Windows：[nvm-windows](https://github.com/coreybutler/nvm-windows/releases)（`nvm-setup.zip`）
  - macOS / Linux：[nvm](https://github.com/nvm-sh/nvm)

### 快速开始
克隆项目到本地：
```
git clone git@github.com:BETAFPV/BETAFPV_Configurator.git
```

通过 VS Code 打开项目文件夹，在菜单栏的 **Terminal** 中新建终端并输入以下命令：
```
# 安装并切换 Node.js 版本
nvm install 26
nvm use 26

# 安装所有依赖包
npm install

# 启动 Electron 程序
npm start
```

首次启动时，Electron 会自动下载其运行程序。

### 原生模块
`serialport` 和 `node-hid` 已为 Windows/macOS/Linux 提供预编译的原生二进制文件（N-API，ABI 稳定），
因此 `npm install` 之后**无需重新编译**——请不要运行 `electron-rebuild`。该工具早于这些包当前的预编译机制，
会强制使用 `node-gyp` 从源码重新编译，可能失败（缺少完整的原生编译工具链），或静默生成损坏/不匹配的二进制文件，
导致串口/USB 设备无法识别且没有任何错误提示。如果确实遇到 `NODE_MODULE_VERSION mismatch` 错误
（表示没有与当前平台匹配的预编译文件），请改用仍在维护的替代工具：
```
npx @electron/rebuild
```

npm 11 及以上版本在运行依赖包的安装脚本前需要确认，可能会对 `node-hid` 和 `@serialport/bindings-cpp`
给出警告。两者无需安装脚本即可正常工作（使用预编译文件）。如需一次性允许并消除警告：
```
npm install-scripts approve node-hid @serialport/bindings-cpp
```

### 打包
```
npm run package-win          # Windows x64   -> ./Windows
npm run package-linux        # Linux x64     -> ./Linux
npm run package-mac-x64      # macOS Intel   -> ./Mac
npm run package-mac-arm64    # macOS Apple Silicon -> ./Mac
```

### 常见问题（Windows）
若在 VS Code 终端输入命令时出现以下错误：*无法加载文件 xxx.ps1，因为在此系统上禁止运行脚本*。解决方案如下：
- 按下 **Win+R**，输入 **powershell**，回车或确定。
- 输入 **Set-ExecutionPolicy RemoteSigned**，回车。
- 输入 **y**，回车。
