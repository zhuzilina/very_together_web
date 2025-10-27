# 用户服务API完整使用说明

## 📋 基本信息

- **基础URL**: `http://localhost:8082`
- **API版本**: v1
- **认证方式**: Bearer Token (JWT)
- **数据格式**: JSON

## 🔐 认证流程

### 1. 用户注册
```http
POST /api/auth/register
```

**请求体**:
```json
{
  "username": "string",     // 用户名 (必填, 2-50字符)
  "email": "string",        // 邮箱 (可选, 格式验证)
  "password": "string",     // 密码 (必填, 6-100字符)
  "fullName": "string"      // 全名 (必填, 2-100字符)
}
```

**成功响应** (201):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "admin",
    "email": "admin@example.com",
    "fullName": "超级管理员",
    "role": "USER"
  }
}
```

**错误响应** (400):
```json
{
  "error": "Username already exists"
}
```

### 2. 用户登录
```http
POST /api/auth/login
```

**请求体**:
```json
{
  "username": "string",     // 用户名
  "password": "string"      // 密码
}
```

**成功响应** (200):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "admin",
    "email": "admin@example.com",
    "fullName": "超级管理员",
    "role": "SUPER_ADMIN"
  }
}
```

**错误响应** (400):
```json
{
  "error": "用户名或密码错误"
}
```

## 👥 用户管理API

### 1. 获取所有用户
```http
GET /api/users
```

**权限**: 仅超级管理员

**请求头**:
```
Authorization: Bearer <token>
```

**成功响应** (200):
```json
[
  {
    "id": 1,
    "username": "admin",
    "email": "admin@example.com",
    "fullName": "超级管理员",
    "role": "SUPER_ADMIN",
    "isActive": true,
    "createdAt": "2025-09-26T10:04:13.626596",
    "updatedAt": "2025-09-26T10:04:13.626596"
  },
  {
    "id": 2,
    "username": "user1",
    "email": "user1@example.com",
    "fullName": "普通用户1",
    "role": "USER",
    "isActive": true,
    "createdAt": "2025-09-26T10:05:00.123456",
    "updatedAt": "2025-09-26T10:05:00.123456"
  }
]
```

**错误响应** (403):
```json
{
  "error": "只有超级管理员可以查看所有用户"
}
```

### 2. 获取用户详情
```http
GET /api/users/{id}
```

**权限**: 用户本人或超级管理员

**请求头**:
```
Authorization: Bearer <token>
```

**路径参数**:
- `id`: 用户ID (数字)

**成功响应** (200):
```json
{
  "id": 1,
  "username": "admin",
  "email": "admin@example.com",
  "fullName": "超级管理员",
  "role": "SUPER_ADMIN",
  "isActive": true,
  "createdAt": "2025-09-26T10:04:13.626596",
  "updatedAt": "2025-09-26T10:04:13.626596"
}
```

**错误响应** (403):
```json
{
  "error": "只能查看自己的信息"
}
```

### 3. 创建用户
```http
POST /api/users
```

**权限**: 仅超级管理员

**请求头**:
```
Authorization: Bearer <token>
Content-Type: application/json
```

**请求体**:
```json
{
  "username": "string",        // 用户名 (必填)
  "email": "string",           // 邮箱 (可选)
  "password": "string",        // 密码 (必填)
  "fullName": "string",        // 全名 (必填)
  "role": "USER"               // 角色 (可选: SUPER_ADMIN, TRANSACTION_ADMIN, USER)
}
```

**成功响应** (201):
```json
{
  "id": 3,
  "username": "newuser",
  "email": "newuser@example.com",
  "fullName": "新用户",
  "role": "USER",
  "isActive": true,
  "createdAt": "2025-09-26T10:06:00.789012",
  "updatedAt": "2025-09-26T10:06:00.789012"
}
```

**错误响应** (403):
```json
{
  "error": "只有超级管理员可以创建用户"
}
```

### 4. 更新用户
```http
PUT /api/users/{id}
```

**权限**: 用户本人或超级管理员

**请求头**:
```
Authorization: Bearer <token>
Content-Type: application/json
```

**路径参数**:
- `id`: 用户ID (数字)

**请求体**:
```json
{
  "username": "string",        // 用户名 (必填)
  "email": "string",           // 邮箱 (可选)
  "password": "string",        // 密码 (可选, 不修改则不提供)
  "fullName": "string",        // 全名 (必填)
  "role": "USER"               // 角色 (仅超级管理员可修改)
}
```

**成功响应** (200):
```json
{
  "id": 1,
  "username": "admin",
  "email": "admin@example.com",
  "fullName": "超级管理员",
  "role": "SUPER_ADMIN",
  "isActive": true,
  "createdAt": "2025-09-26T10:04:13.626596",
  "updatedAt": "2025-09-26T10:07:00.345678"
}
```

**错误响应** (403):
```json
{
  "error": "只能更新自己的信息"
}
```

### 5. 删除用户
```http
DELETE /api/users/{id}
```

**权限**: 仅超级管理员

**请求头**:
```
Authorization: Bearer <token>
```

**路径参数**:
- `id`: 用户ID (数字)

**成功响应** (204):
```
(空响应)
```

**错误响应** (403):
```json
{
  "error": "只有超级管理员可以删除用户"
}
```

### 6. 修改用户角色
```http
POST /api/users/{id}/role
```

**权限**: 仅超级管理员

**请求头**:
```
Authorization: Bearer <token>
Content-Type: application/json
```

**路径参数**:
- `id`: 用户ID (数字)

**请求体**:
```json
{
  "role": "SUPER_ADMIN"        // 新角色
}
```

**成功响应** (200):
```json
{
  "id": 2,
  "username": "user1",
  "email": "user1@example.com",
  "fullName": "普通用户1",
  "role": "TRANSACTION_ADMIN",
  "isActive": true,
  "createdAt": "2025-09-26T10:05:00.123456",
  "updatedAt": "2025-09-26T10:08:00.901234"
}
```

**错误响应** (403):
```json
{
  "error": "只有超级管理员可以修改用户角色"
}
```

## 🎭 用户角色权限

### 角色类型
1. **SUPER_ADMIN** (超级管理员)
   - 创建、查看、更新、删除所有用户
   - 修改用户角色
   - 查看所有用户列表

2. **TRANSACTION_ADMIN** (事务管理员)
   - 查看和更新自己的信息
   - 事务相关权限（待扩展）

3. **USER** (普通用户)
   - 查看和更新自己的信息
   - 基本用户功能

## 📡 响应格式

### 成功响应
```json
{
  "data": "响应数据",
  "message": "操作成功"
}
```

### 错误响应
```json
{
  "error": "错误信息",
  "status": "error"
}
```

### 常见HTTP状态码
- **200**: 成功
- **201**: 创建成功
- **204**: 删除成功
- **400**: 请求参数错误
- **403**: 权限不足
- **404**: 资源不存在
- **500**: 服务器内部错误

## 🔧 错误处理

### 常见错误信息
```json
{
  "error": "用户名、密码和姓名是必需的"
}
```

```json
{
  "error": "Username already exists"
}
```

```json
{
  "error": "Email already exists"
}
```

```json
{
  "error": "用户名或密码错误"
}
```

```json
{
  "error": "只有超级管理员可以查看所有用户"
}
```

```json
{
  "error": "只能查看自己的信息"
}
```

## 📱 前端集成示例

### 1. 登录组件
```javascript
const login = async (username, password) => {
  try {
    const response = await fetch('http://localhost:8082/api/auth/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ username, password }),
    });

    if (response.ok) {
      const data = await response.json();
      localStorage.setItem('token', data.token);
      localStorage.setItem('user', JSON.stringify(data.user));
      return data;
    } else {
      const error = await response.json();
      throw new Error(error.error);
    }
  } catch (error) {
    console.error('Login failed:', error);
    throw error;
  }
};
```

### 2. API调用工具
```javascript
const apiCall = async (endpoint, options = {}) => {
  const token = localStorage.getItem('token');

  const response = await fetch(`http://localhost:8082${endpoint}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`,
      ...options.headers,
    },
  });

  if (response.status === 403) {
    // 权限不足，跳转到登录页
    window.location.href = '/login';
    return null;
  }

  return response.json();
};

// 获取所有用户
const getAllUsers = () => apiCall('/api/users');

// 获取用户详情
const getUserById = (id) => apiCall(`/api/users/${id}`);

// 创建用户
const createUser = (userData) => apiCall('/api/users', {
  method: 'POST',
  body: JSON.stringify(userData),
});

// 更新用户
const updateUser = (id, userData) => apiCall(`/api/users/${id}`, {
  method: 'PUT',
  body: JSON.stringify(userData),
});

// 删除用户
const deleteUser = (id) => apiCall(`/api/users/${id}`, {
  method: 'DELETE',
});
```

### 3. 权限检查
```javascript
const checkPermission = (requiredRole) => {
  const user = JSON.parse(localStorage.getItem('user') || '{}');

  const roleHierarchy = {
    'SUPER_ADMIN': 3,
    'TRANSACTION_ADMIN': 2,
    'USER': 1
  };

  return roleHierarchy[user.role] >= roleHierarchy[requiredRole];
};

// 使用示例
if (checkPermission('SUPER_ADMIN')) {
  // 显示管理员功能
}
```

## 📝 测试用例

### 使用curl测试
```bash
# 注册用户 (不提供邮箱)
curl -X POST http://localhost:8082/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "password": "password123",
    "fullName": "测试用户"
  }'

# 注册用户 (提供邮箱)
curl -X POST http://localhost:8082/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser2",
    "email": "test@example.com",
    "password": "password123",
    "fullName": "测试用户2"
  }'

# 登录
curl -X POST http://localhost:8082/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "password": "password123"
  }'

# 获取用户列表 (需要token)
curl -X GET http://localhost:8082/api/users \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

## 🚀 部署说明

### 环境要求
- Java 21+
- PostgreSQL 12+
- Maven 3.6+

### 启动服务
```bash
cd user-service
./mvnw spring-boot:run
```

### 配置文件
```yaml
# application.yml
server:
  port: 8082

spring:
  datasource:
    url: jdbc:postgresql://localhost:5433/postgres
    username: postgres
    password: Qwer1234
    driver-class-name: org.postgresql.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

jwt:
  secret: mySecretKey
  expiration: 86400
```

---

这个API文档为你提供了完整的前端开发所需信息，包括所有端点、请求/响应格式、权限控制和前端集成示例。