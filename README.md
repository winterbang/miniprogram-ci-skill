# Miniprogram CI Skill

A Claude Skill for using `miniprogram-ci`, the official WeChat Mini Program CI/CD tool.

## Overview

This skill provides best practices for automating WeChat Mini Program workflows including code upload, preview generation, npm building, and cloud development operations.

## Installation

```bash
npm install miniprogram-ci
```

## Quick Start

```javascript
const ci = require('miniprogram-ci')

// Create project
const project = new ci.Project({
  appid: 'wxappid',
  projectPath: './miniprogram',
  privateKeyPath: './private.key',
})

// Upload code
await ci.upload({
  project,
  version: '1.0.0',
  desc: 'Version description',
})
```

## Skill Structure

```
miniprogram-ci/         # English version
├── SKILL.md
miniprogram-ci-zh/      # 中文版
├── SKILL.md
README.md               # This file
```

## Prerequisites

1. Generate upload key from WeChat MP Admin Console
2. Configure CI server IP whitelist
3. Save `private.key` securely (do not commit to git)

## Use Cases

- **CI/CD Pipelines**: Integrate with GitLab CI, GitHub Actions, Jenkins
- **Preview Generation**: Auto-generate QR codes for PR reviews
- **Multi-environment**: Use robot IDs to manage dev/staging/prod
- **Cloud Development**: Deploy cloud functions, storage, and containers

## References

- [WeChat Official Documentation](https://developers.weixin.qq.com/miniprogram/dev/devtools/ci.html)
- [NPM Package](https://www.npmjs.com/package/miniprogram-ci)

---

*Claude Skill for miniprogram-ci*
