# Awesome Cursor Rules 中文版

[Awesome Cursor Rules](https://github.com/PatrickJS/awesome-cursorrules) 的中文本地化版本，收集了 132 套 Cursor 规则，覆盖前端、后端、移动端、AI、DevOps 等 32 个方向。

在线文档：<https://awesome-cursorrules-zh.js.org/>

English version: [README.en.md](./README.en.md)

## 这是什么

Cursor 可以读取项目里的规则文件，让 AI 按项目约定写代码。这个仓库把社区整理好的规则翻成中文，并按技术领域分类，方便直接复制到自己的项目里使用。

每个规则目录通常包含：

- `.cursorrules`：旧版单文件规则
- `*.mdc`：新版 Cursor 规则格式
- `README.md`：该规则的说明

## 快速使用

```bash
git clone https://github.com/holtwood/awesome-cursorrules-zh.git
cd awesome-cursorrules-zh

# 规则都在 docs/rules/ 下，例如：
ls docs/rules/frontend/react/nextjs-typescript
```

把需要的规则复制到你的项目：

```bash
# 旧版 .cursorrules 用法
cp docs/rules/frontend/react/nextjs-typescript/.cursorrules /path/to/project/

# 新版 .cursor/rules 用法
mkdir -p /path/to/project/.cursor/rules
cp docs/rules/frontend/react/nextjs-typescript/*.mdc /path/to/project/.cursor/rules/
```

然后在 Cursor 里打开项目即可。规则只是起始模板，最好按自己的项目删减。

## 规则分类

| 类别 | 位置 | 例子 |
| --- | --- | --- |
| 前端 | [`docs/rules/frontend/`](./docs/rules/frontend/) | React、Vue、Angular、Svelte、TypeScript |
| 后端 | [`docs/rules/backend/`](./docs/rules/backend/) | Node.js、Python、Go、Java、PHP、.NET |
| 移动端 | [`docs/rules/mobile/`](./docs/rules/mobile/) | Flutter、React Native、SwiftUI、Compose |
| AI 与数据 | [`docs/rules/ai/`](./docs/rules/ai/)、[`docs/rules/data-science/`](./docs/rules/data-science/)、[`docs/rules/data/`](./docs/rules/data/) | MLOps、边缘 AI、Pandas、Spark、Kafka |
| DevOps 与云 | [`docs/rules/devops/`](./docs/rules/devops/)、[`docs/rules/cloud/`](./docs/rules/cloud/) | Docker、Kubernetes、Terraform、CI/CD |
| 数据库与系统 | [`docs/rules/database/`](./docs/rules/database/)、[`docs/rules/systems/`](./docs/rules/systems/) | 云原生数据库、C++、Rust |
| 专业方向 | [`docs/rules/blockchain/`](./docs/rules/blockchain/)、[`docs/rules/iot/`](./docs/rules/iot/)、[`docs/rules/quantum/`](./docs/rules/quantum/) 等 | Web3、嵌入式、量子计算、生物科技 |
| 通用规范 | [`docs/rules/general/`](./docs/rules/general/) | 代码风格、测试、协作习惯 |

完整目录见 [`docs/rules/`](./docs/rules/)。

## 多技术栈项目

可以只复制一份规则，也可以按目录拆分：

```text
project/
├── .cursorrules          # 通用规则
├── frontend/.cursorrules # 前端规则
└── backend/.cursorrules  # 后端规则
```

使用新版规则时，也可以把不同来源的 `.mdc` 文件一起放进 `.cursor/rules/`。不要为了“全”而堆规则；规则越多，冲突和噪音也越多。

## 文档

- [快速开始](https://awesome-cursorrules-zh.js.org/zh/getting-started.html)
- [安装指南](https://awesome-cursorrules-zh.js.org/zh/installation-guide.html)
- [最佳实践](https://awesome-cursorrules-zh.js.org/zh/best-practices.html)
- [故障排除](https://awesome-cursorrules-zh.js.org/zh/troubleshooting.html)

## 本地维护

```bash
npm ci
npm --prefix docs ci

npm run lint        # Markdown 检查
npm test            # 站点结构测试
npm run check       # lint + test + 文档站构建
```

文档改动需要同时维护 `docs/zh/` 和 `docs/en/`。

## 贡献与许可

欢迎通过 [Issue](https://github.com/holtwood/awesome-cursorrules-zh/issues) 或 [Pull Request](https://github.com/holtwood/awesome-cursorrules-zh/pulls) 修正翻译、补充规则或同步上游。贡献前请读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

本项目基于 [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) 做中文本地化，许可证为 [MIT](./LICENSE)。
