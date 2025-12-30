# 厦门旅游景点

一个展示厦门热门旅游景点的静态网站，使用 Vue 3 和 Element Plus 构建。

## 功能特性

- 🏝️ 展示厦门八大热门景点
- 🔍 景点搜索功能
- 📱 响应式设计，支持手机端浏览
- 🎨 精美的卡片式布局
- 💡 景点详情弹窗展示

## 技术栈

- **Vue 3** - 渐进式 JavaScript 框架
- **Element Plus** - Vue 3 组件库
- **原生 CSS** - 自定义样式和动画

## 项目结构

```
├── index.html          # 主页面
├── css/
│   └── style.css      # 样式文件
├── js/
│   └── app.js         # 应用逻辑
└── package.json       # 项目配置
```

## 本地运行

1. 克隆项目到本地
```bash
git clone https://github.com/你的用户名/仓库名.git
```

2. 直接在浏览器中打开 `index.html` 文件

或者使用本地服务器：
```bash
# 使用 Python
python -m http.server 8000

# 或使用 Node.js
npx serve
```

## 部署

项目已配置 GitHub Actions 自动部署到 GitHub Pages：

1. 将代码推送到 GitHub 仓库
2. 在仓库设置中启用 GitHub Pages
   - Settings → Pages → Source 选择 GitHub Actions
3. 推送后自动部署，访问：`https://你的用户名.github.io/仓库名`

## 包含的景点

- 鼓浪屿 - 海上花园
- 厦门大学 - 中国最美大学之一
- 南普陀寺 - 著名佛教寺庙
- 曾厝垵 - 文艺小渔村
- 厦门植物园 - 植物王国
- 环岛路 - 最美海滨公路
- 中山路步行街 - 历史商业街
- 集美学村 - 教育遗产

## 作者

曾智勇

## 许可证

MIT
