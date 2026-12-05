### 分流规则

#### 命名规范

- `loon/manual/*.list`：手动维护的 Loon 规则。
- `loon/generated/*.list`：GitHub Action 自动合并生成的 Loon 规则。
- `rules/sources/*-source.txt`：自动合并任务使用的远程规则源列表。
- `.github/workflows/build-*.yml`：自动合并任务配置。

#### 文件约定

- `loon/manual/antigravity.list`：Google Antigravity 和相关 Google AI 服务。
- `loon/manual/eu.list`：欧洲线路相关规则。
- `loon/manual/proxy.list`：手动维护的通用代理规则。
- `loon/manual/hk.list`：使用 `HK` 策略的香港服务规则。
- `loon/manual/dev-direct.list`：Azure DevOps、Microsoft 服务和 Cloudflare Tunnel 的可选直连规则。
- `loon/manual/direct.list`：从 Loon 本地配置迁入的常用国内域名、局域网 IPv4 和大陆 IP 直连规则。
- `loon/generated/ai-proxy.list`：AI 自动合并任务输出的代理规则。
- `loon/generated/mc-proxy.list`：MC 自动合并任务输出的代理规则。

#### Loon 手动规则订阅

手动 `.list` 文件记录匹配条件和 `no-resolve` 等规则选项。Loon 在主配置的 `[Remote Rule]` 中通过 `policy` 指定策略。已有订阅可以按原地址更新，按需添加其余条目。

```ini
https://raw.githubusercontent.com/hk-js/shuntingRule/main/loon/manual/hk.list, policy=HK, tag=McManualHK, enabled=true
https://raw.githubusercontent.com/hk-js/shuntingRule/main/loon/manual/antigravity.list, policy=AI, tag=Antigravity, enabled=true
https://raw.githubusercontent.com/hk-js/shuntingRule/main/loon/manual/eu.list, policy=EU, tag=MyEU, enabled=true
https://raw.githubusercontent.com/hk-js/shuntingRule/main/loon/manual/mc.list, policy=Available, tag=McManualProxy, enabled=true
https://raw.githubusercontent.com/hk-js/shuntingRule/main/loon/manual/dev-direct.list, policy=DIRECT, tag=McDevDirect, enabled=false
https://raw.githubusercontent.com/hk-js/shuntingRule/main/loon/manual/direct.list, policy=DIRECT, tag=ManualDirect, enabled=true
```

切换到 `ManualDirect` 时，确认订阅已加载后，再移除 `[Rule]` 中对应的直连条目。Loon 优先匹配本地规则，再匹配插件和订阅规则。如果某条直连规则需要优先于插件命中，请继续放在 `[Rule]` 中。
