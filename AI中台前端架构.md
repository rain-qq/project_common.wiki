
### 项目概述
VXAgent Platform 是一个基于 React 18 + TypeScript + Vite + Ant Design v5 的现代化企业级管理后台系统。
### 技术栈架构
核心技术栈
- 前端框架: React 18 + TypeScript
- 构建工具: Vite 6 (最新版本)
- UI 组件库: Ant Design v5
- 状态管理: Zustand + TanStack Query
- 路由管理: React Router v7
- 样式方案: Tailwind CSS + Vanilla Extract
- 代码规范: Biome (替代 ESLint)
- 包管理: pnpm
- 国际化: i18next + react-i18next
- 动画: Motion (Framer Motion)
- 图表: ApexCharts

### 开发工具链
- TypeScript: 严格模式，类型安全
- Vite: 快速构建和热更新
- Biome: 代码格式化和检查
- Lefthook: Git hooks 管理
- MSW: API 模拟服务

### 项目结构设计
src/
├── api/                    # API 层
│   ├── controllers/        # API 控制器
│   ├── services/          # 业务服务层
│   └── helpers/           # API 辅助函数
├── components/            # 可复用组件
│   ├── animate/          # 动画组件
│   ├── nav/              # 导航组件
│   └── ui/               # UI 基础组件
├── layouts/              # 布局组件
├── pages/                # 页面组件
├── routes/               # 路由配置
├── store/                # 状态管理
├── theme/                # 主题系统
├── types/                # 类型定义
├── utils/                # 工具函数
└── locales/              # 国际化

### Markdown渲染器及富文本编辑器实现方案总结
1. 核心依赖库：
- 富文本编辑器: WangEditor 5.x (@wangeditor/editor-for-react)
- Markdown渲染: React Markdown (react-markdown) + Mermaid图表支持
- 格式转换: Marked (Markdown→HTML) + Turndown (HTML→Markdown)
- 样式处理: Tailwind CSS + 自定义CSS样式注入
2. 富文本编辑器实现亮点
2.1 智能格式检测与转换
2.2 深度样式定制
Ant Design样式覆盖: 解决富文本编辑器与Ant Design主题冲突
响应式设计: 支持不同屏幕尺寸的编辑器布局
自定义工具栏: 精确控制可用的编辑功能
图片上传集成: 支持自定义上传和统一上传服务
3. Markdown渲染器实现亮点
3.1 多格式支持
GitHub Flavored Markdown (GFM): 支持表格、任务列表等扩展语法
Mermaid图表: 集成流程图、时序图等专业图表渲染
代码高亮: 支持多种编程语言的语法高亮
4. 双向转换机制
4.1 HTML ↔ Markdown 转换
4.2 智能内容处理
格式自动识别: 根据内容特征自动判断是否为Markdown格式
错误容错: 转换失败时优雅降级，保持原始内容
实时同步: 编辑器内容变化时自动触发转换



## 根目录配置文件梳理

### .cursorrules文件
> 配置cursor的代码生成规则

### .env.xxx
> 配置环境变量

### .gitignore
> git 忽略文件列表

### .npmrc
> 项目级别的npm安装配置

### biome.json
#### 常规配置
```bash
{
  "$schema": "https://biomejs.dev/schemas/1.9.3/schema.json",
  "organizeImports": {
    "enabled": true
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "style": {
        "noUnusedVariables": "error",
        "useConst": "warn"
      }
    }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "files": {
    "ignore": ["dist/**", "node_modules/**"]
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "double",
      "trailingComma": "all",
      "semicolons": "always"
    }
  },
  "typescript": {
    "formatter": {
      "quoteStyle": "single"
    }
  }
}

```

### Dockerfile
```bash
FROM nginx:1.26.3 ## 指定镜像
COPY  ./dist /usr/share/nginx/html ## 将在宿主机中打包好的前端资源复制到容器
COPY ./nginx.conf /etc/nginx/nginx.conf ## 将nignx.conf文件复制到容器
EXPOSE 80 ## 声明对外暴露的端口
CMD ["nginx", "-g", "daemon off;"] ## 设置容器启动时运行的命令。nginx 启动参数 -g "daemon off;" 表示 以前台模式运行 Nginx，否则 Docker 容器会因为 Nginx 后台运行而直接退出。
```

### index.html
> 前端入口文件

### lefthook.yml
```bash
# lefthook.yml
# 前端项目通用 Git 钩子配置（格式化、Lint、类型检查、提交信息校验）

# 全局日志输出控制
skip_output:    
  - meta
  - success
  - summary

# 提交前钩子
pre-commit:
  parallel: true  # 并行执行，加快速度
  commands:
    # 1. 自动格式化
    format:
      glob: "*.{js,jsx,ts,tsx,json,md}"
      run: npx @biomejs/biome format --write --no-errors-on-unmatched {staged_files}
      stage_fixed: true

    # 2. Lint 检查
    lint:
      glob: "*.{js,jsx,ts,tsx}"
      run: npx @biomejs/biome lint --no-errors-on-unmatched {staged_files}

    # 3. TypeScript 类型检查
    check-types:
      glob: "*.{ts,tsx}"
      run: npx tsc --noEmit

# 提交信息校验
commit-msg:
  commands:
    commitlint:
      run: npx commitlint --edit {1}
      # 跳过 merge 或 rebase 的提交
      skip: [merge, rebase]
```

### nginx.conf
> 前端资源代理配置

### package.json
> 包管理及运行脚本

### pnpm-lock.yaml
> pnpm安装包的版本锁定，加速安装，非特殊情况建议保留

### postcss.config.js
> 对css进行增强，优化，压缩，兼容
```bash
export default {
	plugins: {
		tailwindcss: {},
		autoprefixer: {},
	},
};
```

### taiwind.config.ts
```bash
import type { Config } from 'tailwindcss'

const config: Config = {
  content: [
    './index.html',
    './src/**/*.{vue,ts,tsx,js,jsx}', // 扫描这些文件里的 class
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          lighter: '#C8FAD6',
          light: '#54A485',
          DEFAULT: '#08979c',
          dark: '#11544B',
          darker: '#004B50',
        },
        secondary: '#FFD700',
      },
      spacing: {
        128: '32rem', // 自定义间距
      },
      borderRadius: {
        '4xl': '2rem', // 自定义圆角
      },
      fontFamily: {
        sans: ['Inter', 'Helvetica', 'Arial', 'sans-serif'],
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),   // 表单样式插件
    require('@tailwindcss/typography'), // 富文本插件
  ],
}

export default config
```

### tsconfig.json
```bash
{
  "compilerOptions": {
    "target": "ES2020",               // 编译后的 JS 版本，可选 ES5/ES6/ES2017/ES2020/ESNext
    "module": "ESNext",               // 模块系统，可选 ESNext, CommonJS, AMD, UMD
    "lib": ["DOM", "ES2020"],         // 需要引入的库，比如 DOM API、ES6/ES2020 特性
    "allowJs": true,                  // 允许编译 JS 文件
    "checkJs": false,                 // 是否检查 JS 文件类型
    "jsx": "preserve",                // JSX 处理方式，可选 preserve, react, react-jsx
    "strict": true,                   // 开启严格模式，包括 strictNullChecks、noImplicitAny 等
    "noImplicitAny": true,            // 不允许隐式 any
    "strictNullChecks": true,         // 严格的 null 检查
    "moduleResolution": "node",       // 模块解析策略
    "esModuleInterop": true,          // 支持 import xx from 'xxx' 语法
    "forceConsistentCasingInFileNames": true, // 文件名大小写检查
    "allowSyntheticDefaultImports": true,     // 允许从没有 default export 的模块默认导入
    "resolveJsonModule": true,        // 可以导入 JSON 文件
    "isolatedModules": true,          // 每个文件都是独立模块（配合 Babel 或 Vite）
    "noEmit": true,                   // 不生成输出文件，一般用于纯检查类型
    "skipLibCheck": true,             // 跳过声明文件类型检查，加快编译
    "outDir": "./dist",               // 输出目录
    "rootDir": "./src",               // 项目源代码根目录
    "baseUrl": ".",                   // 基础路径
    "paths": {                        // 路径别名
      "@/*": ["src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.tsx"], // 包含文件
  "exclude": ["node_modules", "dist"]        // 排除文件
}

```

### vite.config.ts
```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tsconfigPaths from 'vite-tsconfig-paths';
import legacy from '@vitejs/plugin-legacy';
import { visualizer } from 'rollup-plugin-visualizer';
import { vanillaExtractPlugin } from '@vanilla-extract/vite-plugin';

const isProduction = process.env.NODE_ENV === 'production';

export default defineConfig({
  plugins: [
    react(),
    tsconfigPaths(),
    vanillaExtractPlugin(),
    legacy({
      targets: ['defaults', 'not IE 11'],
    }),
    visualizer({
      filename: './dist/stats.html',
      open: true,
      gzipSize: true,
      brotliSize: true,
    }),
  ],
  build: {
    minify: 'esbuild',
    sourcemap: !isProduction,
    cssCodeSplit: true,
    chunkSizeWarningLimit: 1500,
    rollupOptions: {
      output: {
        manualChunks(id) {
          // 多子应用 / 微前端优化拆分示例
          if (id.includes('node_modules')) {
            if (id.includes('react')) return 'vendor-react';
            if (id.includes('lodash')) return 'vendor-lodash';
            return 'vendor';
          }
        },
      },
    },
    esbuild: {
      drop: isProduction ? ['console', 'debugger'] : [],
      legalComments: 'none',
      target: 'esnext',
    },
  },
  optimizeDeps: {
    include: ['react', 'react-dom', 'lodash'],
    exclude: ['some-big-lib'],
  },
  server: {
    port: 3000,
    open: true,
  },
  resolve: {
    alias: {
      '@': '/src',
    },
  },
});

```