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

2. 创建 ESLint 配置文件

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

5. 更新 ESLint 配置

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

6. 创建 Prettier 配置文件

```
touch .prettierrc.json
```

7. 添加 Prettier 配置

```
{
  semi: false,                             // 不使用分号
  singleQuote: true,                       // 使用单引号
  trailingComma: 'all',                    // 在多行逗号分隔的语法结构中尽可能使用尾随逗号
  printWidth: 100,                         // 代码行的最大宽度
  tabWidth: 2,                             // 缩进使用 2 个空格
  useTabs: false,                          // 不使用 Tab 缩进
  bracketSpacing: true,                    // 在对象和数组字面量的大括号内打印空格
  arrowParens: 'always',                   // 箭头函数，只有一个参数的时候，也带上括号
}
```

8. 安装 TypeScript 相关依赖

```
npm install --save-dev @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

9. 更新 ESLint 配置

```
{
  "root": true,
  "env": {
    "browser": true,
    "node": true,
    "es6": true
  },
  "parser": "@typescript-eslint/parser",     // 使用 TypeScript ESLint 解析器
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended", // 推荐的 TypeScript 规则
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "plugin:jsx-a11y/recommended",
    "next/core-web-vitals",
    "prettier"
  ],
  "plugins": [
    "react",
    "react-hooks",
    "jsx-a11y",
    "@typescript-eslint",                    // 启用 TypeScript ESLint 插件
    "prettier"
  ],
  "rules": {
    "react/react-in-jsx-scope": "off",
    "prettier/prettier": "warn"
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  }
}
```

10. 在 package.json 中添加脚本

```
{
  "scripts": {
    "lint": "eslint . --ext .js,.jsx,.ts,.tsx",           // 检查所有 .js, .jsx, .ts, .tsx 文件
    "lint:fix": "eslint . --ext .js,.jsx,.ts,.tsx --fix", // 自动修复一些 ESLint 报告的问题
    "format": "prettier --write .",                       // 格式化所有文件
    "format:check": "prettier --check ."                  // 检查文件是否符合 Prettier 的格式
  }
}
```