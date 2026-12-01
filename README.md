# BETAFPV Configurator

[中文](README_CN.md)

## Developers

### Requirements
- **Visual Studio Code** (or any editor): https://code.visualstudio.com/
- **Node.js 22.12 or later** (tested with Node.js 26): https://nodejs.org/en/download/
- **nvm** (recommended, to manage Node.js versions):
  - Windows: [nvm-windows](https://github.com/coreybutler/nvm-windows/releases) (`nvm-setup.zip`)
  - macOS / Linux: [nvm](https://github.com/nvm-sh/nvm)

### Getting started
Clone the project:
```
git clone git@github.com:BETAFPV/BETAFPV_Configurator.git
```

Open the project folder in VS Code, open a new terminal (**Terminal** menu) and run:
```
# Install and select Node.js
nvm install 26
nvm use 26

# Install all dependencies
npm install

# Start the Electron app
npm start
```

On first start, Electron downloads its binary automatically.

### Native modules
`serialport` and `node-hid` ship prebuilt native binaries (N-API, ABI-stable) for
Windows/macOS/Linux, so **no rebuild step is required** after `npm install` — do not run
`electron-rebuild`. That tool predates these packages' current prebuild mechanism and will
force an unnecessary from-source `node-gyp` recompile, which can fail (missing a full native
toolchain) or silently produce a broken/mismatched binary, causing serial/USB device detection
to stop working with no visible error. If you ever hit an actual `NODE_MODULE_VERSION mismatch`
error (which means no prebuild matched your platform), use the maintained replacement instead:
```
npx @electron/rebuild
```

npm 11 and later ask for approval before running dependency install scripts and may warn about
`node-hid` and `@serialport/bindings-cpp`. Both work without them (they use the prebuilt
binaries). To approve them once and silence the warning:
```
npm install-scripts approve node-hid @serialport/bindings-cpp
```

### Packaging
```
npm run package-win          # Windows x64   -> ./Windows
npm run package-linux        # Linux x64     -> ./Linux
npm run package-mac-x64      # macOS Intel   -> ./Mac
npm run package-mac-arm64    # macOS Apple Silicon -> ./Mac
```

### Troubleshooting (Windows)
If VS Code's terminal shows the error *"cannot be loaded because running scripts is disabled
on this system"* (for a `xxx.ps1` file):
- Press **Win+R**, type **powershell** and press Enter.
- Type **Set-ExecutionPolicy RemoteSigned** and press Enter.
- Type **y** and press Enter.
