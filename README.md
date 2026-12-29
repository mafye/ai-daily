# Pally · AI 每日简报

Pally 每天发到聊天里的 AI 科技新闻、Reddit / Hugging Face 科普选题和 X 热点，按日期归档成可搜索、可按标签筛选的图文卡片页。

- 在线看：https://mafye.github.io/ai-daily/
- 纯静态站，没有构建步骤，直接由 GitHub Pages 提供。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面本身（样式和交互都在这个文件里） |
| `data.js` | 全部内容：`window.AI_DAILY = [{ d: "YYYY-MM-DD", items: [...] }]` |
| `.nojekyll` | 告诉 Pages 别用 Jekyll 预处理 |

每条卡片：`{ c: "news|reddit|hf|x", t: 标题, s: 摘要, u: 链接, g: "标签|标签" }`

## 加新的一天

在 `data.js` 数组开头加一段：

```js
{
  "d": "2026-12-30",
  "items": [
    { "c": "news", "t": "标题", "s": "一句话摘要", "u": "https://…", "g": "标签A|标签B" }
  ]
}
```

推送后 GitHub Pages 自动更新。
