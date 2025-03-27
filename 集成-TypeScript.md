### 在 Next.js 项目中，手动集成 TypeScript

1. 安装开发依赖

```
npm install --save-dev @types/node @types/react @types/react-dom typescript
```

2. 添加配置文件

```
touch tsconfig.json
```

3. 添加 TypeScript 编译器配置

```
{
  "compilerOptions": {
    "target": "ES2017",                                 // 指定编译后的 JavaScript 目标版本（例如 es5，es2016 等）
    "lib": ["dom", "dom.iterable", "esnext"],           // 指定项目中使用的 JavaScript 标准库（例如 dom，esnext 等）
    "allowJs": true,                                    // 允许在项目中同时存在 .js 和 .tsx 文件
    "skipLibCheck": true,                               // 跳过声明文件 (*.d.ts) 的类型检查
    "strict": true,                                     // 启用所有严格类型检查选项
    "forceConsistentCasingInFileNames": true,           // 禁止在同一文件系统中大小写不一致的文件引用
    "module": "esnext",                                 // 指定模块代码生成方式（例如 esnext，commonjs 等）
    "esModuleInterop": true,                            // 允许 CommonJS 模块通过 ES 模块语法导入
    "moduleResolution": "node",                         // 指定模块解析策略（通常为 node）
    "resolveJsonModule": true,                          // 允许导入 .json 文件作为模块
    "isolatedModules": true,                            // 要求每个文件都可以被独立地编译（与 Babel 集成时有用）
    "jsx": "preserve"                                   // 指定 JSX 语法的处理方式 (react-jsx 是 React 17+ 的推荐设置）
  },
  "include": ["**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules"]
}
```

4. 将项目中的 JavaScript 文件 (例如 .js, .jsx) 重命名为 TypeScript 文件 (.ts, .tsx)

### 在 Next.js 项目中，自动集成 TypeScript（Next.js 对 TypeScript 提供了内置支持）

1. 在项目中创建一个 .ts 或 .tsx 文件

```
touch app/page.tsx
```

2. Next.js 自动检测并配置 TypeScript 环境

```
npm run dev
```

当运行这条命令时，Next.js 会：

* 检测项目中的 TypeScript 文件。
* 使用 TypeScript 编译器 (tsc) 对 TypeScript 文件进行类型检查。
* 将 TypeScript 代码转译为 JavaScript 代码，供浏览器或 Node.js 运行。
* 启动开发服务器，并监听文件更改以进行快速热重载。


### 需要确认的其他场景

* 在现有 react 项目中，手动集成 TypeScript
* 在现有使用 Create React App (CRA) 创建的项目中，还没有 eject，手动集成 TypeScript
* 在现有使用 Create React App (CRA) 创建的项目中，已经 eject，手动集成 TypeScript