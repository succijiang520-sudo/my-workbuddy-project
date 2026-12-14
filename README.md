# Panli 集运 - WMS 工作台

一个电商集运 WMS 订单与运输渠道管理系统，支持世界订单分布查看与运输渠道配置。

## 项目简介

本项目是一个面向电商集运场景的 WMS（仓储管理系统）前端演示项目。使用 WorkBuddy 的 AI 辅助编程完成，我负责需求设计、页面功能梳理、测试验证与部署上线。

## 主要功能

- 订单与运单统计
- 集运订单管理
- 世界订单分布查看
- 运输渠道配置（配送名称、报关费、服务费等）
- 后台数据查询与重置

## 技术栈与实现方式

- 前端：HTML / CSS / JavaScript
- 地图数据：order-map/world.json
- 开发方式：WorkBuddy AI 辅助生成 + 人工测试调整
- 部署：GitHub Pages（免费永久托管）

## 如何查看

- 在线体验：https://succijiang520-sudo.github.io/my-workbuddy-project/
- 或者下载仓库代码，用浏览器直接打开 `index.html`

## 项目结构

- `index.html`：系统入口页面
- `order-map/`：世界订单地图相关文件
  - `OrderMap.vue`
  - `world.json`
  - `demo.html`
- `README.md`：项目说明文档

## 我的工作与收获

- 梳理 WMS 集运业务的需求和页面结构
- 使用 AI 辅助生成初版代码
- 测试各个功能模块并调整页面细节
- 将项目上传 GitHub 并部署为在线可访问页面

## 已知限制

- 本项目为前端演示项目，数据保存在本地，不包含真实后端数据库
