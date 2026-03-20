# 苍芎外卖应用文档

## 项目概述
苍芎外卖是一个基于Vue.js开发的在线外卖订餐平台，用户可以通过该应用浏览餐厅菜单、下单、跟踪订单状态等。

## 主要功能
- **首页**：展示推荐餐厅和热门菜品
- **餐厅列表**：浏览所有合作餐厅
- **菜单详情**：查看餐厅菜单、菜品详情和价格
- **购物车**：添加菜品、管理订单
- **订单管理**：查看订单历史、订单状态
- **用户中心**：个人信息、地址管理、收藏餐厅

## 技术栈
- 前端框架：Vue.js 3
- 路由：Vue Router
- 状态管理：Pinia
- UI组件库：Element Plus
- 构建工具：Vite
- 样式：CSS3 + Flexbox/Grid

## 页面结构
1. 首页 (/)
2. 餐厅列表 (/restaurants)
3. 餐厅详情 (/restaurant/:id)
4. 购物车 (/cart)
5. 订单列表 (/orders)
6. 用户中心 (/profile)

## 数据模型
- **餐厅 (Restaurant)**: id, name, image, rating, deliveryTime, minOrder
- **菜品 (Dish)**: id, name, price, image, description, category
- **订单 (Order)**: id, items, total, status, createdAt
- **用户 (User)**: id, name, phone, address

## API接口
- GET /api/restaurants - 获取餐厅列表
- GET /api/restaurants/:id - 获取餐厅详情
- POST /api/orders - 创建订单
- GET /api/orders - 获取用户订单

## 开发环境要求
- Node.js >= 16
- npm 或 yarn

## 部署
应用将部署到静态托管服务，如Vercel或Netlify。