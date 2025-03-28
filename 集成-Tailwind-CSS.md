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
    --background: var(--color-stone-100);
    --border: var(--color-blue-500);
    --text: var(--color-stone-900);
  }
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: var(--color-stone-900);
    --border: var(--color-green-500);
    --text: var(--color-stone-50);
  }
}

@media (prefers-color-scheme: no-preference) {
  :root {
    --background: var(--color-stone-100);
    --border: var(--color-blue-500);
    --text: var(--color-stone-900);
  }
}
```

3. 在全局 CSS 文件中，定义 Theme variables

```
@theme inline {
  --color-background: var(--background);
  --color-border: var(--border);
  --color-text: var(--text);
}
```

4. 在组件 JSX 中使用

```
<div className="bg-background m-4 p-4 w-70 flex flex-row justify-between">
  <div className="border-border border-2 p-4">
    <div className="text-text">Content1</div>
  </div>
  <div className="border-blue-500 dark:border-green-500 border-2 p-4">
    <div className="text-stone-900 dark:text-stone-50">Content2</div>
  </div>
</div>
```

在页面上显示为：

<img width="253" alt="截屏2025-03-28 15 24 08" src="https://github.com/user-attachments/assets/22330770-65b3-4a99-89b8-bc6292225f39" />
<img width="254" alt="截屏2025-03-28 15 24 39" src="https://github.com/user-attachments/assets/829fb091-2687-469e-a569-5884a64d364e" />




