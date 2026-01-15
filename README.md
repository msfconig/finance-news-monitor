# Finance News Monitor (财经资讯监控与 AI 分析)

一个基于 Reddit 和 LLM 的自动化财经资讯搜集与智能分析系统。

## 主要功能

- **自动化搜集**: 实时抓取 Reddit 财经社区 (wallstreetbets, stocks, investing, options 等) 的最新资讯
- **AI 智能分析**: 自动总结内容、评分 (0-10) 并按照 S/A/B/C 等级分类
  - **S级 (9-10分)**: 重大政策/央行决议/黑天鹅事件/重大并购
  - **A级 (7-8分)**: 重要财报/行业趋势变化/大宗商品异动
  - **B级 (4-6分)**: 一般财经新闻/个股分析/市场评论
  - **C级 (0-3分)**: 水贴/闲聊/无实质内容
- **智能去重**: URL/标题标准化去重，防止重复文章消耗 AI Token
- **广告过滤**: 自动过滤广告、推广等低质内容
- **实时同步**: 采用 SSE (Server-Sent Events) 技术，无需刷新即可看到最新推送
- **长列表优化**: 使用虚拟滚动技术，支持大量资讯流畅浏览
- **精美移动端 UI**: 专为移动端体验设计的极简风格

## 快速开始

### 1. 安装依赖
```bash
# 后端依赖
yarn install

# 前端依赖
cd client && yarn install
```

### 2. 配置环境
在根目录下创建 `.env` 文件:
```env
OPENAI_API_KEY=your_llm_key
OPENAI_BASE_URL=https://api.openai.com/v1
LLM_MODEL=gpt-4o-mini

# 可选：Reddit 代理配置
REDDIT_PROXY_HOST=127.0.0.1
REDDIT_PROXY_PORT=7890
```

### 3. 运行项目
```bash
# 同时启动后端和前端
npm run dev
```

## 抓取周期

默认每 **5 分钟** 自动抓取一次最新资讯。

## 技术栈

- **Backend**: Node.js, Express, SQLite, OpenAI SDK, node-schedule
- **Frontend**: React, Tailwind CSS, Lucide Icons, @tanstack/react-virtual
- **Data Source**: Reddit API

## 项目结构

```
├── src/                    # 后端代码
│   ├── index.ts           # 主入口，Express服务器
│   ├── config/            # 配置管理
│   ├── db/                # SQLite数据库操作
│   └── services/          # 服务模块
│       ├── reddit.ts      # Reddit数据抓取
│       ├── llm.ts         # LLM分析服务
│       └── notification.ts # 系统通知
├── client/                 # React前端
│   └── src/App.tsx        # 主界面（虚拟滚动优化）
└── news_monitor.db        # SQLite数据库
```

## 许可证

MIT
