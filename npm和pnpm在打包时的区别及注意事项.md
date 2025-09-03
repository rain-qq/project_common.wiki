
1. 前端使用npm build和pnpm build打出来的包会有一定的差异，npm build打出来的包通常比pnpm build打出来的包大
2. 使用vite build.rollupOptions.out.manualChuncks进行分包时应该注意不要过度分包，需要结合rollup-plugin-visualizer来分析
> manualChuncks加入了react分包后，pnpm build pnpm preview会出现react未定义问题，npm build后不会出现
> **处理方式** manualChuncks不要加入react react-dom  可能因为循环依赖或其他一些问题导致包未正确导入