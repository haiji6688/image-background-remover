# Remove.bg Cloudflare Worker

最精简的抠图 API 服务，部署在 Cloudflare Workers。

## 部署步骤

1. 安装 Wrangler:
```bash
npm install -g wrangler
```

2. 登录 Cloudflare:
```bash
wrangler login
```

3. 设置 Remove.bg API Key:
```bash
wrangler secret put REMOVE_BG_API_KEY
```

4. 部署:
```bash
npm run deploy
```

## 使用方法

```bash
curl -X POST https://your-worker.workers.dev \
  -F "image=@photo.jpg"
```

返回 PNG 格式的抠图结果。
