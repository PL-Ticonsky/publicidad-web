# Propagplast · 产品目录与估价工具

[Español](README.md) · [English](README.en.md) · **简体中文**

使用 Next.js 和 TypeScript 构建的促销礼品目录。浏览钥匙扣款式，在支持定制的商品上预览标志，按数量计算估价，并通过 WhatsApp 发送需求。

## 使用流程

进入 `/catalogo` 浏览产品线与商品型号。选择支持的工艺和附加项，再输入数量。估价工具以哥伦比亚比索展示明细。需询价的型号会提示顾客联系顾问。WhatsApp 消息包含所选配置和可用的估价。

## 运行与验证

安装 Node.js 20 或更高版本及 npm。复制环境模板，然后将 `NEXT_PUBLIC_WHATSAPP_NUMBER` 设为含国家代码的业务号码，仅填写数字。

```sh
npm ci
cp .env.example .env.local
npm run dev
```

打开 [localhost:3000](http://localhost:3000/)。部署前运行检查和构建：

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

在托管环境中配置同一个公开环境变量。使用 `npm start` 在本地运行生产构建。

## 目录与定价模型

- `src/data/products.ts` 保存商品型号、数量、图片和价格阶梯。`src/data/product-lines.ts` 定义五条产品线，`src/data/techniques.ts` 与 `src/data/additionals.ts` 保存选项数据。
- `src/lib/quotation/` 验证选择、匹配价格阶梯并计算明细、增值税和估价总额。`src/lib/format.ts` 负责格式化哥伦比亚比索金额。
- `src/lib/whatsapp/` 规范化接收号码并生成咨询消息。完整的目录维护和部署清单见西班牙语 README。
