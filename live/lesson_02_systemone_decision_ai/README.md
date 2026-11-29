# 直播课 02：开营直播：以 JEV 为代表的 SystemOne 决策 AI 的前世今生

- 所属课程：企业级Agent工程架构实战营
- 课程轨道：`live`
- 导航位置：[直播课目录](../README.md)

## 配套交付物

- [JEV Playground 与配套站点](jev-playground/README.md)：包含真实 API Playground（Choice / Score / Noul、混合多问题、电商售后优化前后对照、JEV × DeepSeek 性能与准确率对比）、五种决策输出机制交互动画，以及决策 API 对照、应用场景与三阶段调优专题。

## 快速启动

需要 Node.js 22.12+：

```bash
cd live/lesson_02_systemone_decision_ai/jev-playground
npm ci
npm run build
npm test
npm start
```

启动后访问 `http://127.0.0.1:8787/playground/`（或首页 `http://127.0.0.1:8787/`）。API 密钥由页面填入并保存在当前用户本机目录 `~/.config/geektime-course/jev-playground/credentials.json`，不会写入本仓库。
