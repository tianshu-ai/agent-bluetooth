[English](./README.md) | [简体中文](./README_zh.md)

# Agent Bluetooth

Agent Bluetooth 是面向 A2A（Agent-to-Agent）跨网络发现与安全中继的服务。它通过出站 WebSocket 连接，将处于内网、NAT 或防火墙背后的 Agent 实例安全暴露为统一的 HTTP A2A 端点。

本文档介绍如何部署启动该服务、创建 Provider 获取通信凭据，并将其配置到天枢（Tianshu）中使用。

---

## 快速目录

1. [启动服务](#1-启动服务)
2. [调用 API 创建 Provider 并获取 Key](#2-调用-api-创建-provider-并获取-key)
3. [将 Key 维护到天枢配置](#3-将-key-维护到天枢配置)

---

## 1. 启动服务

### 1.1 环境要求
- Node.js >= 20
- npm / pnpm

### 1.2 安装依赖与配置

1. 克隆代码并安装依赖：
   ```bash
   git clone https://github.com/tianshu-ai/agent-bluetooth.git
   cd agent-bluetooth
   npm install
   ```

2. 准备配置文件 `config.json`（设置管理员密钥）：
   ```bash
   cp config.json.sample config.json
   ```
   编辑 `config.json`，设置你的 `adminKeys`（用于调用管理 API）：
   ```json
   {
     "adminKeys": [
       "your-secret-admin-key"
     ]
   }
   ```

### 1.3 启动服务

```bash
# 编译 TypeScript
npm run build

# 启动服务（默认监听端口 3002）
npm start
```

> **可选环境变量**：
> - `PORT`：服务监听端口（默认 `3002`）
> - `PUBLIC_URL`：对外公开访问地址（例如 `https://relay.yourdomain.com`，默认 `http://localhost:3002`）
> - `DB_PATH`：SQLite 数据库持久化路径（默认 `./data/bluetooth.db`）
> - `CONFIG_PATH`：配置文件路径（默认 `./config.json`）
>
> 示例：
> ```bash
> PORT=3002 PUBLIC_URL=https://relay.yourdomain.com npm start
> ```

---

## 2. 调用 API 创建 Provider 并获取 Key

服务启动后，通过管理员接口创建 Provider 凭据（Token）。

### 2.1 创建 Provider

向 `/admin/providers` 发送 POST 请求：

```bash
curl -X POST http://localhost:3002/admin/providers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-secret-admin-key" \
  -d '{
    "providerId": "my-team",
    "providerName": "My Team Agents"
  }'
```

**参数说明**：
- `providerId`（必填）：Provider 的唯一英文标识，将作为接入该 Provider 的所有 Agent 的组织命名空间（`orgId`）。
- `providerName`（可选）：易读的显示名称。

**返回示例**：
```json
{
  "ok": true,
  "provider": {
    "id": "prov_1a2b3c4d5e6f7g8h",
    "providerId": "my-team",
    "providerName": "My Team Agents",
    "createdAt": 1732630000000
  },
  "token": "bt_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

> ⚠️ **注意**：
> 返回的 `token`（形如 `bt_...`）**仅在创建时明文返回一次**，数据库只存储其 SHA-256 哈希。请妥善保存该 Token！

### 2.2 辅助管理接口

- **查询已创建的 Provider 列表**：
  ```bash
  curl -H "Authorization: Bearer your-secret-admin-key" http://localhost:3002/admin/providers
  ```

- **删除 Provider**：
  ```bash
  curl -X DELETE -H "Authorization: Bearer your-secret-admin-key" http://localhost:3002/admin/providers/my-team
  ```

---

## 3. 将 Key 维护到天枢配置

获取到 Provider 的 `token` 后，将其配置到天枢（Tianshu）中，使天枢能够自动通过该中继服务连接并暴露 Agent。

### 3.1 修改天枢配置文件

打开天枢配置文件 `~/.tianshu/config.json`，在根对象中添加或修改 `agentBluetooth` 配置项：

```json
{
  "agentBluetooth": {
    "url": "ws://localhost:3002",
    "apiKey": "bt_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  }
}
```

**字段说明**：
- `url`：Agent Bluetooth 服务的 WebSocket 连接地址。
  - 本地测试：`ws://localhost:3002`
  - 生产公网：`wss://relay.yourdomain.com`
- `apiKey`：第 2 步中创建 Provider 时生成的 `token`（即 `bt_...` 开头的密钥）。

### 3.2 重启天枢生效

保存配置文件后，重启天枢服务即可自动完成与中继服务的注册连接。连接建立后，天枢中的 Agent 即可在不需要公网 IP 的情况下，通过 Agent Bluetooth 提供的稳定公网端点进行相互发现和 A2A 调用。

---

## 许可证

[Apache-2.0](./LICENSE)
[English](./README.md) | [简体中文](./README_zh.md)

# Agent Bluetooth

Agent Bluetooth 是面向 A2A（Agent-to-Agent）跨网络发现与安全中继的服务。它通过出站 WebSocket 连接，将处于内网、NAT 或防火墙背后的 Agent 实例安全暴露为统一的 HTTP A2A 端点。

本文档介绍如何部署启动该服务、创建 Provider 获取通信凭据，并将其配置到天枢（Tianshu）中使用。

---

## 快速目录

1. [启动服务](#1-启动服务)
2. [调用 API 创建 Provider 并获取 Key](#2-调用-api-创建-provider-并获取-key)
3. [将 Key 维护到天枢配置](#3-将-key-维护到天枢配置)

---

## 1. 启动服务

### 1.1 环境要求
- Node.js >= 20
- npm / pnpm

### 1.2 安装依赖与配置

1. 克隆代码并安装依赖：
   ```bash
   git clone https://github.com/tianshu-ai/agent-bluetooth.git
   cd agent-bluetooth
   npm install
   ```

2. 准备配置文件 `config.json`（设置管理员密钥）：
   ```bash
   cp config.json.sample config.json
   ```
   编辑 `config.json`，设置你的 `adminKeys`（用于调用管理 API）：
   ```json
   {
     "adminKeys": [
       "your-secret-admin-key"
     ]
   }
   ```

### 1.3 启动服务

```bash
# 编译 TypeScript
npm run build

# 启动服务（默认监听端口 3002）
npm start
```

> **可选环境变量**：
> - `PORT`：服务监听端口（默认 `3002`）
> - `PUBLIC_URL`：对外公开访问地址（例如 `https://relay.yourdomain.com`，默认 `http://localhost:3002`）
> - `DB_PATH`：SQLite 数据库持久化路径（默认 `./data/bluetooth.db`）
> - `CONFIG_PATH`：配置文件路径（默认 `./config.json`）
>
> 示例：
> ```bash
> PORT=3002 PUBLIC_URL=https://relay.yourdomain.com npm start
> ```

---

## 2. 调用 API 创建 Provider 并获取 Key

服务启动后，通过管理员接口创建 Provider 凭据（Token）。

### 2.1 创建 Provider

向 `/admin/providers` 发送 POST 请求：

```bash
curl -X POST http://localhost:3002/admin/providers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-secret-admin-key" \
  -d '{
    "providerId": "my-team",
    "providerName": "My Team Agents"
  }'
```

**参数说明**：
- `providerId`（必填）：Provider 的唯一英文标识，将作为接入该 Provider 的所有 Agent 的组织命名空间（`orgId`）。
- `providerName`（可选）：易读的显示名称。

**返回示例**：
```json
{
  "ok": true,
  "provider": {
    "id": "prov_1a2b3c4d5e6f7g8h",
    "providerId": "my-team",
    "providerName": "My Team Agents",
    "createdAt": 1732630000000
  },
  "token": "bt_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

> ⚠️ **注意**：
> 返回的 `token`（形如 `bt_...`）**仅在创建时明文返回一次**，数据库只存储其 SHA-256 哈希。请妥善保存该 Token！

### 2.2 辅助管理接口

- **查询已创建的 Provider 列表**：
  ```bash
  curl -H "Authorization: Bearer your-secret-admin-key" http://localhost:3002/admin/providers
  ```

- **删除 Provider**：
  ```bash
  curl -X DELETE -H "Authorization: Bearer your-secret-admin-key" http://localhost:3002/admin/providers/my-team
  ```

---

## 3. 将 Key 维护到天枢配置

获取到 Provider 的 `token` 后，将其配置到天枢（Tianshu）中，使天枢能够自动通过该中继服务连接并暴露 Agent。

### 3.1 修改天枢配置文件

打开天枢配置文件 `~/.tianshu/config.json`，在根对象中添加或修改 `agentBluetooth` 配置项：

```json
{
  "agentBluetooth": {
    "url": "ws://localhost:3002",
    "apiKey": "bt_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  }
}
```

**字段说明**：
- `url`：Agent Bluetooth 服务的 WebSocket 连接地址。
  - 本地测试：`ws://localhost:3002`
  - 生产公网：`wss://relay.yourdomain.com`
- `apiKey`：第 2 步中创建 Provider 时生成的 `token`（即 `bt_...` 开头的密钥）。

### 3.2 重启天枢生效

保存配置文件后，重启天枢服务即可自动完成与中继服务的注册连接。连接建立后，天枢中的 Agent 即可在不需要公网 IP 的情况下，通过 Agent Bluetooth 提供的稳定公网端点进行相互发现和 A2A 调用。

---

## 许可证

[Apache-2.0](./LICENSE)
