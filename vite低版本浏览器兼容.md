使用vitejs@plugin-legacy

1. 配置vite.config.js
```js
isProduction &&
   legacy({
   targets: ["defaults", "not IE 11"],
   modernPolyfills: true,
   additionalLegacyPolyfills: ["regenerator-runtime/runtime"],
}),
```
2. 删除build.target选项，因为legacy插件会做覆盖，不需要这个选项了

> ⚠ 7.0.0以上不支持node 18，需使用20.19+、22.12+ 
> 如果不升级node版本，需要使用6.1.1低版本

3. legacy更新日志
https://github.com/vitejs/vite/blob/create-vite@7.1.1/packages/create-vite/CHANGELOG.md

4. legacy引入后会增加生产环境的构建时间时正常现象，legacy在构建时还会生成两份产物
