# Anime Main 模板项目文档（中文）

本项目为 Colorlib 出品的 Anime 主题静态网页模板，适用于动漫/影视内容展示类站点。包含首页、分类、观看、博客、登录/注册等页面，集成多款常用前端插件与响应式布局。

重要：模板包含版权要求。请遵循 Colorlib 许可条款，未经许可请勿移除版权信息。

- 模板来源与许可：https://colorlib.com/wp/templates/ 与 https://colorlib.com/wp/licence/
- 项目根目录相对路径：anime-main/

---

## 1. 快速开始

- 直接预览：用浏览器打开 anime-main/index.html 即可本地预览。
- 推荐本地静态服务（避免部分资源受 file:// 限制）：
  - 若已安装 Node.js，可用任意静态服务器工具（如 `npx serve`）在 anime-main/ 目录启动。
  - 或使用 VS Code Live Server 插件。

资源路径均为相对路径，开箱可用，无需构建即可预览。仅当你要改 Sass 才需要编译步骤（见第 6 节）。

---

## 2. 目录结构与用途

- index.html：网站首页（Hero 轮播、Trending/Popular/Recent 模块、侧边栏 Top Views/评论）。
- categories.html：分类列表页（含筛选/排序 UI，右侧同样有 Top Views/评论块）。
- anime-watching.html：观看页（Plyr 播放器播放 ./videos/1.mp4，含评论与评论表单）。
- 其他页面（未展开）：anime-details.html、blog.html、blog-details.html、login.html、signup.html、main.html。

- css/：构建出的样式及三方样式
  - bootstrap.min.css、font-awesome.min.css、elegant-icons.css
  - plyr.css（播放器）、nice-select.css（下拉美化）、owl.carousel.min.css（轮播）
  - slicknav.min.css（移动端菜单）、style.css（站点主样式）
- js/：脚本与插件
  - jquery-3.3.1.min.js、bootstrap.min.js
  - jquery.slicknav.js（移动菜单）、owl.carousel.min.js（轮播）
  - mixitup.min.js（内容筛选/排序）、jquery.nice-select.min.js（下拉美化）
  - player.js（Plyr 整合）、main.js（站点主交互初始化）
- sass/：Sass 源码（style.scss 为入口）
  - _variable.scss（颜色/字体等变量）、_mixins.scss（混入）、_base.scss（基础样式）
  - _header.scss、_hero.scss、_product.scss、_anime-details.scss、_anime-watching.scss
  - _breadcrumb.scss、_blog.scss、_blog-details.scss、_login.scss、_signup.scss
  - _footer.scss、_responsive.scss（响应式）
- fonts/：图标字体（ElegantIcons、Font Awesome）
- img/：站点图片资源（logo、hero、trending/popular/recent、sidebar、blog、anime 等）
- videos/：视频示例（1.mp4）及封面（anime-watch.jpg）
- Source/：第三方库的压缩包备份（不参与运行）
- readme.txt：Colorlib 模板使用须知（版权与许可）

---

## 3. 技术栈与插件

- 前端基础：HTML5、Sass/CSS3、jQuery
- 框架与库：
  - Bootstrap 4（布局与组件）
  - Owl Carousel（轮播）
  - SlickNav（移动端导航）
  - MixItUp（列表筛选/排序，配合 .filter__gallery/.filter__controls）
  - Nice Select（下拉框美化）
  - Plyr（HTML5 视频播放器）
  - Font Awesome / Elegant Icons（图标）
- 字体：Google Fonts Oswald、Mulish（通过 CDN 引用）

---

## 4. 页面与模块说明

1) Header（页眉）
- 位置：所有页面头部，类名 .header
- 组成：logo、主导航（.header__menu.mobile-menu）与右侧搜索/个人图标
- 交互：SlickNav 将主导航在移动端转为折叠菜单，插入到 #mobile-menu-wrap

2) Hero（首页横幅）
- 位置：index.html 的 .hero
- 结构：.hero__slider.owl-carousel 内部若干 .hero__items
- 背景：通过 data-setbg 属性和 main.js 的 “Background Set” 逻辑设置背景图
- 交互：Owl Carousel 轮播，带左右箭头、淡入淡出动画、自动播放

3) 产品/内容卡片模块
- Trending/Popular/Recently/Live 等模块使用统一的卡片结构：
  - .product__item 包含 .product__item__pic（背景图、角标 ep/comment/view）与 .product__item__text（标签列表、标题）
  - 背景同样通过 data-setbg 设置

4) 侧边栏（Top Views / New Comment）
- .product__sidebar__view：含筛选标签（Day/Week/Month/Years），MixItUp 用于筛选 .filter__gallery 下各项
- .product__sidebar__comment：最新评论列表（图片、类型标签、标题、浏览数）

5) Breadcrumb（面包屑）
- categories.html、anime-watching.html 顶部的 .breadcrumb-option

6) 观看页（anime-watching.html）
- 播放器区域：#player 视频标签由 Plyr 初始化，支持海报、字幕轨道
- 剧集列表：.anime__details__episodes 下若干链接
- 评论 & 表单：静态演示内容（需后端对接才具备提交/展示功能）

---

## 5. 主交互脚本（js/main.js）

初始化逻辑摘要：
- 预加载动画：window load 后隐藏 .loader 与 #preloder
- 筛选高亮：点击 .filter__controls li 切换 active
- MixItUp：若存在 .filter__gallery 则实例化 mixitup 容器
- 背景图设置：遍历 .set-bg，根据 data-setbg 设置背景图片
- 搜索层：.search-switch 打开 .search-model，.search-close-switch 关闭并清空 #search-input
- 移动导航：对 .mobile-menu 调用 slicknav，插入到 #mobile-menu-wrap
- Hero 轮播：对 .hero__slider 初始化 OwlCarousel（淡入/淡出、自动播放、禁止拖拽）
- 播放器：new Plyr('#player', { controls, seekTime: 25 })
- 下拉美化：$('select').niceSelect()
- 返回顶部：#scrollToTopButton 平滑滚动至页面顶部

注意：
- 某些页面无相关 DOM 节点（例如首页无 #player），Plyr 初始化在无匹配节点时不会影响其他页面。
- 若移除某插件，对应初始化段也应同步注释或删除。

---

## 6. Sass 架构与样式定制

- 入口：sass/style.scss（按模块依次 import 各 partial）
- 变量文件：sass/_variable.scss
  - 颜色：$primary-color: #e53637、$secondary-color: #0c2b4b、$heading-color 等
  - 背景/边框：$background、$background-2、$border、$border-1
  - 字体族：$fm-unna、$fm-nunito
- 建议的定制方式：
  1) 改配色：仅修改 _variable.scss 的颜色相关变量
  2) 调布局/模块：定位到对应 partial（如 _hero.scss、_product.scss、_header.scss）
  3) 响应式：在 _responsive.scss 内调整断点与规则
- 编译建议：
  - 使用 Dart Sass（例如：`sass sass/style.scss css/style.css --no-source-map --style=compressed`）
  - 确保在 anime-main/ 目录下执行，输出覆盖 css/style.css

---

## 7. 资源与路径说明

- 图片：img/ 下按模块分类（hero/trending/popular/recent/sidebar/blog/anime 等）
- 视频：videos/1.mp4 为示例视频，anime-watching.html 默认引用该文件
- 字体：fonts/ 内置图标字体，全局通过对应 CSS 自动加载
- 外链：Google Fonts 经 CDN 加载，需联网才能正常显示指定字体

---

## 8. 二次开发与集成建议

- 数据接入：
  - 静态内容可由后端模板引擎（如 Blade、Thymeleaf、Jinja2）或前端构建（如 React/Vue）替换为动态数据
  - 产品卡片与侧栏条目建议抽象为可复用组件/片段
- 交互扩展：
  - 分类筛选：继续使用 MixItUp，通过 data-filter/data-sort 实现更精细筛选与排序
  - 播放器：Plyr 可接入 HLS/DASH（需相应适配，如 hls.js），或定制控制栏
- 性能优化：
  - 合并与压缩资源（CSS/JS）、启用缓存、按需引入插件
  - 图片懒加载、使用现代格式（WebP/AVIF），在不破坏视觉的前提下压缩
- 访问性与多语：
  - 为图像添加合适的 alt 文本
  - 将文案抽出为字典文件，按需切换语言

---

## 9. 部署指南

- 静态托管：GitHub Pages、Vercel、Netlify、Nginx/Apache 等任意静态服务器均可
- 基本要求：
  - 保持目录结构与相对路径
  - 若启用路由或需要后端，请将静态资源目录映射正确
- HTTPS：若外部引用（如 Google Fonts），生产环境建议启用 HTTPS

---

## 10. 许可与版权

- readme.txt 明确：未购买商业许可不得移除模板版权信息（页脚版权注释亦有强调）
- 如需商业使用或去除版权，请前往 Colorlib 购买相应许可证并遵循其条款

---

## 11. 常见问题（FAQ）

- 本地打开没有样式/图标？
  - 确认路径是否正确，须在 anime-main/ 下打开 index.html；若使用服务端，请确保静态资源可被访问
- 轮播/筛选无效果？
  - 检查控制台是否报错，确认 jQuery 与插件引入次序与 main.js 引入在最后
- 播放器不显示控件？
  - 确认引入了 css/plyr.css 与 js/player.js，且页面存在 id="player" 的 video

---

## 12. 变更记录

- 2025-10-07
  - 新增：中文项目文档（本文件），系统性说明结构、交互、Sass 架构、二次开发与部署要点
  - 基于以下文件核验：index.html、categories.html、anime-watching.html、js/main.js、sass/style.scss、sass/_variable.scss