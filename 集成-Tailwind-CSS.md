### 在 next.js 项目中集成 Tailwind CSS

1. 安装 Tailwind CSS 及其依赖

```
npm install -D tailwindcss @tailwindcss/postcss postcss
```

* tailwindcss: Tailwind CSS 框架本身。
* postcss: 一个用于转换 CSS 的工具。Tailwind CSS 本身就是一个 PostCSS 插件。

2. 初始化配置文件

```
touch postcss.config.mjs
```

3. 添加配置

```
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  }
}
```

4. 创建全局 CSS 文件

```
touch styles/globals.css
```

5. 导入 Tailwind

```
@import "tailwindcss";
```

### 根据用户操作系统或者浏览器的设置，来配置项目中的主题（light / dark）

1. 参考 Tailwind CSS 定义好的[默认主题参数](https://tailwindcss.com/docs/theme#default-theme-variable-reference)

2. 在全局 CSS 文件中，使用 @media 查询来添加样式规则

```
@media (prefers-color-scheme: light) {
  :root {
    --background: var(--color-white);
    --border: var(--color-stone-500);
    --foreground: var(--color-stone-950);
  }
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: var(--color-stone-500);
    --border: var(--color-stone-950);
    --foreground: var(--color-white);
  }
}

@media (prefers-color-scheme: no-preference) {
  :root {
    --background: var(--color-white);
    --border: var(--color-stone-500);
    --foreground: var(--color-stone-950);
  }
}
```

3. 在全局 CSS 文件中，定义 Theme variables

```
@theme inline {    
  --color-background: var(--background);
  --color-border: var(--border);
  --color-foreground: var(--foreground);
}
```

4. 在组件 JSX 中使用

```
<div className="bg-background border-border border-2 m-4 p-4">
  <div className="text-foreground">Content</div>
</div>
```