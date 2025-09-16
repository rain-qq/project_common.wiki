## 方案概述
> 基于CSS-in-JS（很可能是vanilla-extract）并结合React Context的主题解决方案，同时支持Ant Design组件库的主题适配

## 目录结构
```code
taiwindcss.config.js
theme文件夹
- theme-provider.tsx
- theme.css.ts
- type.ts
- adapter文件夹
   - antd-adapter.tsx
- hooks文件夹
   - index.ts
   - use-theme.ts
- tokens
   - base.ts
   - breakpoint.ts
   - color.ts
   - shadow.ts
   - typography.ts

```