# 📊 Git Repo Recap (Git Wrapped)

这是一个纯前端运行的 Git 仓库年度总结生成器。灵感来源于 "Spotify Wrapped"，它可以分析你的 Git 提交历史，并生成一份包含可视化图表和有趣数据的年度报告。

## ✨ 功能特点
<img width="1076" height="684" alt="image" src="https://github.com/user-attachments/assets/7e07913b-ec20-4c70-a143-1481e470d841" />

* **🛡️ 隐私安全**：所有数据解析都在浏览器本地完成，不会将你的代码或日志上传到任何服务器。

* **📈 详细统计**：

  * 总提交次数 (Commits)

  * 代码行数变动 (Insertions/Deletions)

  * **MVP 核心贡献者**：找出提交次数最多的人。

  * **最长连击 (Streak)**：计算连续提交代码的最长天数。

  * **效率周报**：分析你在一周中最喜欢哪天提交代码。

  * **熬夜检测**：看看你是否有深夜提交代码的习惯。

  * **关键词云**：分析提交信息中的高频词汇 (Fix, Feat, Refactor 等)。

* **🎨 炫酷界面**：深色模式卡片风格，带有流畅的加载动画。

## 🚀 如何使用

这个工具不需要安装任何依赖，也不需要构建过程。

### 方法 1：直接运行

1. 下载本项目中的 `index.html` 文件。

2. 双击在浏览器中打开。

3. 按照网页提示进行操作。

### 方法 2：部署到 GitHub Pages

你可以将此仓库 Fork 并开启 GitHub Pages，即可拥有一个在线的分析工具。

## 📋 获取 Git 日志

为了让工具分析你的仓库，你需要提供标准格式的日志。请在你的 Git 项目根目录下运行以下命令：

```bash
git log --pretty=format:"COMMIT::%h|%an|%ad|%s" --date=iso --shortstat > git_log.txt
```

或者直接在终端运行（不需要保存文件），然后复制输出内容：

```bash
git log --pretty=format:"COMMIT::%h|%an|%ad|%s" --date=iso --shortstat
```

**操作步骤：**

1. 运行上述命令。

2. 复制终端输出的所有内容（或生成的 `git_log.txt` 内容）。

3. 粘贴到网页的输入框中。

4. 点击 **"生成年度总结"**。

## 🛠️ 技术栈

* **HTML5 / CSS3 / JavaScript (ES6+)**

* 无第三方库依赖 (No Frameworks, No Libraries)

* 纯手写 CSS 动画与布局

## 🤝 贡献

欢迎提交 Issue 或 Pull Request 来改进算法、增加新的统计维度或优化 UI。

## 📄 许可证

MIT License
