### 在 Next.js 项目中，手动集成 ESLint 和 Prettier

1. 安装 ESLint 及其相关插件

```
npm install --save-dev eslint eslint-config-next eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y
```

* eslint: ESLint 的核心库。
* eslint-config-next: Next.js 官方推荐的 ESLint 配置，包含了对 Next.js 特定规则的支持。
* eslint-plugin-react: 包含 React 相关的 ESLint 规则。
* eslint-plugin-react-hooks: 包含检查 React Hooks 使用规则的 ESLint 规则。
* eslint-plugin-jsx-a11y: 包含 JSX 可访问性相关的 ESLint 规则。

2. 添加 ESLint 配置文件

```
touch .eslintrc.json
```

3. 添加 ESLint 配置

```
{
  "root": true,                            // root: 指示这是 ESLint 配置文件的根目录，停止向上级目录查找配置
  "env": {
    "browser": true,                       // 指定代码运行的环境为浏览器环境，启用该环境的预定义全局变量
    "node": true,                          // 指定代码运行的环境为 Node.js 环境，启用该环境的预定义全局变量
    "es6": true                            // 启用 ES6+ 语法支持
  },
  "extends": [
    "eslint:recommended",                  // ESLint 官方推荐的基本规则
    "plugin:react/recommended",            // eslint-plugin-react 插件推荐的规则
    "plugin:react-hooks/recommended",      // eslint-plugin-react-hooks 插件推荐的规则
    "plugin:jsx-a11y/recommended",         // eslint-plugin-jsx-a11y 插件推荐的规则
    "next/core-web-vitals"                 // Next.js 提供的包含核心 Web Vitals 相关的优化建议的配置
  ],
  "plugins": [
    "react",
    "react-hooks",
    "jsx-a11y"
  ],
  "rules": {                               // 在这里添加或覆盖特定的 ESLint 规则
    "react/react-in-jsx-scope": "off"      // Next.js 17+ 不需要显式导入 React
  },
  "settings": {
    "react": {
      "version": "detect"                  // 自动检测 React 版本
    }
  }
}
```

4. 安装 Prettier 及其相关依赖

```
npm install --save-dev prettier eslint-config-prettier eslint-plugin-prettier
```

* prettier: Prettier 的核心库，用于代码格式化。
* eslint-config-prettier: 禁用所有可能与 Prettier 冲突的 ESLint 规则，确保 Prettier 的格式化效果。
* eslint-plugin-prettier: 将 Prettier 集成到 ESLint 中，使得 ESLint 可以报告 Prettier 格式化问题。

5. 添加 ESLint 配置

```
{
  "root": true,
  "env": {
    "browser": true,
    "node": true,
    "es6": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "plugin:jsx-a11y/recommended",
    "next/core-web-vitals",
    "prettier"                             // 确保 'prettier' 是最后一个，以覆盖其他配置中可能与 Prettier 冲突的格式化规则
  ],
  "plugins": [
    "react",
    "react-hooks",
    "jsx-a11y",
    "prettier"                             // 在 rules 中使用 prettier/prettier 规则
  ],
  "rules": {
    "react/react-in-jsx-scope": "off",
    "prettier/prettier": "warn"            // 将 Prettier 的格式化问题作为 ESLint 的警告显示
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  }
}
```