# 雪地百科 · 雪地礼鱼

一个单文件、零依赖的中文百科风格词条页。纯静态 HTML + 内联 CSS/JS，双击即可打开，也可直接托管到任意静态站点服务。

## 词条内容

**雪地礼鱼**（snowfield manners fish），别名礼鱼，属于理科，杂食性动物，外表为白色小鱼，水陆两栖，通人性。可作为观赏鱼和宠物鱼饲养，**不可食用**。

## 页面功能

| 功能 | 说明 |
|---|---|
| 自动目录 | 扫描正文 `h2` 生成，两列排布，点击平滑滚动 |
| 阅读高亮 | 滚动时自动高亮当前章节，左侧蓝色竖条同步 |
| 站内搜索 | 顶栏输入关键词回车，正文全部命中处 `<mark>` 高亮并定位到第一处，底部 toast 提示命中数量 |
| 字数统计 | 实时统计正文纯文本字数，显示 `当前/800` |
| 信息栏 | 右侧 sticky 卡片，含手绘小鱼 SVG（游动动画），空值字段自动隐藏 |
| 回到顶部 | 滚动超过 400px 浮现 |
| 响应式 | ≤900px 时信息栏上移、目录单列、标题缩小 |
| 无障碍 | 支持 `prefers-reduced-motion`，语义化标签 + aria 属性 |

## 文件结构

```
snow-wiki/
├── index.html      # 词条主页（全部样式与脚本内联）
├── 404.html        # 自定义 404，自动引导回首页
├── .nojekyll       # 关闭 GitHub Pages 的 Jekyll 处理
└── README.md
```

## 本地预览

直接双击 `index.html`，或在目录内启动任意静态服务器：

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

然后访问 `http://localhost:8080`。

## 部署到 GitHub Pages（公开可见）

1. 打开 <https://github.com/new>
2. **Repository name** 填 `snow-wiki`，可见性选 **Public**，点 **Create repository**
3. 点 **Add file → Upload files**，把 `index.html` 和 `404.html` 拖进上传区
4. 点 **Commit changes**
5. 进 **Settings → Pages**：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main`，目录选 `/ (root)`
   - 点 **Save**
6. 等 1～2 分钟，访问：

```
https://<你的GitHub用户名>.github.io/snow-wiki/
```

以后改内容，直接在仓库里编辑 `index.html` 提交，Pages 会自动重新发布。

## 其他托管方式

- **Netlify Drop**：<https://app.netlify.com/drop> —— 把整个 `snow-wiki` 文件夹拖进去，几秒出公网链接
- **Cloudflare Pages**：连接仓库或直接上传，免费额度充足
- **Vercel**：导入仓库，框架预设选 Other，直接部署

## 自定义

- 主题色：改 `:root` 里的 `--blue`
- 字数上限文案：搜索 `800`（出现在 `char-count` 的初始值与 `updateCount` 函数中）
- 新增章节：在 `<article id="entry-body">` 里加 `<section id="xxx"><h2>标题</h2>...</section>`，目录和高亮自动跟进
- 新增信息栏字段：在 `.infobox dl` 里加 `<div class="row"><dt>字段名</dt><dd>值</dd></div>`，值留空则整行自动隐藏

---

本词条内容由用户贡献，仅用于趣味展示。
