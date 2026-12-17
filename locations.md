# PopVPN 地区清单与 LOCATIONS 组合

数据来源：2026-12-16 拉取的节点列表，2026-12-17 现调 API 复核分组。共 472 个地区、64 个国家：免费分组 FREE_CORE 374 个，Premium 分组 PREMIUM_GLOBAL 98 个。

用法：把下面代码块整段复制，粘贴到 Cloudflare Worker 的普通变量 `LOCATIONS` 里（类型选 Text），保存并 Deploy，再打开一次 `?refresh=1` 链接等它显示 `refresh ok`。

> 注意：Workers 免费版单次刷新最多 50 个子请求，一轮固定消耗约 12 个（账号校验 + 节点列表分块），每个地区再占 1 个。地区总数建议不超过 30 个，28 个是留了重试余量的安全值。Premium 地区需要账号有 Premium 订阅，免费账号填了也拉不到（只会跳过，不影响其他地区）。

## 自用组合（含 Premium）（28 个地区）

含 11 个 Premium 地区，适合有 Premium 订阅的账号。美国圣何塞只有 Shadowsocks 协议，已换成免费且有 Reality 的圣克拉拉。

```text
JP,HK,TW,SG,KR,TH,MY,ID,PH,VN,US:Seattle,US:LosAngeles,US:NewYork,US:SantaClara,GB,DE,FR,NL,CA,AU,CH,SE,ES,IT,PL,TR,IN,NZ
```

| 代码 | 中文 | 分组 |
|---|---|---|
| `JP` | 日本 | 免费 |
| `HK` | 香港 | 免费 |
| `TW` | 台湾 | Premium |
| `SG` | 新加坡 | 免费 |
| `KR` | 韩国 | Premium |
| `TH` | 泰国 | Premium |
| `MY` | 马来西亚 | Premium |
| `ID` | 印度尼西亚 | Premium |
| `PH` | 菲律宾 | Premium |
| `VN` | 越南 | Premium |
| `US:Seattle` | 美国西雅图 | 免费 |
| `US:LosAngeles` | 美国洛杉矶 | 免费 |
| `US:NewYork` | 美国纽约 | 免费 |
| `US:SantaClara` | 美国圣克拉拉 | 免费 |
| `GB` | 英国 | 免费 |
| `DE` | 德国 | 免费 |
| `FR` | 法国 | 免费 |
| `NL` | 荷兰 | 免费 |
| `CA` | 加拿大 | 免费 |
| `AU` | 澳大利亚 | Premium |
| `CH` | 瑞士 | 免费 |
| `SE` | 瑞典 | 免费 |
| `ES` | 西班牙 | 免费 |
| `IT` | 意大利 | 免费 |
| `PL` | 波兰 | 免费 |
| `TR` | 土耳其 | Premium |
| `IN` | 印度 | Premium |
| `NZ` | 新西兰 | Premium |

## 分享组合（全免费）（28 个地区）

一个 Premium 地区都没有，分享给没有订阅的人用这个，不会缺节点也不会白耗请求次数。

```text
JP,HK,SG,US:Seattle,US:LosAngeles,US:NewYork,US:SantaClara,GB,DE,FR,NL,CA,CH,SE,ES,IT,PL,FI,NO,DK,IE,AT,BE,CZ,PT,RO,SK,HU
```

| 代码 | 中文 | 分组 |
|---|---|---|
| `JP` | 日本 | 免费 |
| `HK` | 香港 | 免费 |
| `SG` | 新加坡 | 免费 |
| `US:Seattle` | 美国西雅图 | 免费 |
| `US:LosAngeles` | 美国洛杉矶 | 免费 |
| `US:NewYork` | 美国纽约 | 免费 |
| `US:SantaClara` | 美国圣克拉拉 | 免费 |
| `GB` | 英国 | 免费 |
| `DE` | 德国 | 免费 |
| `FR` | 法国 | 免费 |
| `NL` | 荷兰 | 免费 |
| `CA` | 加拿大 | 免费 |
| `CH` | 瑞士 | 免费 |
| `SE` | 瑞典 | 免费 |
| `ES` | 西班牙 | 免费 |
| `IT` | 意大利 | 免费 |
| `PL` | 波兰 | 免费 |
| `FI` | 芬兰 | 免费 |
| `NO` | 挪威 | 免费 |
| `DK` | 丹麦 | 免费 |
| `IE` | 爱尔兰 | 免费 |
| `AT` | 奥地利 | 免费 |
| `BE` | 比利时 | 免费 |
| `CZ` | 捷克 | 免费 |
| `PT` | 葡萄牙 | 免费 |
| `RO` | 罗马尼亚 | 免费 |
| `SK` | 斯洛伐克 | 免费 |
| `HU` | 匈牙利 | 免费 |

## 脚本默认组合（15 个地区）

`worker.js` 不填 `LOCATIONS` 时的默认值，含 4 个 Premium（TW、KR、US:SanJose、AU）。

```text
JP,HK,TW,SG,KR,US:SanJose,US:Seattle,GB,DE,FR,NL,CA,AU,CH,SE
```

| 代码 | 中文 | 分组 |
|---|---|---|
| `JP` | 日本 | 免费 |
| `HK` | 香港 | 免费 |
| `TW` | 台湾 | Premium |
| `SG` | 新加坡 | 免费 |
| `KR` | 韩国 | Premium |
| `US:SanJose` | 美国圣何塞 | Premium |
| `US:Seattle` | 美国西雅图 | 免费 |
| `GB` | 英国 | 免费 |
| `DE` | 德国 | 免费 |
| `FR` | 法国 | 免费 |
| `NL` | 荷兰 | 免费 |
| `CA` | 加拿大 | 免费 |
| `AU` | 澳大利亚 | Premium |
| `CH` | 瑞士 | 免费 |
| `SE` | 瑞典 | 免费 |

## 美国以外全部地区（63 个国家，每国 1 个）

| 代码 | 中文 | 分组 | 可用协议 |
|---|---|---|---|
| `AR` | 阿根廷 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `AT` | 奥地利 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `AU` | 澳大利亚 | Premium | shadowsocks, vmess_tls, vmess |
| `BD` | 孟加拉国 | Premium | shadowsocks, vless_reality, vmess_tls |
| `BE` | 比利时 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `BG` | 保加利亚 | Premium | shadowsocks, vless_reality, vmess_tls |
| `BR` | 巴西 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `CA` | 加拿大 | 免费 | shadowsocks, vless_reality, vmess_tls, vless, vmess |
| `CH` | 瑞士 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `CL` | 智利 | Premium | shadowsocks, vless_reality, vmess_tls |
| `CO` | 哥伦比亚 | Premium | vless_reality, vmess_tls |
| `CZ` | 捷克 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `DE` | 德国 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `DK` | 丹麦 | 免费 | shadowsocks, vmess_tls, vmess |
| `EE` | 爱沙尼亚 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `EG` | 埃及 | Premium | vless_reality, vmess_tls |
| `ES` | 西班牙 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `FI` | 芬兰 | 免费 | shadowsocks, vless_reality, vmess_tls, vless |
| `FR` | 法国 | 免费 | shadowsocks, vless_reality, vmess_tls, vless, vmess |
| `GB` | 英国 | 免费 | shadowsocks, vless_reality, vmess_tls, vless, vmess |
| `GR` | 希腊 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `HK` | 香港 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `HR` | 克罗地亚 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `HU` | 匈牙利 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `ID` | 印度尼西亚 | Premium | shadowsocks, vmess_tls |
| `IE` | 爱尔兰 | 免费 | shadowsocks, vmess_tls, vmess |
| `IL` | 以色列 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `IN` | 印度 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `IS` | 冰岛 | Premium | shadowsocks, vmess_tls, vmess |
| `IT` | 意大利 | 免费 | shadowsocks, vless_reality, vmess_tls, shadowsocks_alt, vmess |
| `JP` | 日本 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `KH` | 柬埔寨 | Premium | shadowsocks, vmess_tls |
| `KR` | 韩国 | Premium | shadowsocks, vless_reality, vmess_tls |
| `LK` | 斯里兰卡 | Premium | shadowsocks, vless_reality, vmess_tls |
| `LT` | 立陶宛 | Premium | shadowsocks, vmess_tls |
| `LU` | 卢森堡 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `LV` | 拉脱维亚 | 免费 | shadowsocks, vless_reality, vmess_tls |
| `MD` | 摩尔多瓦 | Premium | shadowsocks, vless_reality, vmess_tls |
| `MX` | 墨西哥 | 免费 | shadowsocks, vless_reality, vmess_tls |
| `MY` | 马来西亚 | Premium | shadowsocks, vmess |
| `NG` | 尼日利亚 | Premium | shadowsocks |
| `NL` | 荷兰 | 免费 | shadowsocks, vless_reality, vmess_tls, vless, vmess |
| `NO` | 挪威 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `NP` | 尼泊尔 | Premium | shadowsocks, vless_reality, vmess_tls |
| `NZ` | 新西兰 | Premium | shadowsocks, vless_reality, vmess_tls |
| `PE` | 秘鲁 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `PH` | 菲律宾 | Premium | shadowsocks, vless_reality |
| `PL` | 波兰 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `PT` | 葡萄牙 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `RO` | 罗马尼亚 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `RS` | 塞尔维亚 | Premium | shadowsocks, vless_reality, vmess_tls |
| `RU` | 俄罗斯 | 免费 | shadowsocks, vless_reality, vmess_tls, vless |
| `SE` | 瑞典 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `SG` | 新加坡 | 免费 | shadowsocks, vless_reality, vmess_tls, vless, vmess |
| `SK` | 斯洛伐克 | 免费 | shadowsocks, vless_reality, vmess_tls, vmess |
| `TH` | 泰国 | Premium | vless_reality |
| `TJ` | 塔吉克斯坦 | Premium | vless_reality, vmess_tls |
| `TM` | 土库曼斯坦 | Premium | shadowsocks, vless_reality, vmess_tls |
| `TR` | 土耳其 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `TW` | 台湾 | Premium | shadowsocks, vless_reality, vmess_tls |
| `UA` | 乌克兰 | Premium | shadowsocks, vless_reality, vmess_tls, vmess |
| `VN` | 越南 | Premium | shadowsocks, vless_reality, vmess_tls |
| `ZA` | 南非 | Premium | shadowsocks, vless_reality, vmess_tls |

### Premium 非美国地区（34 个，可直接粘贴）

```text
AR,AU,BD,BG,BR,CL,CO,EG,GR,HR,ID,IN,IS,KH,KR,LK,LT,LU,MD,MY,NG,NP,NZ,PE,PH,RS,TH,TJ,TM,TR,TW,UA,VN,ZA
```

中文对应：AR 阿根廷、AU 澳大利亚、BD 孟加拉国、BG 保加利亚、BR 巴西、CL 智利、CO 哥伦比亚、EG 埃及、GR 希腊、HR 克罗地亚、ID 印度尼西亚、IN 印度、IS 冰岛、KH 柬埔寨、KR 韩国、LK 斯里兰卡、LT 立陶宛、LU 卢森堡、MD 摩尔多瓦、MY 马来西亚、NG 尼日利亚、NP 尼泊尔、NZ 新西兰、PE 秘鲁、PH 菲律宾、RS 塞尔维亚、TH 泰国、TJ 塔吉克斯坦、TM 土库曼斯坦、TR 土耳其、TW 台湾、UA 乌克兰、VN 越南、ZA 南非

### 免费非美国地区（29 个，可直接粘贴）

```text
AT,BE,CA,CH,CZ,DE,DK,EE,ES,FI,FR,GB,HK,HU,IE,IL,IT,JP,LV,MX,NL,NO,PL,PT,RO,RU,SE,SG,SK
```

中文对应：AT 奥地利、BE 比利时、CA 加拿大、CH 瑞士、CZ 捷克、DE 德国、DK 丹麦、EE 爱沙尼亚、ES 西班牙、FI 芬兰、FR 法国、GB 英国、HK 香港、HU 匈牙利、IE 爱尔兰、IL 以色列、IT 意大利、JP 日本、LV 拉脱维亚、MX 墨西哥、NL 荷兰、NO 挪威、PL 波兰、PT 葡萄牙、RO 罗马尼亚、RU 俄罗斯、SE 瑞典、SG 新加坡、SK 斯洛伐克

## 美国地区（409 个，45 个城市名）

美国按城市加编号拆分，带编号的如 `US:Atlanta101` 也是独立可调用的地区。常用就填无编号的城市版。

| 城市代码 | 中文 | 地区数 | 免费 | Premium |
|---|---|---|---|---|
| `US:Atlanta` | 美国亚特兰大 | 189 | 183 | 6 |
| `US:Dallas` | 美国达拉斯 | 116 | 115 | 1 |
| `US:Detroit` | 美国底特律 | 26 | 25 | 1 |
| `US:Virginia` | 美国弗吉尼亚 | 6 | 1 | 5 |
| `US:NewJersey` | 美国新泽西 | 5 | 1 | 4 |
| `US:Miami` | 美国迈阿密 | 5 | 1 | 4 |
| `US:WashingtonDC` | 美国华盛顿特区 | 5 | 1 | 4 |
| `US:Denver` | 美国丹佛 | 4 | 1 | 3 |
| `US:Seattle` | 美国西雅图 | 4 | 2 | 2 |
| `US:Chicago` | 美国芝加哥 | 3 | 1 | 2 |
| `US:SantaClara` | 美国圣克拉拉 | 3 | 1 | 2 |
| `US:Milwaukee` | 美国密尔沃基 | 3 | 0 | 3 |
| `US:Phoenix` | 美国凤凰城 | 2 | 1 | 1 |
| `US:Houston` | 美国休斯顿 | 2 | 1 | 1 |
| `US:Philadelphia` | 美国费城 | 2 | 1 | 1 |
| `US:Boston` | 美国波士顿 | 2 | 1 | 1 |
| `US:SanJose` | 美国圣何塞 | 2 | 0 | 2 |
| `US:NewYork` | 美国纽约 | 2 | 1 | 1 |
| `US:LosAngeles` | 美国洛杉矶 | 2 | 1 | 1 |
| `US:Sacramento` | 美国萨克拉门托 | 1 | 0 | 1 |
| `US:StLouis` | 美国圣路易斯 | 1 | 1 | 0 |
| `US:Charlotte` | 美国夏洛特 | 1 | 0 | 1 |
| `US:Tampa` | 美国坦帕 | 1 | 0 | 1 |
| `US:Buffalo` | 美国布法罗 | 1 | 0 | 1 |
| `US:KansasCity` | 美国堪萨斯城 | 1 | 1 | 0 |
| `US:Portland` | 美国波特兰 | 1 | 1 | 0 |
| `US:LasVegas` | 美国拉斯维加斯 | 1 | 1 | 0 |
| `US:SanFrancisco` | 美国旧金山 | 1 | 0 | 1 |
| `US:Columbus` | 美国哥伦布 | 1 | 0 | 1 |
| `US:Minneapolis` | 美国明尼阿波利斯 | 1 | 0 | 1 |
| `US:Redding` | 美国雷丁 | 1 | 0 | 1 |
| `US:SaltLakeCity` | 美国盐湖城 | 1 | 0 | 1 |
| `US:McAllen` | 美国麦卡伦 | 1 | 0 | 1 |
| `US:Arizona` | 美国亚利桑那 | 1 | 0 | 1 |
| `US:Mcallen` | 美国麦卡伦 | 1 | 0 | 1 |
| `US:Lynwood` | 美国林伍德 | 1 | 0 | 1 |
| `US:Ashburn` | 美国阿什本 | 1 | 1 | 0 |
| `US:Peoria` | 美国皮奥里亚 | 1 | 0 | 1 |
| `US:Mesa` | 美国梅萨 | 1 | 0 | 1 |
| `US:SandySprings` | 美国桑迪斯普林斯 | 1 | 1 | 0 |
| `US:Gilbert` | 美国吉尔伯特 | 1 | 0 | 1 |
| `US:USA` | 美国美国（通用） | 1 | 1 | 0 |
| `US:Arcadia` | 美国阿卡迪亚 | 1 | 0 | 1 |
| `US:Downey` | 美国唐尼 | 1 | 0 | 1 |
| `US:Augusta` | 美国奥古斯塔 | 1 | 0 | 1 |

### 美国全部地区代码（按城市分组，可直接粘贴）

**US:Arcadia（美国阿卡迪亚，1 个）**

```text
US:Arcadia
```

**US:Arizona（美国亚利桑那，1 个）**

```text
US:Arizona
```

**US:Ashburn（美国阿什本，1 个）**

```text
US:Ashburn
```

**US:Atlanta（美国亚特兰大，189 个）**

```text
US:Atlanta,US:Atlanta1,US:Atlanta10,US:Atlanta100,US:Atlanta101,US:Atlanta102,US:Atlanta103,US:Atlanta104,US:Atlanta105,US:Atlanta106,US:Atlanta107,US:Atlanta108,US:Atlanta109,US:Atlanta11,US:Atlanta110,US:Atlanta111,US:Atlanta112,US:Atlanta113,US:Atlanta114,US:Atlanta115,US:Atlanta116,US:Atlanta117,US:Atlanta118,US:Atlanta119,US:Atlanta12,US:Atlanta120,US:Atlanta121,US:Atlanta122,US:Atlanta123,US:Atlanta124,US:Atlanta125,US:Atlanta126,US:Atlanta127,US:Atlanta128,US:Atlanta129,US:Atlanta13,US:Atlanta130,US:Atlanta131,US:Atlanta132,US:Atlanta133,US:Atlanta134,US:Atlanta135,US:Atlanta136,US:Atlanta137,US:Atlanta138,US:Atlanta139,US:Atlanta14,US:Atlanta140,US:Atlanta141,US:Atlanta142,US:Atlanta143,US:Atlanta15,US:Atlanta154,US:Atlanta156,US:Atlanta157,US:Atlanta158,US:Atlanta16,US:Atlanta164,US:Atlanta17,US:Atlanta179,US:Atlanta18,US:Atlanta180,US:Atlanta181,US:Atlanta182,US:Atlanta183,US:Atlanta184,US:Atlanta185,US:Atlanta186,US:Atlanta187,US:Atlanta19,US:Atlanta194,US:Atlanta2,US:Atlanta20,US:Atlanta200,US:Atlanta201,US:Atlanta202,US:Atlanta203,US:Atlanta204,US:Atlanta205,US:Atlanta206,US:Atlanta207,US:Atlanta208,US:Atlanta209,US:Atlanta21,US:Atlanta210,US:Atlanta211,US:Atlanta212,US:Atlanta213,US:Atlanta214,US:Atlanta215,US:Atlanta216,US:Atlanta217,US:Atlanta218,US:Atlanta219,US:Atlanta22,US:Atlanta220,US:Atlanta221,US:Atlanta222,US:Atlanta23,US:Atlanta233,US:Atlanta234,US:Atlanta235,US:Atlanta236,US:Atlanta237,US:Atlanta238,US:Atlanta239,US:Atlanta24,US:Atlanta240,US:Atlanta241,US:Atlanta242,US:Atlanta25,US:Atlanta26,US:Atlanta27,US:Atlanta28,US:Atlanta29,US:Atlanta3,US:Atlanta30,US:Atlanta31,US:Atlanta35,US:Atlanta36,US:Atlanta37,US:Atlanta38,US:Atlanta39,US:Atlanta4,US:Atlanta40,US:Atlanta41,US:Atlanta42,US:Atlanta43,US:Atlanta44,US:Atlanta45,US:Atlanta46,US:Atlanta47,US:Atlanta48,US:Atlanta49,US:Atlanta5,US:Atlanta50,US:Atlanta51,US:Atlanta52,US:Atlanta53,US:Atlanta54,US:Atlanta55,US:Atlanta56,US:Atlanta57,US:Atlanta58,US:Atlanta59,US:Atlanta6,US:Atlanta60,US:Atlanta61,US:Atlanta62,US:Atlanta63,US:Atlanta64,US:Atlanta65,US:Atlanta66,US:Atlanta67,US:Atlanta68,US:Atlanta69,US:Atlanta7,US:Atlanta70,US:Atlanta71,US:Atlanta72,US:Atlanta73,US:Atlanta74,US:Atlanta75,US:Atlanta76,US:Atlanta77,US:Atlanta78,US:Atlanta79,US:Atlanta8,US:Atlanta80,US:Atlanta81,US:Atlanta82,US:Atlanta83,US:Atlanta84,US:Atlanta85,US:Atlanta86,US:Atlanta87,US:Atlanta88,US:Atlanta89,US:Atlanta9,US:Atlanta90,US:Atlanta91,US:Atlanta92,US:Atlanta93,US:Atlanta94,US:Atlanta95,US:Atlanta96,US:Atlanta97,US:Atlanta98,US:Atlanta99
```

**US:Augusta（美国奥古斯塔，1 个）**

```text
US:Augusta
```

**US:Boston（美国波士顿，2 个）**

```text
US:Boston,US:Boston104
```

**US:Buffalo（美国布法罗，1 个）**

```text
US:Buffalo
```

**US:Charlotte（美国夏洛特，1 个）**

```text
US:Charlotte
```

**US:Chicago（美国芝加哥，3 个）**

```text
US:Chicago,US:Chicago197,US:Chicago310
```

**US:Columbus（美国哥伦布，1 个）**

```text
US:Columbus
```

**US:Dallas（美国达拉斯，116 个）**

```text
US:Dallas,US:Dallas100,US:Dallas101,US:Dallas102,US:Dallas103,US:Dallas104,US:Dallas105,US:Dallas106,US:Dallas107,US:Dallas108,US:Dallas109,US:Dallas110,US:Dallas111,US:Dallas112,US:Dallas113,US:Dallas114,US:Dallas115,US:Dallas116,US:Dallas117,US:Dallas118,US:Dallas119,US:Dallas12,US:Dallas120,US:Dallas121,US:Dallas122,US:Dallas13,US:Dallas133,US:Dallas14,US:Dallas16,US:Dallas17,US:Dallas18,US:Dallas19,US:Dallas20,US:Dallas201,US:Dallas202,US:Dallas203,US:Dallas204,US:Dallas205,US:Dallas206,US:Dallas207,US:Dallas208,US:Dallas209,US:Dallas21,US:Dallas210,US:Dallas22,US:Dallas23,US:Dallas24,US:Dallas25,US:Dallas26,US:Dallas27,US:Dallas28,US:Dallas29,US:Dallas30,US:Dallas31,US:Dallas32,US:Dallas33,US:Dallas34,US:Dallas39,US:Dallas40,US:Dallas41,US:Dallas43,US:Dallas44,US:Dallas45,US:Dallas46,US:Dallas47,US:Dallas48,US:Dallas49,US:Dallas50,US:Dallas51,US:Dallas52,US:Dallas53,US:Dallas54,US:Dallas55,US:Dallas56,US:Dallas57,US:Dallas58,US:Dallas59,US:Dallas60,US:Dallas61,US:Dallas62,US:Dallas63,US:Dallas64,US:Dallas65,US:Dallas66,US:Dallas67,US:Dallas68,US:Dallas69,US:Dallas70,US:Dallas71,US:Dallas72,US:Dallas73,US:Dallas74,US:Dallas75,US:Dallas76,US:Dallas77,US:Dallas78,US:Dallas79,US:Dallas80,US:Dallas81,US:Dallas82,US:Dallas84,US:Dallas85,US:Dallas86,US:Dallas87,US:Dallas88,US:Dallas89,US:Dallas90,US:Dallas91,US:Dallas92,US:Dallas93,US:Dallas94,US:Dallas95,US:Dallas96,US:Dallas97,US:Dallas98,US:Dallas99
```

**US:Denver（美国丹佛，4 个）**

```text
US:Denver,US:Denver101,US:Denver29,US:Denver42
```

**US:Detroit（美国底特律，26 个）**

```text
US:Detroit,US:Detroit1,US:Detroit10,US:Detroit11,US:Detroit12,US:Detroit13,US:Detroit14,US:Detroit15,US:Detroit16,US:Detroit17,US:Detroit18,US:Detroit19,US:Detroit20,US:Detroit21,US:Detroit22,US:Detroit23,US:Detroit25,US:Detroit26,US:Detroit27,US:Detroit28,US:Detroit29,US:Detroit30,US:Detroit31,US:Detroit7,US:Detroit8,US:Detroit9
```

**US:Downey（美国唐尼，1 个）**

```text
US:Downey
```

**US:Gilbert（美国吉尔伯特，1 个）**

```text
US:Gilbert
```

**US:Houston（美国休斯顿，2 个）**

```text
US:Houston,US:Houston101
```

**US:KansasCity（美国堪萨斯城，1 个）**

```text
US:KansasCity
```

**US:LasVegas（美国拉斯维加斯，1 个）**

```text
US:LasVegas
```

**US:LosAngeles（美国洛杉矶，2 个）**

```text
US:LosAngeles,US:LosAngeles33
```

**US:Lynwood（美国林伍德，1 个）**

```text
US:Lynwood
```

**US:McAllen（美国麦卡伦，1 个）**

```text
US:McAllen
```

**US:Mcallen（美国麦卡伦，1 个）**

```text
US:Mcallen101
```

**US:Mesa（美国梅萨，1 个）**

```text
US:Mesa
```

**US:Miami（美国迈阿密，5 个）**

```text
US:Miami,US:Miami41,US:Miami50,US:Miami51,US:Miami67
```

**US:Milwaukee（美国密尔沃基，3 个）**

```text
US:Milwaukee,US:Milwaukee1,US:Milwaukee2
```

**US:Minneapolis（美国明尼阿波利斯，1 个）**

```text
US:Minneapolis
```

**US:NewJersey（美国新泽西，5 个）**

```text
US:NewJersey,US:NewJersey44,US:NewJersey71,US:NewJersey76,US:NewJersey81
```

**US:NewYork（美国纽约，2 个）**

```text
US:NewYork,US:NewYork201
```

**US:Peoria（美国皮奥里亚，1 个）**

```text
US:Peoria
```

**US:Philadelphia（美国费城，2 个）**

```text
US:Philadelphia,US:Philadelphia1
```

**US:Phoenix（美国凤凰城，2 个）**

```text
US:Phoenix,US:Phoenix101
```

**US:Portland（美国波特兰，1 个）**

```text
US:Portland
```

**US:Redding（美国雷丁，1 个）**

```text
US:Redding
```

**US:Sacramento（美国萨克拉门托，1 个）**

```text
US:Sacramento
```

**US:SaltLakeCity（美国盐湖城，1 个）**

```text
US:SaltLakeCity
```

**US:SanFrancisco（美国旧金山，1 个）**

```text
US:SanFrancisco
```

**US:SanJose（美国圣何塞，2 个）**

```text
US:SanJose,US:SanJose101
```

**US:SandySprings（美国桑迪斯普林斯，1 个）**

```text
US:SandySprings
```

**US:SantaClara（美国圣克拉拉，3 个）**

```text
US:SantaClara,US:SantaClara105,US:SantaClara28
```

**US:Seattle（美国西雅图，4 个）**

```text
US:Seattle,US:Seattle103,US:Seattle11,US:Seattle32
```

**US:StLouis（美国圣路易斯，1 个）**

```text
US:StLouis
```

**US:Tampa（美国坦帕，1 个）**

```text
US:Tampa
```

**US:USA（美国美国（通用），1 个）**

```text
US:USA
```

**US:Virginia（美国弗吉尼亚，6 个）**

```text
US:Virginia,US:Virginia103,US:Virginia19,US:Virginia27,US:Virginia51,US:Virginia6
```

**US:WashingtonDC（美国华盛顿特区，5 个）**

```text
US:WashingtonDC,US:WashingtonDC101,US:WashingtonDC16,US:WashingtonDC54,US:WashingtonDC66
```

