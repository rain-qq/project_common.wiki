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
