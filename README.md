# 代码改进记录

## 1. 迁移 search.ts 到 Svelte 5 runes
- 将 `src/lib/stores/search.ts`（Svelte 4 `writable`）重写为 `search.svelte.ts`，使用 `$state` + class 模式
- 所有导入处同步更新：`+layout.svelte`、`SearchModal.svelte`、`search/+page.svelte`

## 2. getAllPosts() 加模块级缓存
- 新增 `let cachedPosts: PostItem[] | null = null` 模块变量
- 首次调用后缓存结果，后续直接返回缓存
- 避免每个 load 函数重复解析所有 Markdown（构建时至少 6+ 次 `parsePost`）

## 3. Vite 插件 buildStart 加两次执行守卫
- 新增 `let built = false` 模块级标志
- `buildStart` 在 SSR 和 client 构建中各触发一次，守卫跳过第二次的清理和复制

## 4. handleHttpError 根据环境条件配置
- `process.argv.includes('build')` 时用 `'fail'`，否则 `'warn'`
- 生产构建时 404 会报错，开发时仅警告

## 5. 抽取 resolvePostImage() 函数
- 消除 `renderer.image` 和 frontmatter `image` 字段的重复路径转换逻辑
- 统一处理相对路径 → `/blog/{slug}/...` 转换和扩展名替换

## 6. 内联 nav-condense.ts 常量
- 删除 `src/lib/nav-condense.ts`
- `NAV_CONDENSE_ENTER_Y`（56）和 `NAV_CONDENSE_EXIT_Y`（20）直接内联到 `+layout.svelte`

## 7. 添加回到顶部按钮
- 浮动按钮，scrollY > 400 时显示，带透明度/位移过渡动画
- 悬停时填充 accent 色
- 响应式适配移动端位置

## 8. 补充标签和文章卡片动效
- 标签页卡片添加错峰入场动画和悬停上浮效果
- 博客列表与标签详情文章卡片入场动画增加位移和缩放变化
- 保留 `prefers-reduced-motion` 下的动效禁用逻辑

## 9. 优化搜索、文章渲染和播放器交互
- 文章 Markdown 渲染结果接入 DOMPurify 净化
- 搜索弹窗复用 Pagefind 初始化并避免旧搜索结果覆盖新输入
- 文章详情页滚动/点击监听在卸载时清理，阅读进度改为 RAF 更新
- 播放器进度条和音量条支持键盘方向键、Home、End 操作
- 博客列表和标签详情文章卡片改为 keyed each，切换时稳定重新触发动效

## 10. 修复标签卡片玻璃层
- 为标签页 `tag-card` 单独设置玻璃透明度、背景色和模糊强度
