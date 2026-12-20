# Vibe Wallet

轻量级、零依赖的纯前端个人记账与财务看板应用（基于原生 HTML / CSS / JavaScript）。

## 功能特性

- **财务看板与双折线图**：直观展示收支趋势与统计数据
- **CSV 数据导出**：支持将账单与记录导出为 CSV 文件
- **昼夜模式切换**：支持深色/浅色主题切换并持久化保存偏好
- **零构建运行**：纯静态文件实现，无需后端或打包工具

## 快速开始

1. 克隆仓库到本地：
   ```bash
   git clone https://github.com/zyk200536-eng/vibe-wallet.git
   ```
2. 直接在浏览器中打开 `index.html`，或通过 GitHub Pages 访问在线页面。

## 目录结构

```text
vibe-wallet/
├── index.html   # 页面结构
├── style.css    # 样式与昼夜主题
└── app.js       # 交互逻辑、图表绘制与 CSV 导出
```

## License

[MIT](./LICENSE)
