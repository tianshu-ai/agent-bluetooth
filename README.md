[English](./README.md) | [简体中文](./README_zh.md)

# Agent Bluetooth

Agent Bluetooth is a relay service for cross-network Agent-to-Agent (A2A) discovery and communication. It exposes Agent instances running behind NATs, firewalls, or in private networks as stable, accessible HTTP A2A endpoints via outbound WebSocket connections.

This document walks you through starting the service, creating a Provider via the API to obtain communication credentials, and configuring them in Tianshu.

---

## Table of Contents

1. [Starting the Service](#1-starting-the-service)
2. [Creating a Provider via API and Obtaining a Key](#2-creating-a-provider-via-api-and-obtaining-a-key)
3. [Configuring the Key in Tianshu](#3-configuring-the-key-in-tianshu)

---

## 1. Starting the Service

### 1.1 Prerequisites
- Node.js >= 20
- npm / pnpm

### 1.2 Installation & Configuration

1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/tianshu-ai/agent-bluetooth.git
   cd agent-bluetooth
   npm install
   ```

2. Create the configuration file `config.json` to define admin keys:
   ```bash
   cp config.json.sample config.json
   ```
   Edit `config.json` to set your `adminKeys` (used for authenticating admin API calls):
   ```json
   {
     "adminKeys": [
       "your-secret-admin-key"
     ]
   }
   ```

### 1.3 Running the Server

```bash
# Build TypeScript
npm run build

# Start the server (default port: 3002)
npm start
```

> **Optional Environment Variables**:
> - `PORT`: Port to listen on (default: `3002`).
> - `PUBLIC_URL`: Base public URL for external access (e.g., `https://relay.yourdomain.com`, default: `http://localhost:3002`).
> - `DB_PATH`: SQLite database file path (default: `./data/bluetooth.db`).
> - `CONFIG_PATH`: Path to configuration file (default: `./config.json`).
>
> Example:
> ```bash
> PORT=3002 PUBLIC_URL=https://relay.yourdomain.com npm start
> ```

---

## 2. Creating a Provider via API and Obtaining a Key

Once the service is running, create a Provider via the admin API to generate a communication token.

### 2.1 Create a Provider

Send a `POST` request to `/admin/providers`:

```bash
curl -X POST http://localhost:3002/admin/providers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-secret-admin-key" \
  -d '{
    "providerId": "my-team",
    "providerName": "My Team Agents"
  }'
```

**Parameters**:
- `providerId` (required): Unique identifier for the provider. This acts as the organization namespace (`orgId`) for all agents connected under this provider.
- `providerName` (optional): Human-readable display name.

**Response Example**:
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

> ⚠️ **Important**:
> The `token` (starting with `bt_...`) is **only returned once in plaintext upon creation**. The database stores only its SHA-256 hash. Please save and store this token securely!

### 2.2 Provider Management Endpoints

- **List existing Providers**:
  ```bash
  curl -H "Authorization: Bearer your-secret-admin-key" http://localhost:3002/admin/providers
  ```

- **Delete a Provider**:
  ```bash
  curl -X DELETE -H "Authorization: Bearer your-secret-admin-key" http://localhost:3002/admin/providers/my-team
  ```

---

## 3. Configuring the Key in Tianshu

Once you have the Provider `token`, add it to your Tianshu system configuration so that Tianshu can connect to the relay service and expose its agents.

### 3.1 Edit Tianshu Configuration

Open `~/.tianshu/config.json` and add or update the `agentBluetooth` section:

```json
{
  "agentBluetooth": {
    "url": "ws://localhost:3002",
    "apiKey": "bt_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  }
}
```

**Field Descriptions**:
- `url`: The WebSocket URL of the Agent Bluetooth server.
  - Local development: `ws://localhost:3002`
  - Production: `wss://relay.yourdomain.com`
- `apiKey`: The Provider `token` generated in Step 2 (starts with `bt_...`).

### 3.2 Restart Tianshu

Save the configuration and restart the Tianshu service. Upon startup, Tianshu will automatically register and maintain a persistent connection with the Agent Bluetooth relay. Agents registered in Tianshu will then be discoverable and callable via stable public endpoints without requiring a public IP address.

---

## License

[Apache-2.0](./LICENSE)
