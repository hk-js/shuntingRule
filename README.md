### 分流规则

#### 命名规范

- `loon/manual/*.list`：手动维护的 Loon 规则。
- `loon/generated/*.list`：GitHub Action 自动合并生成的 Loon 规则。
- `rules/sources/*-source.txt`：自动合并任务使用的远程规则源列表。
- `.github/workflows/build-*.yml`：自动合并任务配置。

#### 文件约定

- `loon/manual/ai.list`：手动维护的 AI 规则。
- `loon/manual/mc.list`：手动维护的 MC 规则。
- `loon/manual/dev-direct.list`：手动维护的直连规则。
- `loon/manual/direct.list`：从 Loon 本地配置迁入的常用国内域名、局域网 IPv4 和大陆 IP 直连规则。
- `loon/generated/ai-proxy.list`：AI 自动合并任务输出的代理规则。
- `loon/generated/mc-proxy.list`：MC 自动合并任务输出的代理规则。

#### Loon 手动直连订阅

规则发布后，在 Loon 的 `[Remote Rule]` 中添加：

```ini
https://raw.githubusercontent.com/hk-js/shuntingRule/main/loon/manual/direct.list, policy=DIRECT, tag=ManualDirect, enabled=true
```

确认订阅已加载后，再移除 `[Rule]` 中对应的直连条目。Loon 优先匹配本地规则，再匹配插件和订阅规则。如果某条直连规则需要优先于插件命中，请继续放在 `[Rule]` 中。
