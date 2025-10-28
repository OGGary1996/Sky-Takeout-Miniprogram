# Sky Takeout Mini Program / 苍穹外卖小程序

[English](#english) | [中文](#chinese)

---

<a name="english"></a>
## English

### 📖 Project Overview

Sky Takeout is a WeChat Mini Program designed for food delivery services. Built with uni-app framework, it provides a complete solution for users to browse dishes, manage shopping carts, place orders, and track order status. The application features a user-friendly interface and seamless integration with backend services.

### ✨ Key Features

#### 🍽️ Core Functionalities
- **User Authentication**: WeChat-based login system
- **Dish Browsing**: Browse dishes by categories with detailed information and images
- **Shopping Cart Management**: Add/remove dishes, modify quantities, and clear cart
- **Order Management**: Submit orders, view order history, and track order status
- **Address Management**: Add, edit, delete, and set default delivery addresses
- **Real-time Updates**: WebSocket integration for order status updates
- **User Profile**: View personal information and recent orders

#### 🎯 Order Status Flow
1. **Pending Payment** (待付款)
2. **Pending Acceptance** (待接单)
3. **Accepted** (已接单)
4. **In Delivery** (派送中)
5. **Completed** (已完成)
6. **Cancelled** (已取消)
7. **Refunded** (退款)

### 🏗️ Technical Architecture

#### Technology Stack
- **Framework**: uni-app (supports cross-platform deployment)
- **Language**: JavaScript (ES6+)
- **State Management**: Vuex
- **UI Components**: uni-ui component library
- **Network Requests**: Promise-based HTTP client
- **Real-time Communication**: WebSocket

#### Project Structure
```
sky-takeout-miniprogram/
├── pages/                      # Application pages
│   ├── index/                  # Home page (dish list)
│   ├── order/                  # Order confirmation page
│   ├── details/                # Order details page
│   ├── pay/                    # Payment page
│   ├── success/                # Success page
│   ├── address/                # Address list page
│   ├── addOrEditAddress/       # Add/Edit address page
│   ├── my/                     # Personal center
│   ├── historyOrder/           # Order history
│   ├── remark/                 # Order remarks
│   └── nonet/                  # Network error page
├── components/                 # Reusable components
│   ├── empty/                  # Empty state component
│   ├── reach-bottom/           # Infinite scroll component
│   ├── uni-nav-bar/            # Navigation bar
│   ├── uni-popup/              # Popup component
│   └── ...                     # Other UI components
├── static/                     # Static resources (images, icons)
├── common/                     # Compiled common files
├── uni_modules/                # uni-app modules
├── app.js                      # Application entry
├── app.json                    # Application configuration
├── app.wxss                    # Global styles
└── project.config.json         # WeChat Mini Program config
```

### 🔌 API Integration

#### Base Configuration
- **Base URL**: `http://localhost:8080`
- **API Prefix**: `/user`
- **Authentication**: Token-based (stored in Vuex state)

#### Main API Endpoints

**User Module**
- `POST /user/user/login` - User login

**Dish Module**
- `GET /user/category/list` - Get dish categories
- `GET /user/dish/list` - Get dish list by category
- `GET /user/dish/flavor/:dishId` - Get dish flavors/specifications
- `GET /user/setmeal/list` - Get combo meal list

**Shopping Cart Module**
- `GET /user/shoppingCart/list` - Get shopping cart items
- `POST /user/shoppingCart/add` - Add item to cart
- `POST /user/shoppingCart/sub` - Remove item from cart
- `DELETE /user/shoppingCart/clean` - Clear shopping cart

**Order Module**
- `POST /user/order/submit` - Submit order
- `GET /user/order/userPage` - Get order list with pagination
- `GET /user/order/:orderId` - Get order details
- `POST /user/order/repetition/:orderId` - Reorder

**Address Module**
- `GET /user/addressBook/list` - Get address list
- `POST /user/addressBook` - Add new address
- `PUT /user/addressBook` - Update address
- `DELETE /user/addressBook` - Delete address
- `PUT /user/addressBook/default` - Set default address
- `GET /user/addressBook/:id` - Get address by ID

### 📱 Page Details

#### 1. Home Page (`pages/index`)
- Display dish categories and list
- Support category filtering
- Add/remove dishes to shopping cart
- View shopping cart and total amount
- Support dish specifications selection

#### 2. Order Page (`pages/order`)
- Review selected dishes
- Select/add delivery address
- Add order remarks
- Choose payment method
- Submit order

#### 3. Address Management (`pages/address`)
- Display all saved addresses
- Set default address
- Edit/delete addresses
- Add new address with validation

#### 4. My Page (`pages/my`)
- Display user information
- Show recent orders
- Quick access to order history
- Address management entry
- Support "Reorder" functionality

#### 5. Order History (`pages/historyOrder`)
- Display all historical orders
- Filter by order status
- View order details
- Support pagination (10 items per page)

### 🔄 State Management (Vuex)

The application uses Vuex for centralized state management:

```javascript
state: {
  storeInfo: {},          // Store information
  shopInfo: '',           // Shop details
  orderListData: [],      // Shopping cart items
  baseUserInfo: '',       // User information
  token: '',              // Authentication token
  addressBackUrl: '',     // Return URL for address page
  dishTypeIndex: 0,       // Current dish category index
  shopPhone: '',          // Shop phone number
  shopStatus: {},         // Shop status
  orderData: {},          // Order data
  remarkData: '',         // Order remarks
  addressData: {}         // Selected address
}
```

### 🚀 Getting Started

#### Prerequisites
- WeChat Developer Tools
- Node.js (for development dependencies)
- Backend API service running on `http://localhost:8080`

#### Installation & Running

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd sky-takeout-miniprogram
   ```

2. **Configure API endpoint**
   - Update the `baseUrl` in `common/vendor.js` (line 20509):
   ```javascript
   var baseUrl = 'http://your-api-server:port';
   ```

3. **Open in WeChat Developer Tools**
   - Launch WeChat Developer Tools
   - Import the project directory
   - Configure AppID in `project.config.json`

4. **Build and Run**
   - Click "Compile" in WeChat Developer Tools
   - Test in the simulator or on a real device

### 🎨 UI Components

The project uses several custom and uni-ui components:

- **uni-nav-bar**: Custom navigation bar
- **uni-list / uni-list-item**: List components
- **uni-popup**: Modal popup dialogs
- **uni-icons**: Icon components
- **empty**: Empty state display
- **reach-bottom**: Infinite scroll loading indicator

### 📝 Notes

1. **Network Configuration**: Ensure the backend API server is accessible
2. **WeChat Login**: Requires valid WeChat Mini Program credentials
3. **Image Resources**: All images are stored in the `static/` directory
4. **Development Mode**: URL check is disabled for local development
5. **Compilation**: The project is compiled to WeChat Mini Program format

### 🔧 Configuration Files

- `app.json`: Mini Program configuration (pages, window, navigation)
- `project.config.json`: WeChat Developer Tools configuration
- `project.private.config.json`: Private project settings
- `sitemap.json`: SEO configuration for WeChat search

### 📊 Request Flow

```
User Action → Component → Vuex Action (optional) → API Request → 
Backend Processing → Response → Update State → UI Update
```

### 🛡️ Error Handling

The application includes comprehensive error handling:
- Network error detection and user-friendly messages
- Automatic retry mechanisms
- Graceful degradation when services are unavailable
- Empty state displays for no data scenarios

### 🔐 Authentication

- Uses WeChat Mini Program login system
- Token stored in Vuex state
- Token included in all API requests via `authentication` header
- Automatic token refresh on expiration

---

<a name="chinese"></a>
## 中文

### 📖 项目概述

苍穹外卖是一款基于微信小程序的外卖服务应用。采用 uni-app 框架构建，为用户提供了浏览菜品、管理购物车、下单以及追踪订单状态的完整解决方案。应用具有友好的用户界面和与后端服务的无缝集成。

### ✨ 核心功能

#### 🍽️ 主要功能模块
- **用户认证**：基于微信的登录系统
- **菜品浏览**：按分类浏览菜品，包含详细信息和图片
- **购物车管理**：添加/删除菜品、修改数量、清空购物车
- **订单管理**：提交订单、查看历史订单、追踪订单状态
- **地址管理**：添加、编辑、删除和设置默认收货地址
- **实时更新**：通过 WebSocket 实现订单状态实时更新
- **个人中心**：查看个人信息和最近订单

#### 🎯 订单状态流程
1. **待付款**
2. **待接单**
3. **已接单**
4. **派送中**
5. **已完成**
6. **已取消**
7. **退款**

### 🏗️ 技术架构

#### 技术栈
- **框架**：uni-app（支持跨平台部署）
- **语言**：JavaScript (ES6+)
- **状态管理**：Vuex
- **UI组件**：uni-ui 组件库
- **网络请求**：基于 Promise 的 HTTP 客户端
- **实时通信**：WebSocket

#### 项目结构
```
sky-takeout-miniprogram/
├── pages/                      # 应用页面
│   ├── index/                  # 首页（菜品列表）
│   ├── order/                  # 订单确认页
│   ├── details/                # 订单详情页
│   ├── pay/                    # 支付页面
│   ├── success/                # 成功页面
│   ├── address/                # 地址列表页
│   ├── addOrEditAddress/       # 添加/编辑地址页
│   ├── my/                     # 个人中心
│   ├── historyOrder/           # 历史订单
│   ├── remark/                 # 订单备注
│   └── nonet/                  # 网络错误页
├── components/                 # 可复用组件
│   ├── empty/                  # 空状态组件
│   ├── reach-bottom/           # 无限滚动组件
│   ├── uni-nav-bar/            # 导航栏
│   ├── uni-popup/              # 弹窗组件
│   └── ...                     # 其他UI组件
├── static/                     # 静态资源（图片、图标）
├── common/                     # 编译后的公共文件
├── uni_modules/                # uni-app 模块
├── app.js                      # 应用入口
├── app.json                    # 应用配置
├── app.wxss                    # 全局样式
└── project.config.json         # 微信小程序配置
```

### 🔌 API 接口集成

#### 基础配置
- **基础URL**：`http://localhost:8080`
- **API前缀**：`/user`
- **认证方式**：基于 Token（存储在 Vuex state 中）

#### 主要API接口

**用户模块**
- `POST /user/user/login` - 用户登录

**菜品模块**
- `GET /user/category/list` - 获取菜品分类
- `GET /user/dish/list` - 按分类获取菜品列表
- `GET /user/dish/flavor/:dishId` - 获取菜品规格
- `GET /user/setmeal/list` - 获取套餐列表

**购物车模块**
- `GET /user/shoppingCart/list` - 获取购物车项目
- `POST /user/shoppingCart/add` - 添加商品到购物车
- `POST /user/shoppingCart/sub` - 从购物车移除商品
- `DELETE /user/shoppingCart/clean` - 清空购物车

**订单模块**
- `POST /user/order/submit` - 提交订单
- `GET /user/order/userPage` - 分页获取订单列表
- `GET /user/order/:orderId` - 获取订单详情
- `POST /user/order/repetition/:orderId` - 再来一单

**地址模块**
- `GET /user/addressBook/list` - 获取地址列表
- `POST /user/addressBook` - 添加新地址
- `PUT /user/addressBook` - 更新地址
- `DELETE /user/addressBook` - 删除地址
- `PUT /user/addressBook/default` - 设置默认地址
- `GET /user/addressBook/:id` - 根据ID获取地址

### 📱 页面详情

#### 1. 首页 (`pages/index`)
- 展示菜品分类和列表
- 支持分类筛选
- 添加/移除购物车中的菜品
- 查看购物车和总金额
- 支持菜品规格选择

#### 2. 订单页 (`pages/order`)
- 查看已选菜品
- 选择/添加配送地址
- 添加订单备注
- 选择支付方式
- 提交订单

#### 3. 地址管理 (`pages/address`)
- 显示所有保存的地址
- 设置默认地址
- 编辑/删除地址
- 添加新地址并验证

#### 4. 我的页面 (`pages/my`)
- 显示用户信息
- 展示最近订单
- 快速访问历史订单
- 地址管理入口
- 支持"再来一单"功能

#### 5. 历史订单 (`pages/historyOrder`)
- 显示所有历史订单
- 按订单状态筛选
- 查看订单详情
- 支持分页（每页10条）

### 🔄 状态管理 (Vuex)

应用使用 Vuex 进行集中式状态管理：

```javascript
state: {
  storeInfo: {},          // 店铺信息
  shopInfo: '',           // 店铺详情
  orderListData: [],      // 购物车商品列表
  baseUserInfo: '',       // 用户信息
  token: '',              // 认证令牌
  addressBackUrl: '',     // 地址页返回URL
  dishTypeIndex: 0,       // 当前菜品分类索引
  shopPhone: '',          // 店铺电话
  shopStatus: {},         // 店铺状态
  orderData: {},          // 订单数据
  remarkData: '',         // 订单备注
  addressData: {}         // 已选地址
}
```

### 🚀 快速开始

#### 环境要求
- 微信开发者工具
- Node.js（用于开发依赖）
- 后端API服务运行在 `http://localhost:8080`

#### 安装与运行

1. **克隆仓库**
   ```bash
   git clone [repository-url]
   cd sky-takeout-miniprogram
   ```

2. **配置API端点**
   - 更新 `common/vendor.js` 中的 `baseUrl`（第20509行）：
   ```javascript
   var baseUrl = 'http://your-api-server:port';
   ```

3. **在微信开发者工具中打开**
   - 启动微信开发者工具
   - 导入项目目录
   - 在 `project.config.json` 中配置 AppID

4. **构建和运行**
   - 在微信开发者工具中点击"编译"
   - 在模拟器或真机上测试

### 🎨 UI组件

项目使用了多个自定义和 uni-ui 组件：

- **uni-nav-bar**：自定义导航栏
- **uni-list / uni-list-item**：列表组件
- **uni-popup**：模态弹窗
- **uni-icons**：图标组件
- **empty**：空状态展示
- **reach-bottom**：无限滚动加载指示器

### 📝 注意事项

1. **网络配置**：确保后端API服务器可访问
2. **微信登录**：需要有效的微信小程序凭证
3. **图片资源**：所有图片存储在 `static/` 目录中
4. **开发模式**：URL检查已禁用以便本地开发
5. **编译**：项目编译为微信小程序格式

### 🔧 配置文件

- `app.json`：小程序配置（页面、窗口、导航）
- `project.config.json`：微信开发者工具配置
- `project.private.config.json`：私有项目设置
- `sitemap.json`：微信搜索SEO配置

### 📊 请求流程

```
用户操作 → 组件 → Vuex Action (可选) → API 请求 → 
后端处理 → 响应 → 更新状态 → UI 更新
```

### 🛡️ 错误处理

应用包含全面的错误处理机制：
- 网络错误检测和用户友好的提示信息
- 自动重试机制
- 服务不可用时的优雅降级
- 无数据场景的空状态展示

### 🔐 身份认证

- 使用微信小程序登录系统
- Token 存储在 Vuex state 中
- 通过 `authentication` 请求头在所有API请求中包含 Token
- Token 过期时自动刷新

### 👥 适用场景

本项目适用于：
- 餐饮外卖服务
- 堂食点餐系统
- 校园食堂订餐
- 企业餐饮服务
- 其他类似的点餐配送场景


