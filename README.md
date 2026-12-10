# My CV

一个自包含的单页个人简历（`index.html`），无框架、无外部依赖，双击即可在浏览器打开。

## 使用

1. 打开 `index.html`，把占位内容换成你的真实信息：
   - 页头：姓名、职位、邮箱、电话、GitHub、城市
   - 「工作经历」「教育经历」「项目 / 作品」：每个 `.entry` 是一段经历，复制即可增加
   - 侧栏：技能标签、语言/证书、兴趣
2. 保存后刷新浏览器即可预览；`Cmd/Ctrl + P` 可打印或导出 PDF。

页面在桌面与手机宽度下都能正常阅读，打印时会自动去掉背景色。

## 部署到 GitHub Pages

仓库 Settings → Pages → Source 选择 `Deploy from a branch`，分支选 `master`、目录选 `/ (root)`，
保存后访问 `https://bofire.github.io/yuanpeng/` 即可。

## 结构

```
index.html   # 整份简历（内联 CSS）
README.md    # 本说明
```
