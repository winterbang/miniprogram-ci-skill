# Miniprogram CI Skill

## Purpose

This skill provides best practices for using `miniprogram-ci`, the official WeChat Mini Program CI/CD tool. It enables automated uploading, previewing, and cloud development operations without opening the WeChat Developer Tools GUI.

## When to Use

Use this skill when:
- Setting up CI/CD pipelines for WeChat Mini Programs
- Automating code uploads to WeChat MP platform
- Generating preview QR codes for testing
- Building npm dependencies for mini programs
- Deploying cloud functions, storage, or container resources
- Creating CLI tools for mini program development workflows

## Prerequisites

1. **Generate Upload Key**: Visit WeChat MP Admin Console → Development → Development Settings → "Mini Program Code Upload" to generate the private key
2. **Configure IP Whitelist**: Add your CI server public IP to the whitelist
3. **Save Private Key**: Store the downloaded `private.key` file securely (do not commit to git)

## Installation

```bash
npm install miniprogram-ci
```

## Core Concepts

### Project Object

All operations require a `Project` instance as the entry point:

```javascript
const ci = require('miniprogram-ci')

const project = new ci.Project({
  appid: 'wxsomeappid',              // Mini Program AppID
  type: 'miniProgram',               // Project type
  projectPath: './miniprogram',      // Path to project root
  privateKeyPath: './private.key',   // Path to private key
  ignores: ['node_modules/**/*'],    // Ignore patterns (glob)
})
```

**Project Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| appid | string | Yes | Mini Program or Mini Game AppID |
| projectPath | string | Yes | Absolute or relative path to project |
| privateKeyPath | string | Yes | Path to the upload private key file |
| type | string | No | `miniProgram` (default), `miniProgramPlugin`, `miniGame`, `miniGamePlugin` |
| ignores | string[] | No | Glob patterns for files to exclude |

## API Guidelines

### 1. Upload Code

Submit code to WeChat MP platform as an experience or audit version.

```javascript
const result = await ci.upload({
  project,                         // Project instance (required)
  version: '1.0.0',               // Version number (required)
  desc: 'Version description',    // Description (optional)
  setting: {                      // Compile settings (optional)
    es6: true,                    // ES6 to ES5
    es7: true,                    // Enhanced compile
    minify: true,                 // Minify all code
    codeProtect: true,            // Code protection
  },
  onProgressUpdate: console.log,  // Progress callback
  robot: 1,                       // CI robot ID (1-30)
  threads: 4,                     // Compile thread count
})
```

**Returns:** `subPackageInfo`, `pluginInfo`, `devPluginId`

**Best Practices:**
- Use semantic versioning (semver) for version numbers
- Assign different `robot` IDs for different environments (dev/staging/prod)
- Always handle errors with try-catch blocks

### 2. Preview Code

Generate a preview QR code without submitting to the platform.

```javascript
const result = await ci.preview({
  project,
  desc: 'Preview description',
  setting: { es6: true },
  qrcodeFormat: 'image',              // 'image' | 'base64' | 'terminal'
  qrcodeOutputDest: './preview.jpg',  // QR code save path
  pagePath: 'pages/index/index',      // Preview page path
  searchQuery: 'a=1&b=2',             // Launch parameters
  scene: 1011,                        // Scene value
  onProgressUpdate: console.log,
})
```

**Best Practices:**
- Use `image` format for CI artifacts
- Use `terminal` format for quick local testing
- Include timestamp in desc for tracking

### 3. Build NPM

```javascript
// Auto-detect node_modules
const warnings = await ci.packNpm(project, {
  ignores: ['some_pkg'],
  reporter: (info) => console.log(info),
})

// Manual mode for custom locations
const result = await ci.packNpmManually({
  packageJsonPath: './lib/package.json',
  miniprogramNpmDistDir: './miniprogram/',
  ignores: ['pack_npm_ignore_list'],
})
```

### 4. Get Source Map

Download source maps for error analysis.

```javascript
await ci.getDevSourceMap({
  project,
  robot: 1,
  sourceMapSavePath: './sourcemap.zip',
})
```

### 5. Cloud Development APIs

#### Upload Cloud Function

```javascript
const result = await ci.cloud.uploadFunction({
  project,
  env: 'env-id-xxx',                    // Cloud environment ID
  name: 'myFunction',                   // Function name
  path: './cloud/functions/myFunction', // Code directory
  remoteNpmInstall: true,               // Install deps in cloud
})
```

#### Upload Static Website

```javascript
await ci.cloud.uploadStaticStorage({
  project,
  env: 'env-id-xxx',
  path: './dist',       // Local directory
  remotePath: '/',      // Remote directory
})
```

#### Upload Cloud Storage

```javascript
await ci.cloud.uploadStorage({
  project,
  env: 'env-id-xxx',
  path: './assets',
  remotePath: '/assets',
})
```

#### Create Cloud Container Version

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

### 6. Proxy Configuration

```javascript
// Manual proxy
ci.proxy('http://proxy.example.com:8080')

// Auto-detect from environment variables:
// HTTPS_PROXY -> https_proxy -> HTTP_PROXY -> http_proxy -> npm config
```

## Compile Settings (setting)

| Key | Type | Description |
|-----|------|-------------|
| es6 | boolean | ES6 to ES5 transpilation |
| es7 | boolean | Enhanced compilation |
| minifyJS | boolean | Minify JavaScript |
| minifyWXML | boolean | Minify WXML |
| minifyWXSS | boolean | Minify WXSS |
| minify | boolean | Minify all code |
| codeProtect | boolean | Code obfuscation |
| autoPrefixWXSS | boolean | Auto-prefix WXSS |

## CLI Usage

Install globally for command-line access:

```bash
npm install -g miniprogram-ci
```

### Preview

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

### Upload

```bash
miniprogram-ci upload \
  --pp ./project/ \
  --pkp ./private.key \
  --appid wxappid \
  --uv 1.0.0 \
  -r 1 \
  --enable-es6 true
```

### Pack NPM

```bash
miniprogram-ci pack-npm \
  --pp ./project/ \
  --pkp ./private.key \
  --appid wxappid
```

## Complete Examples

### CI/CD Upload Script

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
    // Build npm first
    console.log('Building npm...')
    await ci.packNpm(project)

    // Upload code
    console.log('Uploading code...')
    const result = await ci.upload({
      project,
      version: process.env.VERSION || '1.0.0',
      desc: process.env.CI_COMMIT_MESSAGE || 'CI Upload',
      setting: {
        es6: true,
        es7: true,
        minify: true,
        codeProtect: true,
      },
      onProgressUpdate: (info) => console.log('Progress:', info),
      robot: process.env.CI_ROBOT || 1,
    })

    console.log('Upload successful:', result)
  } catch (error) {
    console.error('Upload failed:', error)
    process.exit(1)
  }
}

uploadMiniProgram()
```

### Generate Preview QR Code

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
    desc: `Preview-${new Date().toLocaleString()}`,
    qrcodeFormat: 'image',
    qrcodeOutputDest: './preview.jpg',
    pagePath: 'pages/index/index',
    onProgressUpdate: console.log,
  })

  console.log('Preview QR saved: preview.jpg')
}
```

## Best Practices

1. **Secret Management**: Never commit `private.key` to git. Use environment variables or secret management services.

2. **Robot Assignment**: Use different `robot` IDs (1-30) for different environments to avoid conflicts.

3. **Version Naming**: Use semantic versioning (e.g., `1.2.3`) for clear version tracking.

4. **Error Handling**: Always wrap calls in try-catch and exit with non-zero code on failure.

5. **IP Whitelist**: Ensure CI server egress IP is configured in WeChat MP Admin Console.

6. **Logging**: Use `onProgressUpdate` for detailed logs to aid debugging.

7. **NPM Build**: Run `packNpm` before upload if your project uses npm packages.

## Common Issues

| Issue | Solution |
|-------|----------|
| Key error | Verify `private.key` content and IP whitelist configuration |
| Path error | Ensure `projectPath` points to directory containing `project.config.json` |
| NPM build fails | Check that `package.json` has `miniprogram` field pointing to entry |
| Upload fails | Check version format and ensure desc length is within limits |
| Preview fails | Verify `pagePath` exists and is properly formatted |

## Third-Party Platform Development

From v1.0.28, third-party platform development is supported. Requirements:

1. Include valid `ext.json` in project root
2. Use the AppID and key of the development mini program bound to the third-party platform

## References

- [WeChat Official Documentation](https://developers.weixin.qq.com/miniprogram/dev/devtools/ci.html)
- [NPM Package](https://www.npmjs.com/package/miniprogram-ci)
