# popvpn-cf-sub

把 PopVPN 官方套餐转为 **Clash / V2Ray / Sing-box** 通用订阅链接的 Cloudflare Workers 单文件方案。全程网页后台零命令行部署，免费版 Workers + KV 即可跑通。

> 基于开源社区 Worker 方案整理并精简部署流程。本仓库仅包含通用客户端逻辑与部署文档，不含任何个人账号、密码、Token 或私有节点凭证。

---

## 核心特性

- **固定设备码不爆名额**：通过固定的 32 位 `POPVPN_DEVICE_ID` + KV 存 `state` 和 `cache`，客户端拉订阅只读 KV 不登录，长期只占账号 `1 / 5` 台设备。
- **每 6 小时自动刷新**：通过 Cron `0 */6 * * *` 定时拉取最新节点，客户端直接订阅即可自动跟新。
- **三格式原生输出**：同一条订阅链接默认输出 **Clash (mihomo)** YAML，加 `?format=v2ray` 出 V2Ray Base64，加 `?format=singbox` 出 Sing-box JSON。
- **优先现代协议**：默认按 `vless_reality` → `vmess_tls` → `vless_grpc` → `vless` → `vmess` → `shadowsocks` 顺序解析。

---

## 仓库文件

| 文件 | 用途 |
| :--- | :--- |
| `worker.js` | Cloudflare Worker 单文件脚本（整段复制进编辑器 Deploy） |
| `locations.md` | 472 个地区 / 64 个国家完整代码清单与 28 地区推荐组合 |
| `skills/SKILL.md` | 给 Claude Code / Codex / Cursor 的一键辅助生成密钥与排错手册 |

---

## 5 步 Cloudflare 网页部署（零命令行）

### 第 0 步：先领 PopVPN 180 天并生成两个随机密钥

1. 前往 [account.popvpn.app](https://account.popvpn.app/) 领取 Early Adopters Program 免费 180 天 Premium（免信用卡，12 月 28 日截止）。
2. 在浏览器任意页面按 `F12` 打开控制台，分别运行以下两行并记下来：

```js
// 1. 生成 POPVPN_DEVICE_ID（32 位十六进制，生成一次后永远别改）
[...crypto.getRandomValues(new Uint8Array(16))].map(b=>b.toString(16).padStart(2,'0')).join('')

// 2. 生成 SUB_TOKEN（48 位十六进制，订阅密钥，勿分享）
[...crypto.getRandomValues(new Uint8Array(24))].map(b=>b.toString(16).padStart(2,'0')).join('')
```

### 第 1 步：建 KV 命名空间

Cloudflare 后台 → **Workers KV** → 创建命名空间，名字填 `popvpn-sub-kv`。建好放着，不用手动加键值。

### 第 2 步：建 Worker 并贴入 `worker.js`

1. 左侧进入 **Workers & Pages** → 创建应用程序 → 选 **Hello World** 模板，名字填 `popvpn-sub` → 先点 **Deploy**。
2. 点 **Edit code**，全选清空，把本仓库 `worker.js` 整段粘进去，再点 **Deploy**。

### 第 3 步：绑定 KV（最容易填反）

进入 Worker → **Bindings / 绑定** → **Add binding** → 类型选 **KV namespace**：
- **Variable name（变量名）**：`POPVPN_KV`（代码里写死，必须一字不差、全大写）
- **KV namespace**：下拉选择第 1 步建的 `popvpn-sub-kv`

保存即可。

### 第 4 步：填环境变量 + 设 6 小时定时任务

1. 进入 **Settings → Variables and Secrets**，添加以下变量（怕忘记值可选 **Text** 明文，否则选 **Secret** 机密）：

```text
POPVPN_EMAIL     = 你的 PopVPN 邮箱（或账号）
POPVPN_PASSWORD  = 你的 PopVPN 密码
POPVPN_DEVICE_ID = 第 0 步生成的 32 位十六进制
SUB_TOKEN        = 第 0 步生成的订阅令牌
PLATFORM         = windows          (类型选 Text)
```

可选普通变量（类型选 **Text**）：

```text
LOCATIONS        = 地区代码列表（不填默认 15 个，建议不超过 30 个）
NO_FALLBACKS     = 1               （填 1 去掉备用协议节点；不填保留）
```

全部加完务必点 **Deploy / 保存**，否则不生效。

2. 进入 **Settings → Triggers → Cron Triggers** → Add，表达式填：

```text
0 */6 * * *
```

### 第 5 步：首次手动刷新并导入客户端

1. 浏览器打开探活地址，看到 `ok` 说明 Worker 正常：
   ```text
   https://popvpn-sub.<你的子域>.workers.dev/healthz
   ```
2. 打开首次刷新地址（把 `<SUB_TOKEN>` 换成你的）：
   ```text
   https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>?refresh=1
   ```
   **页面会同步转圈 1~2 分钟，这是正常现象，千万别关标签页也别连点刷新。** 跑完看到 `refresh ok: N proxies` 即成功。
3. 去掉 `?refresh=1` 就是你的订阅链接：
   - Clash / mihomo：`https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>`
   - V2Ray 通用：`https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>?format=v2ray`
   - Sing-box：`https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>?format=singbox`

---

## 推荐 `LOCATIONS` 地区组合（Workers 免费版 50 子请求安全值）

Workers 免费版单次刷新上限 `50` 个子请求，一轮固定消耗约 `12` 个，每个地区再占 `1` 个，总数建议不超过 `30` 个（`28` 个最稳）。完整 472 地区清单见 [`locations.md`](./locations.md)。

**自用组合（含 11 个 Premium，28 地区 · 圣何塞已换为支持 Reality 的圣克拉拉）：**
```text
JP,HK,TW,SG,KR,TH,MY,ID,PH,VN,US:Seattle,US:LosAngeles,US:NewYork,US:SantaClara,GB,DE,FR,NL,CA,AU,CH,SE,ES,IT,PL,TR,IN,NZ
```

**全免费组合（0 Premium，28 地区 · 免费账号直接用）：**
```text
JP,HK,SG,US:Seattle,US:LosAngeles,US:NewYork,US:SantaClara,GB,DE,FR,NL,CA,CH,SE,ES,IT,PL,FI,NO,DK,IE,AT,BE,CZ,PT,RO,SK,HU
```

---

## 常见报错速查

| 现象 | 原因与处理 |
| :--- | :--- |
| 订阅链接 `404` | `SUB_TOKEN` 拼错，或路径漏写 `/sub/` |
| `?refresh=1` 转圈超 3 分钟 | 先别关再等会儿；如浏览器超时，去 KV 后台看是否已写入 `cache` 键 |
| `refresh failed: login failed` | `POPVPN_EMAIL` 或 `POPVPN_PASSWORD` 填错，改完重新 Deploy |
| 报错含 `KV` / `undefined` / `get` | 第 3 步绑定变量名写错，必须严格为 `POPVPN_KV` |
| `503 nodes not ready` | 缓存尚未生成，先访问一次 `?refresh=1` 等它跑完 |
| 节点数量异常少 | `LOCATIONS` 里写了无效代码，或填了免费账号拉不到的 Premium 地区 |
| 每 6 小时没自动更新 | 检查 Cron 表达式是否为 `0 */6 * * *`，并查看 Worker Logs |

---

## 安全与风险边界

1. 订阅链接等同于节点钥匙，切勿公开分享；如怀疑泄露，更换 `SUB_TOKEN` 并重新 Deploy。
2. 切勿公开 KV 里的 `state` 和 `cache` 内容，里面存有登录令牌与节点凭证。
3. 免费活动随时可能提前结束，官方也可能随时轮换客户端内置签名密钥导致脚本失效，建议当作免费备用线路使用。
