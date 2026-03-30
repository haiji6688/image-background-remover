# Remove.bg 抠图服务 MVP 需求文档

## 1. 项目概述

**项目名称：** Remove.bg 抠图 API 服务  
**目标：** 提供一个简单、快速的图片背景移除 API 服务  
**部署平台：** Cloudflare Workers  
**核心技术：** Remove.bg API

## 2. 核心功能

### 2.1 图片抠图 API
- **接口：** POST /
- **输入：** multipart/form-data 格式的图片文件
- **输出：** PNG 格式的透明背景图片
- **处理方式：** 内存处理，无持久化存储

### 2.2 技术特性
- ✅ 无服务器架构（Serverless）
- ✅ 全球 CDN 加速
- ✅ 自动扩展
- ✅ CORS 跨域支持
- ✅ 零存储成本

## 3. API 规格

### 请求示例
```bash
curl -X POST https://your-worker.workers.dev \
  -F "image=@photo.jpg"
```

### 响应
- **成功：** 200 OK，返回 PNG 图片二进制数据
- **失败：** 
  - 400 Bad Request - 未提供图片
  - 405 Method Not Allowed - 非 POST 请求
  - 500 Internal Server Error - 处理错误

## 4. 非功能需求

### 4.1 性能
- 响应时间：< 5 秒（取决于 Remove.bg API）
- 并发处理：依赖 Cloudflare Workers 自动扩展
- 图片大小限制：遵循 Remove.bg API 限制（通常 < 12MB）

### 4.2 安全
- API Key 通过环境变量安全存储
- CORS 配置允许跨域访问
- 无用户数据存储，符合隐私要求

### 4.3 成本
- Cloudflare Workers 免费额度：100,000 请求/天
- Remove.bg API：按使用量计费
- 无存储成本

## 5. MVP 范围

### ✅ 包含
- 基础抠图 API
- CORS 支持
- 错误处理
- Cloudflare 部署配置

### ❌ 不包含（后续版本）
- 用户认证
- 请求限流
- 图片缓存
- 批量处理
- Webhook 回调
- 自定义参数（尺寸、格式等）

## 6. 部署清单

- [ ] 注册 Cloudflare 账号
- [ ] 获取 Remove.bg API Key
- [ ] 安装 Wrangler CLI
- [ ] 配置环境变量
- [ ] 部署到 Cloudflare Workers
- [ ] 测试 API 功能
- [ ] 记录生产环境 URL

## 7. 成功指标

- API 可正常响应请求
- 返回正确的透明背景图片
- 错误处理正常工作
- 部署成本在预算内

## 8. 时间估算

- 开发：已完成 ✅
- 部署配置：15 分钟
- 测试验证：10 分钟
- **总计：** 25 分钟

## 9. 风险与限制

- **Remove.bg API 依赖：** 服务可用性依赖第三方 API
- **API 配额：** 需要监控 Remove.bg 使用量
- **图片质量：** 抠图效果取决于 Remove.bg 算法
- **无缓存：** 相同图片重复请求会重复调用 API

## 10. 后续优化方向

1. 添加 Cloudflare KV 缓存重复图片
2. 支持更多参数（背景颜色、输出格式）
3. 添加简单的 Web UI
4. 集成使用统计
5. 添加 API Key 认证
