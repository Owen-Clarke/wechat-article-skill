---
name: wechat-article
description: 抓取微信公众号文章正文内容
---

# 微信公众号文章抓取

根据用户提供的微信文章 URL，抓取并提取正文内容。

## 方法

```bash
curl -sL --max-time 15 \
  -H "User-Agent: Mozilla/5.0 (Linux; Android 14; Pixel 8 Pro) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Mobile Safari/537.36" \
  "<URL>" 2>/dev/null | sed -n '/id="js_content"/,/<div class="rich_media_area_extra/p'
```

## 后续处理

提取到的 HTML 片段中，`id="js_content"` 的 div 包含正文。去除 HTML 标签后返回纯文本内容给用户。如果文章需要展开（有 `style="visibility: hidden"` 或 `overflow: hidden` 特征），告知用户可能需要手动展开。
