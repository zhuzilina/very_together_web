# Profile Service 调用指南

## 概述
Profile Service 是一个用于管理用户个人信息的微服务，基于 Spring Boot 开发，使用 PostgreSQL 数据库存储，支持 JWT token 认证。

## 服务配置
- **端口**: 8084
- **数据库**: PostgreSQL (profiles)
- **数据库连接**: localhost:5433
- **用户名**: postgres
- **密码**: Qwer1234
- **JWT Secret**: 与 user-service 一致
- **User Service URL**: http://localhost:8082

## 1. 数据库设置

### 1.1 创建数据库
```sql
-- 连接到 PostgreSQL
psql -U postgres -h localhost -p 5433

-- 创建数据库
CREATE DATABASE profiles;
```

### 1.2 验证数据库连接
```bash
# 使用服务启动时会自动创建表结构
# 验证数据库是否可用
psql -U postgres -h localhost -p 5433 -d profiles -c "\l"
```

## 2. 服务启动

### 2.1 编译启动
```bash
# 进入服务目录
cd profile-service

# 编译项目
mvn clean compile

# 启动服务
mvn spring-boot:run
```

### 2.2 打包启动
```bash
# 打包
mvn clean package

# 运行 jar 包
java -jar target/profile-service-0.0.1-SNAPSHOT.jar
```

### 2.3 验证服务启动
```bash
# 检查服务状态
curl http://localhost:8084/actuator/health

# 预期响应
{"status":"UP"}
```

## 3. API 使用指南

### 基础 URL
```
http://localhost:8084/api/profiles
```

### 3.1 创建用户档案
**请求**: POST /api/profiles

```bash
# 首先从 user-service 获取 token
TOKEN=$(curl -s -X POST http://localhost:8082/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password"
  }' | jq -r '.token')

# 创建用户档案
curl -X POST http://localhost:8084/api/profiles \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "userId": 1,
    "firstName": "张",
    "lastName": "三"
  }'
```

**响应**:
```json
{
  "id": 1,
  "userId": 1,
  "firstName": "张",
  "lastName": "三",
  "bio": null,
  "profileImageUrl": null,
  "phoneNumber": null,
  "location": null,
  "birthDate": null,
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T10:00:00"
}
```

### 3.2 获取用户档案
**请求**: GET /api/profiles/{userId}

```bash
# 获取 token
TOKEN=$(curl -s -X POST http://localhost:8082/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password"
  }' | jq -r '.token')

# 获取用户档案
curl -X GET http://localhost:8084/api/profiles/1 \
  -H "Authorization: Bearer $TOKEN"
```

**响应**:
```json
{
  "id": 1,
  "userId": 1,
  "firstName": "张",
  "lastName": "三",
  "bio": "我是一名软件工程师",
  "profileImageUrl": "https://example.com/avatar.jpg",
  "phoneNumber": "13800138000",
  "location": "北京市",
  "birthDate": "1990-01-01T00:00:00",
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T12:00:00"
}
```

### 3.3 更新用户档案
**请求**: PUT /api/profiles/{userId}

```bash
# 获取 token
TOKEN=$(curl -s -X POST http://localhost:8082/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password"
  }' | jq -r '.token')

# 更新用户档案
curl -X PUT http://localhost:8084/api/profiles/1 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "firstName": "张",
    "lastName": "三丰",
    "bio": "我是一名资深软件工程师",
    "phoneNumber": "13800138000",
    "location": "北京市朝阳区",
    "profileImageUrl": "https://example.com/new-avatar.jpg"
  }'
```

**响应**:
```json
{
  "id": 1,
  "userId": 1,
  "firstName": "张",
  "lastName": "三丰",
  "bio": "我是一名资深软件工程师",
  "profileImageUrl": "https://example.com/new-avatar.jpg",
  "phoneNumber": "13800138000",
  "location": "北京市朝阳区",
  "birthDate": null,
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T12:30:00"
}
```

### 3.4 删除用户档案
**请求**: DELETE /api/profiles/{userId}

```bash
# 获取 token
TOKEN=$(curl -s -X POST http://localhost:8082/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password"
  }' | jq -r '.token')

# 删除用户档案
curl -X DELETE http://localhost:8084/api/profiles/1 \
  -H "Authorization: Bearer $TOKEN"
```

**响应**: HTTP 204 No Content

## 4. 前端集成示例

### 4.1 JavaScript Fetch API
```javascript
// 创建档案
async function createProfile(userId, firstName, lastName) {
  const response = await fetch('http://localhost:8084/api/profiles', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      userId: userId,
      firstName: firstName,
      lastName: lastName
    })
  });

  if (!response.ok) {
    throw new Error('Failed to create profile');
  }

  return await response.json();
}

// 获取档案
async function getProfile(userId) {
  const response = await fetch(`http://localhost:8084/api/profiles/${userId}`);

  if (!response.ok) {
    throw new Error('Profile not found');
  }

  return await response.json();
}

// 更新档案
async function updateProfile(userId, profileData) {
  const response = await fetch(`http://localhost:8084/api/profiles/${userId}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(profileData)
  });

  if (!response.ok) {
    throw new Error('Failed to update profile');
  }

  return await response.json();
}
```

### 4.2 React 组件示例
```jsx
import React, { useState, useEffect } from 'react';

function ProfileManager({ userId }) {
  const [profile, setProfile] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchProfile();
  }, [userId]);

  const fetchProfile = async () => {
    try {
      const response = await fetch(`http://localhost:8084/api/profiles/${userId}`);
      if (response.ok) {
        const data = await response.json();
        setProfile(data);
      } else if (response.status === 404) {
        setProfile(null);
      }
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  const createProfile = async (profileData) => {
    try {
      const response = await fetch('http://localhost:8084/api/profiles', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ userId, ...profileData })
      });

      if (response.ok) {
        const newProfile = await response.json();
        setProfile(newProfile);
      }
    } catch (err) {
      setError(err.message);
    }
  };

  const updateProfile = async (profileData) => {
    try {
      const response = await fetch(`http://localhost:8084/api/profiles/${userId}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(profileData)
      });

      if (response.ok) {
        const updatedProfile = await response.json();
        setProfile(updatedProfile);
      }
    } catch (err) {
      setError(err.message);
    }
  };

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      {profile ? (
        <div>
          <h2>{profile.firstName} {profile.lastName}</h2>
          <p>{profile.bio}</p>
          <p>电话: {profile.phoneNumber}</p>
          <p>地址: {profile.location}</p>
        </div>
      ) : (
        <div>
          <p>暂无档案信息</p>
          <button onClick={() => createProfile({ firstName: '新', lastName: '用户' })}>
            创建档案
          </button>
        </div>
      )}
    </div>
  );
}
```

## 5. 认证和授权

### 5.1 JWT Token 认证
所有 profile-service 的 API 都需要在请求头中包含有效的 JWT token：

```
Authorization: Bearer <your_jwt_token>
```

### 5.2 用户权限验证
profile-service 会验证：
1. JWT token 是否有效
2. token 中的用户是否与请求的用户ID匹配

### 5.3 认证流程
1. 前端从 user-service 获取 JWT token
2. 在请求 profile-service 时携带 token
3. profile-service 验证 token 的有效性
4. 调用 user-service 的 `/api/auth/validate-token` 接口验证用户权限
5. 只有 token 中的用户与请求的用户ID匹配时才允许操作

## 6. 错误处理

### 6.1 常见错误码
- **400 Bad Request**: 请求参数错误
- **401 Unauthorized**: 未提供 token 或 token 无效
- **403 Forbidden**: 用户无权限访问该用户的档案
- **404 Not Found**: 档案不存在
- **500 Internal Server Error**: 服务器内部错误

### 6.2 错误响应格式
```json
{
  "timestamp": "2024-01-01T12:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Profile not found for user ID: 1",
  "path": "/api/profiles/1"
}
```

## 7. 跨域配置

服务已配置支持以下跨域来源：
- http://localhost:3000
- http://localhost:8080
- http://localhost:4200
- http://localhost:5173
- 以及对应的 127.0.0.1 地址

## 8. 监控和健康检查

### 8.1 健康检查
```bash
curl http://localhost:8084/actuator/health
```

### 8.2 服务信息
```bash
curl http://localhost:8084/actuator/info
```

## 9. 与 User Service 集成

### 9.1 工作流程
1. 用户通过 User Service 注册/登录
2. 获取 JWT token 和用户 ID
3. 调用 Profile Service 创建或更新用户档案（携带 token）
4. 前端展示完整的用户信息

### 9.2 Token 验证 API
User Service 提供了以下 token 验证接口：

#### 验证 token 与用户ID匹配
```bash
curl -X POST http://localhost:8082/api/auth/validate-token \
  -H "Content-Type: application/json" \
  -d '{
    "token": "your_jwt_token",
    "userId": 1
  }'
```

#### 验证 token 有效性
```bash
curl -X POST http://localhost:8082/api/auth/validate-token-only \
  -H "Content-Type: application/json" \
  -d '{
    "token": "your_jwt_token"
  }'
```

### 9.3 集成示例
```javascript
// 用户登录后获取档案
async function getUserProfile(userId) {
  try {
    // 先从 User Service 获取用户基本信息
    const userResponse = await fetch(`http://localhost:8082/api/users/${userId}`);
    const user = await userResponse.json();

    // 再从 Profile Service 获取详细信息
    const profileResponse = await fetch(`http://localhost:8084/api/profiles/${userId}`);
    let profile = null;

    if (profileResponse.ok) {
      profile = await profileResponse.json();
    }

    return { user, profile };
  } catch (error) {
    console.error('Error fetching user profile:', error);
    throw error;
  }
}
```

## 10. 数据库结构

### 10.1 profiles 表结构
```sql
CREATE TABLE profiles (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    bio VARCHAR(255),
    profile_image_url VARCHAR(500),
    phone_number VARCHAR(20),
    location VARCHAR(255),
    birth_date TIMESTAMP,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

### 10.2 索引
```sql
CREATE INDEX idx_profiles_user_id ON profiles(user_id);
```

## 11. 性能考虑

- 数据库连接池使用 Spring Boot 默认配置
- 启用了 SQL 查询日志记录用于调试
- 建议在生产环境中关闭 `show-sql`
- 考虑添加缓存层提高读取性能
- JWT token 验证会调用 user-service，建议在实际部署中配置合理的超时时间