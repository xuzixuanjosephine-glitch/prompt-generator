# 提示词生成器 — 部署指南

一键将剧本拆解为 AI 视频提示词的产品网站。

---

## 部署步骤（预计 10 分钟）

### 第 1 步：获取 Anthropic API Key（2 分钟）

1. 打开 https://console.anthropic.com
2. 注册账号（新用户自动获得 $5 免费额度）
3. 进入 **API Keys** 页面，点击 **Create Key**
4. 复制生成的 Key（格式为 `sk-ant-...`），**妥善保存**

### 第 2 步：注册 Vercel 账号（1 分钟）

1. 打开 https://vercel.com
2. 点击 **Sign Up**，推荐用 GitHub 账号登录
3. 如果没有 GitHub 账号，先去 https://github.com 注册一个

### 第 3 步：上传代码到 GitHub（3 分钟）

1. 登录 GitHub，点击右上角 **+** → **New repository**
2. 仓库名填 `prompt-generator`，选 **Public** 或 **Private** 都行
3. 点击 **Create repository**
4. 把本项目的所有文件上传到这个仓库：
   - 方法 A（推荐）：在仓库页面点击 **uploading an existing file**，把整个项目文件夹里的内容拖进去
   - 方法 B：如果你会用 git 命令行：
     ```bash
     cd prompt-generator
     git init
     git add .
     git commit -m "初始提交"
     git branch -M main
     git remote add origin https://github.com/你的用户名/prompt-generator.git
     git push -u origin main
     ```

### 第 4 步：在 Vercel 部署（3 分钟）

1. 打开 https://vercel.com/new
2. 点击 **Import Git Repository**，选择刚才创建的 `prompt-generator` 仓库
3. 在 **Configure Project** 页面：
   - **Framework Preset** 选择 **Vite**
   - **Build Command** 保持默认 `vite build`
   - **Output Directory** 保持默认 `dist`
4. 展开 **Environment Variables**，添加一个环境变量：
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: 粘贴你在第 1 步获取的 API Key
5. 点击 **Deploy**
6. 等待约 1 分钟，部署完成后会得到一个 URL（如 `prompt-generator-xxx.vercel.app`）

### 第 5 步：访问你的网站

部署完成后，Vercel 会给你一个免费的网址，直接访问即可使用。

---

## 可选：绑定自定义域名

1. 在 Vercel 项目的 **Settings** → **Domains** 中添加你的域名
2. 按照 Vercel 提示，在你的域名注册商处添加 DNS 记录
3. 等待 DNS 生效（通常几分钟到几小时）

---

## 项目结构说明

```
prompt-generator/
├── api/
│   └── chat.js          # Vercel Serverless Function（API 代理，保护 Key）
├── public/
│   └── favicon.svg      # 网站图标
├── src/
│   ├── App.jsx          # 主应用组件（所有页面）
│   └── main.jsx         # React 入口
├── .env.example         # 环境变量示例
├── .gitignore           # Git 忽略文件
├── index.html           # HTML 入口
├── package.json         # 依赖配置
├── vercel.json          # Vercel 路由配置
└── vite.config.js       # Vite 构建配置
```

### 安全说明

- API Key 存储在 Vercel 的环境变量中，**不会暴露在前端代码里**
- 前端调用 `/api/chat`，由 Vercel Serverless Function 转发请求到 Anthropic
- 用户无法在浏览器中看到你的 API Key

---

## 常见问题

**Q: 部署后打开是空白页？**
A: 检查 Vercel 的 Build Logs，确认没有构建错误。最常见的问题是 Node.js 版本，确保 Vercel 使用 18+ 版本。

**Q: 拆解功能报错？**
A: 检查 Vercel 的 Function Logs（Settings → Logs），确认 ANTHROPIC_API_KEY 环境变量已正确设置。

**Q: 怎么更新网站内容？**
A: 修改 GitHub 仓库中的代码并 push，Vercel 会自动重新部署。

**Q: 免费额度用完怎么办？**
A: 在 https://console.anthropic.com 中充值。Sonnet 模型价格为输入 $3/百万token、输出 $15/百万token，日常使用成本很低。

**Q: 想加用户系统和数据库怎么办？**
A: 推荐集成 Supabase（免费），提供用户认证 + PostgreSQL 数据库。后续可以告诉我，我帮你加上。
