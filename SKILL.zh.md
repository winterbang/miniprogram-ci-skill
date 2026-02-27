# Miniprogram CI 技能

## 用途

本技能提供 `miniprogram-ci` 的最佳实践，这是微信官方提供的小程序 CI/CD 工具。它可以在不打开微信开发者工具 GUI 的情况下，实现代码上传、预览生成和云开发操作的自动化。

## 适用场景

使用本技能的场景包括：
- 为微信小程序设置 CI/CD 流水线
- 自动上传代码到微信小程序平台
- 生成预览二维码用于测试
- 为小程序构建 npm 依赖
- 部署云函数、云存储或云托管资源
- 创建小程序开发工作流的 CLI 工具

## 前置条件

1. **生成上传密钥**：访问微信小程序管理后台 → 开发 → 开发设置 → "小程序代码上传" 生成私钥
2. **配置 IP 白名单**：将 CI 服务器公网 IP 添加到白名单
3. **保存私钥**：将下载的 `private.key` 文件安全保存（不要提交到 git）

## 安装

```bash
npm install miniprogram-ci
```

## 核心概念

### Project 对象

所有操作都需要 `Project` 实例作为入口：

```javascript
const ci = require('miniprogram-ci')

const project = new ci.Project({
  appid: 'wxsomeappid',              // 小程序 AppID
  type: 'miniProgram',               // 项目类型
  projectPath: './miniprogram',      // 项目根目录路径
  privateKeyPath: './private.key',   // 私钥路径
  ignores: ['node_modules/**/*'],    // 忽略规则（glob 格式）
})
```

**Project 参数说明：**

| 参数 | 类型 | 必填 | 说明 |
|-----------|------|----------|-------------|
| appid | string | 是 | 小程序或小游戏 AppID |
| projectPath | string | 是 | 项目绝对路径或相对路径 |
| privateKeyPath | string | 是 | 上传私钥文件路径 |
| type | string | 否 | `miniProgram`（默认）、`miniProgramPlugin`、`miniGame`、`miniGamePlugin` |
| ignores | string[] | 否 | 排除文件的 glob 模式 |

## API 使用指南

### 1. 上传代码

将代码提交到微信小程序平台，作为体验版或审核版本。

```javascript
const result = await ci.upload({
  project,                         // Project 实例（必填）
  version: '1.0.0',               // 版本号（必填）
  desc: '版本描述',                // 版本描述（选填）
  setting: {                      // 编译设置（选填）
    es6: true,                    // ES6 转 ES5
    es7: true,                    // 增强编译
    minify: true,                 // 压缩所有代码
    codeProtect: true,            // 代码保护
  },
  onProgressUpdate: console.log,  // 进度回调函数
  robot: 1,                       // CI 机器人编号（1-30）
  threads: 4,                     // 编译线程数
})
```

**返回值：** `subPackageInfo`（分包信息）、`pluginInfo`（插件信息）、`devPluginId`（开发插件 ID）

**最佳实践：**
- 使用语义化版本号（semver）
- 为不同环境（开发/测试/生产）分配不同的 `robot` 编号
- 始终使用 try-catch 处理错误

### 2. 预览代码

无需提交到平台，生成预览二维码。

```javascript
const result = await ci.preview({
  project,
  desc: '预览描述',
  setting: { es6: true },
  qrcodeFormat: 'image',              // 'image' | 'base64' | 'terminal'
  qrcodeOutputDest: './preview.jpg',  // 二维码保存路径
  pagePath: 'pages/index/index',      // 预览页面路径
  searchQuery: 'a=1&b=2',             // 启动参数
  scene: 1011,                        // 场景值
  onProgressUpdate: console.log,
})
```

**最佳实践：**
- CI 产物使用 `image` 格式
- 本地快速测试使用 `terminal` 格式
- desc 中包含时间戳便于追踪

### 3. 构建 NPM

```javascript
// 自动检测 node_modules
const warnings = await ci.packNpm(project, {
  ignores: ['some_pkg'],
  reporter: (info) => console.log(info),
})

// 手动模式，用于自定义位置
const result = await ci.packNpmManually({
  packageJsonPath: './lib/package.json',
  miniprogramNpmDistDir: './miniprogram/',
  ignores: ['pack_npm_ignore_list'],
})
```

### 4. 获取 Source Map

下载 source map 用于错误分析。

```javascript
await ci.getDevSourceMap({
  project,
  robot: 1,
  sourceMapSavePath: './sourcemap.zip',
})
```

### 5. 云开发 API

#### 上传云函数

```javascript
const result = await ci.cloud.uploadFunction({
  project,
  env: 'env-id-xxx',                    // 云环境 ID
  name: 'myFunction',                   // 函数名称
  path: './cloud/functions/myFunction', // 代码目录
  remoteNpmInstall: true,               // 在云端安装依赖
})
```

#### 上传静态网站

```javascript
await ci.cloud.uploadStaticStorage({
  project,
  env: 'env-id-xxx',
  path: './dist',       // 本地目录
  remotePath: '/',      // 远程目录
})
```

#### 上传云存储

```javascript
await ci.cloud.uploadStorage({
  project,
  env: 'env-id-xxx',
  path: './assets',
  remotePath: '/assets',
})
```

#### 创建云托管版本

```javascript
const result = await ci.cloud.uploadContainer({
  project,
  env: 'env-id-xxx',
  containerRoot: './container',
  version: {
    uploadType: 'package',
    flowRatio: 0,
    cpu: 0.25,
    mem: 0.5,
    minNum: 0,
    maxNum: 1,
    policyType: 'cpu',
    policyThreshold: 60,
    containerPort: 80,
    serverName: 'server',
    versionRemark: 'ci',
    envParams: '{}',
    buildDir: '',
    dockerfilePath: '',
  },
})
```

### 6. 代理配置

```javascript
// 手动设置代理
ci.proxy('http://proxy.example.com:8080')

// 自动从环境变量检测：
// HTTPS_PROXY -> https_proxy -> HTTP_PROXY -> http_proxy -> npm config
```

## 编译设置（setting）

| 键 | 类型 | 说明 |
|-----|------|-------------|
| es6 | boolean | ES6 转 ES5 |
| es7 | boolean | 增强编译 |
| minifyJS | boolean | 压缩 JavaScript |
| minifyWXML | boolean | 压缩 WXML |
| minifyWXSS | boolean | 压缩 WXSS |
| minify | boolean | 压缩所有代码 |
| codeProtect | boolean | 代码混淆保护 |
| autoPrefixWXSS | boolean | 自动补全 WXSS |

## 命令行使用

全局安装以使用命令行：

```bash
npm install -g miniprogram-ci
```

### 预览

```bash
miniprogram-ci preview \
  --pp ./project/ \
  --pkp ./private.key \
  --appid wxappid \
  --uv 1.0.0 \
  -r 1 \
  --qrcode-format image \
  --qrcode-output-dest './preview.jpg'
```

### 上传

```bash
miniprogram-ci upload \
  --pp ./project/ \
  --pkp ./private.key \
  --appid wxappid \
  --uv 1.0.0 \
  -r 1 \
  --enable-es6 true
```

### 构建 NPM

```bash
miniprogram-ci pack-npm \
  --pp ./project/ \
  --pkp ./private.key \
  --appid wxappid
```

## 完整示例

### CI/CD 上传脚本

```javascript
const ci = require('miniprogram-ci')
const path = require('path')

async function uploadMiniProgram() {
  const project = new ci.Project({
    appid: process.env.WX_APPID,
    type: 'miniProgram',
    projectPath: path.resolve(__dirname, '../miniprogram'),
    privateKeyPath: path.resolve(__dirname, '../private.key'),
    ignores: ['node_modules/**/*', '*.md'],
  })

  try {
    // 先构建 npm
    console.log('正在构建 npm...')
    await ci.packNpm(project)

    // 上传代码
    console.log('正在上传代码...')
    const result = await ci.upload({
      project,
      version: process.env.VERSION || '1.0.0',
      desc: process.env.CI_COMMIT_MESSAGE || 'CI 自动上传',
      setting: {
        es6: true,
        es7: true,
        minify: true,
        codeProtect: true,
      },
      onProgressUpdate: (info) => console.log('进度:', info),
      robot: process.env.CI_ROBOT || 1,
    })

    console.log('上传成功:', result)
  } catch (error) {
    console.error('上传失败:', error)
    process.exit(1)
  }
}

uploadMiniProgram()
```

### 生成预览二维码

```javascript
async function generatePreview() {
  const project = new ci.Project({
    appid: process.env.WX_APPID,
    type: 'miniProgram',
    projectPath: './miniprogram',
    privateKeyPath: './private.key',
  })

  await ci.preview({
    project,
    desc: `预览-${new Date().toLocaleString()}`,
    qrcodeFormat: 'image',
    qrcodeOutputDest: './preview.jpg',
    pagePath: 'pages/index/index',
    onProgressUpdate: console.log,
  })

  console.log('预览二维码已保存: preview.jpg')
}
```

## 最佳实践

1. **密钥管理**：不要将 `private.key` 提交到 git。使用环境变量或密钥管理服务。

2. **机器人分配**：使用不同的 `robot` ID（1-30）区分不同环境，避免冲突。

3. **版本命名**：使用语义化版本号（如 `1.2.3`）便于版本追踪。

4. **错误处理**：始终使用 try-catch 包裹调用，失败时以非零状态码退出。

5. **IP 白名单**：确保 CI 服务器出口 IP 已配置到微信小程序管理后台。

6. **日志记录**：使用 `onProgressUpdate` 记录详细日志，便于调试。

7. **NPM 构建**：如果项目使用 npm 包，在上传前先运行 `packNpm`。

## 常见问题

| 问题 | 解决方案 |
|-------|----------|
| 密钥错误 | 验证 `private.key` 内容和 IP 白名单配置 |
| 路径错误 | 确保 `projectPath` 指向包含 `project.config.json` 的目录 |
| NPM 构建失败 | 检查 `package.json` 是否有 `miniprogram` 字段指向入口 |
| 上传失败 | 检查版本号格式，确保描述长度在限制范围内 |
| 预览失败 | 验证 `pagePath` 是否存在且格式正确 |

## 第三方平台开发

从 v1.0.28 开始支持第三方平台开发。要求：

1. 项目根目录包含有效的 `ext.json`
2. 使用绑定到第三方平台的开发小程序的 AppID 和密钥

## 参考链接

- [微信官方文档](https://developers.weixin.qq.com/miniprogram/dev/devtools/ci.html)
- [NPM 包页面](https://www.npmjs.com/package/miniprogram-ci)
