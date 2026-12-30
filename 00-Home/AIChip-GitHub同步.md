---
type: guide
tags: [aichip/guide]
---
# GitHub 同步

← [[AIChip-首页]]

远程仓库：[NZtechpapa/AIChip](https://github.com/NZtechpapa/AIChip)

## 日常同步
```bash
git add -A
git commit -m "更新学习笔记"
git push
```

在另一台电脑上继续学习时，先拉取最新内容：

```bash
git clone git@github.com:NZtechpapa/AIChip.git
# 已经克隆过的话
git pull
```

也可以在 Obsidian 里安装社区插件 Git，用它提交和推送。

## 注意
- 课程视频和课件只保留原站链接，不把课件文件放进仓库。
- `.obsidian/workspace*.json` 等本机界面状态已加入 `.gitignore`。
