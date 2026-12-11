# 六级词汇通关 · GitHub Pages 上传包（40 个话题）

本包包含完整网站：首页 1,263 条考纲主词、词性和常见中文义、18 条已核对的真题短例句，以及 40 张原创聊天卡片（每张 8 个词，共 320 个不重复的考纲词）。聊天卡片不是考试真题。

## 上传位置

**上传本文件夹里面的内容到仓库根目录，不要把外层 `cet6-github-upload-40-topics-20261211` 文件夹作为一层上传。** 上传后，仓库根目录应直接看到：

```text
index.html
app.js
style.css
ECDICT-LICENSE.txt
README.md
data/
  vocab.js
  meanings.js
chat-preview/
  index.html
  topics.html
  topics.js
  topics-page.js
  topics.css
  play.js
  progress.js
  style.css
```

根目录的 `index.html` 是词汇通关首页；`chat-preview/index.html` 是聊天话题页。**不要将 `chat-preview` 里面的文件单独传到仓库根目录，也不要用其中的 `index.html` 覆盖根目录的 `index.html`。** `data` 和 `chat-preview` 文件夹及其内部文件需要保留上述相对路径。

如果 GitHub 网页上传无法保留文件夹结构，使用 GitHub Desktop 克隆仓库后，把本包内部的文件和文件夹复制到仓库根目录，再提交并推送。上传后访问仓库 Pages 地址检查首页与聊天页。更新后可能需要短暂等待 GitHub Pages 发布完成。

练习记录只保存在当前浏览器，网站文件不含你的个人练习记录。**不要把从网站导出的 `cet6-progress.json` 上传到公开仓库**；换设备时用网站的“导入进度备份”。

释义前 30 条为人工试填，其余主要由 [ECDICT](https://github.com/skywind3000/ECDICT) 自动匹配，仍需逐条校对。ECDICT 使用 MIT 许可证，全文见 `ECDICT-LICENSE.txt`。
