---
name: tech-author-bio
description: Automatically append the standard author biography to technology and legal articles.
---

# Tech Author Bio Appender

This skill automatically appends the standardized HTML author biography block to the end of markdown articles.

## Instructions

When the user asks to "add author bio", "append the author block", or uses this skill on an article, simply append the following HTML block to the very end of the specified markdown document. Ensure it is preceded by a horizontal rule (`---`) and the heading `### 作者简介` if they don't already exist.

```markdown
---

### 作者简介

<table>
  <tr>
    <td width="120" style="vertical-align: top; padding-right: 20px;">
      <img src="./author.jpg" alt="杜冠甫" style="width: 100px; border-radius: 50%;">
    </td>
    <td style="vertical-align: top;">
      <strong>杜冠甫</strong><br>
      <span style="font-size: 0.9em; color: gray;">懂一点法律和 AI 的专利律师</span><br>
      <br>
      <em>“我只知道我自己知道的，也许我们能聊聊。”</em><br>
      个人主页：<a href="https://duguanfu.cloud">duguanfu.cloud</a>
    </td>
  </tr>
</table>
```

## Usage Example

"Please add the author bio to my new article."
-> The AI will append the exact HTML block shown above to the end of the user's article.
