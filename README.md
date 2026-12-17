# 心智花园 Mind Garden

一个纯静态的自我探索网页：不依赖服务器、数据库或付费服务，答题进度和报告结果只保存在访问者自己的浏览器中。

## 题库构成

共 160 道题：

- 60 道：原创 16 型人格探索题；
- 50 道：IPIP-50 大五人格题目；
- 50 道：原创五维心智探索题。

## 授权与来源

### IPIP-50 题目

IPIP（International Personality Item Pool，<https://ipip.ori.org>）题目与量表属于公共领域（Public Domain），可复制、修改、翻译和使用。

本项目中的中文 IPIP-50 文字为项目整理翻译稿，不是 IPIP 官方中文版，也未经过本项目独立的心理测量学信效度验证。

### 原创探索题目

16 型人格探索题和五维心智题目为本产品原创探索题，不是经过标准化验证的临床量表，不应与大五人格量表混算或互相替代。

### 代码许可

项目网页代码采用 MIT License，详见 [LICENSE](LICENSE)。原创探索题目的文本按 CC BY 4.0 署名方式共享：转载或改编时需注明“心智花园 Mind Garden”并附上仓库链接；如改编题目，需注明改动。

## 使用边界

本工具仅用于自我反思、成长记录和娱乐参考，不是临床心理测验或诊断工具。结果不代表人格优劣，也不应用于招聘、医疗、法律、教育评价等高风险决策。单次自评会受到当时心情、情境和题目理解方式影响。

## 隐私说明

- 答题进度和最近一次报告保存在浏览器 `localStorage` 中，网页本身不会主动上传答案；
- GitHub Pages 可能为安全和访问统计记录访问者 IP 地址；
- 如果仓库公开，网页源代码和题目文本也可被其他人查看。

## GitHub Pages 部署

仓库包含两个 GitHub Actions 工作流：

- `.github/workflows/sync-index.yml`：把 `index.html` 快照提交到 `main` 分支；
- `.github/workflows/deploy-pages.yml`：检查出仓库中的静态文件并部署到 GitHub Pages。

首次发布时，需要在已登录的浏览器中打开仓库 **Settings → Pages**，把 **Build and deployment → Source** 选择为 **GitHub Actions**。保存后，推送 `main` 分支即可自动部署；最终地址为：

`https://<GitHub用户名>.github.io/mind-garden/`

## 文件结构

```text
index.html                          # 单文件网页：样式、题目、计分逻辑和报告都在此文件内
README.md                           # 项目说明、授权、隐私和部署信息
LICENSE                             # 网页代码 MIT 许可
.nojekyll                           # 告知 GitHub Pages 不启用 Jekyll 处理
.github/workflows/sync-index.yml   # 同步 index.html 快照到 main 分支
.github/workflows/deploy-pages.yml # 部署静态站点到 GitHub Pages
```
