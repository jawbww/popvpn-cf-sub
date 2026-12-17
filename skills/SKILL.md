---
name: popvpn-cf-sub-assistant
description: 协助用户一步步完成 PopVPN Cloudflare Worker 通用订阅部署：本地安全生成随机设备码与订阅令牌、挑选不超 50 子请求的地区组合、核对 KV/变量与排查报错。
---

# PopVPN Cloudflare Worker 部署助手（SKILL.md）

当你帮用户部署本仓库的 `worker.js` 时，严格遵守以下隐私与防错流程：

## 隐私红线
- 绝对不要向用户索要或把用户的 `POPVPN_EMAIL`、`POPVPN_PASSWORD`、KV 的 `state`/`cache` 内容写入任何文件或日志。
- 所有账号密码只引导用户在 Cloudflare 网页后台手动填写。

## 执行步骤

1. **本地生成两个高熵随机值**：
   - 使用 Node.js 或 Python 本地生成：
     - `POPVPN_DEVICE_ID`：32 位小写十六进制（16 字节随机），提醒用户**生成一次后永远别改**，否则会多占账号设备数。
     - `SUB_TOKEN`：48 位小写十六进制（24 字节随机），提醒用户妥善保管不要公开。
2. **帮用户定制 `LOCATIONS`（严控不超过 30 个）**：
   - 询问用户是否已领取 180 天 Premium，以及常用地区。
   - 对照 `locations.md` 拼出逗号分隔字符串，默认推荐 28 个以内的自用含 Premium 组合（已把仅 SS 的 `US:SanJose` 替换为支持 Reality 的 `US:SantaClara`），绝不超过 30 个（避免撞 Cloudflare Workers 免费版 50 子请求上限）。
3. **逐项带用户走完 5 步网页配置**：
   - 第 1 步：建 KV 命名空间 `popvpn-sub-kv`（不手动建键值）。
   - 第 2 步：建 Worker `popvpn-sub`，整段粘贴 `worker.js` 并 Deploy。
   - 第 3 步：Bindings 绑定 KV，**反复核对变量名严格为 `POPVPN_KV`**（不能和 `popvpn-sub-kv` 写反）。
   - 第 4 步：填 `POPVPN_EMAIL`、`POPVPN_PASSWORD`、`POPVPN_DEVICE_ID`、`SUB_TOKEN`、`PLATFORM=windows` 及 `LOCATIONS`，填完必须点 Deploy；再在 Triggers 加 Cron `0 */6 * * *`。
   - 第 5 步：先访问 `/healthz` 确认 `ok`，再访问 `/sub/<SUB_TOKEN>?refresh=1` 并提醒用户**耐心等 1~2 分钟同步转圈别关页**，直到出现 `refresh ok: N proxies`，然后去掉 `?refresh=1` 导入 Clash / V2Ray / Sing-box。
4. **排错响应**：
   - 根据用户发来的报错（404 / 503 / login failed / KV undefined / 超时）对照 `README.md` 速查表给出精准修复动作。
