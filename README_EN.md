# Clash Rule Scripts

> Clash config preprocessing scripts — inject DNS, routing rules and proxy groups so fake-ip mode works flawlessly with Steam downloads and more.

[![desktop-v1.6.1](https://img.shields.io/badge/desktop-v1.6.1-236ad3?style=flat-square&logo=github)](https://github.com/mowangmowang/clash-rule-scripts/releases/tag/desktop-v1.6.1)
[![mobile-v1.6.1](https://img.shields.io/badge/mobile-v1.6.1-00b4d8?style=flat-square&logo=android)](https://github.com/mowangmowang/clash-rule-scripts/releases/tag/mobile-v1.6.1)
[![license](https://img.shields.io/github/license/mowangmowang/clash-rule-scripts?style=flat-square)](LICENSE)
[![platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android%20%7C%20iOS-555?style=flat-square)](.)

[🇨🇳 中文](README.md) · [🇬🇧 English](README_EN.md)

[🔄 Traffic Flow](#-traffic-flow) · [⭐ Star History](#-star-history)

---

## ✨ Highlights

- **Steam download direct-connect** — full speed even under fake-ip, unaffected by proxy tunnel UDP loss
- **All-in-one rule enhancement** — DNS injection, ad blocking, CN/overseas traffic split, Microsoft/Apple/Google routing
- **Bing follows Microsoft group** — bing.com / bing.net / bingusercontent.com search and content domains follow the `Microsoft Services` group, switchable as a whole between DIRECT and proxy
- **Adaptive regional grouping** — automatically detects proxy regions (HK/JP/US/SG/TW), non-mainstream nodes fall under `Others` for unified scheduling
- **OpenCode dedicated group** — independent policy control for the opencode AI coding agent's Zen gateway traffic
- **GitHub dedicated routing** — GitHub ecosystem (github.com / ghcr.io / npm / Copilot, etc.) gets its own group, upstream via `standardProxies`
- **Dedicated Telegram / Instagram / UHD / VK groups** — Telegram and Instagram split out from Social Media; uhdnow.com UHD streaming gets its own group; all VK ecosystem domains (social / video / VK Play) get dedicated routing
- **Bettbox visual toggles** — Bettbox (FlClash core) build with per-group switches; disabled groups are not generated and rules targeting them fall back along a chain
- **Desktop + mobile synced maintenance** — four scripts, one change set

## 🚀 Usage

> [!IMPORTANT]
> ⚠️ This script is intended to **override an airport-provided subscription config**; it is not recommended for overriding a hand-written config. The script runs `main(config)` after the subscription loads and returns the enhanced DNS / routing / proxy-group configuration. Custom rules survive subscription updates because they are injected at runtime, not written into the subscription YAML.

### 1. Pick a script

| Script | Client | Comments |
|--------|--------|----------|
| `Clash_script_v1.js` | Clash Verge Rev (Windows / macOS / Linux) | Chinese |
| `Clash_script_v1_en.js` | Clash Verge Rev (Windows / macOS / Linux) | English |
| `Clash_script_mobile.js` | Clash Meta for Android | Chinese |
| `ClashScript_ForBettbox.js` | Bettbox (FlClash core) / Clash Meta | English, with visual group toggles |

The desktop CN and EN builds are functionally identical — pick either. The Bettbox build additionally adds per-group panel toggles and a fallback chain; see [Proxy Group Structure](#proxy-group-structure).

### 2. Copy a link (or download the file)

**jsDelivr CDN (recommended, follows latest):**

```txt
https://fastly.jsdelivr.net/gh/mowangmowang/clash-rule-scripts@main/Clash_script_v1.js
https://fastly.jsdelivr.net/gh/mowangmowang/clash-rule-scripts@main/Clash_script_v1_en.js
https://fastly.jsdelivr.net/gh/mowangmowang/clash-rule-scripts@main/Clash_script_mobile.js
https://fastly.jsdelivr.net/gh/mowangmowang/clash-rule-scripts@main/ClashScript_ForBettbox.js
```

**Pin a version (replace `@main` with a tag such as `@desktop-v1.6.1` to opt out of auto-updates):**

```txt
https://fastly.jsdelivr.net/gh/mowangmowang/clash-rule-scripts@desktop-v1.6.1/Clash_script_v1.js
```

**GitHub raw link (fallback if the CDN is unavailable):**

```txt
https://raw.githubusercontent.com/mowangmowang/clash-rule-scripts/main/Clash_script_v1.js
```

> You can also download the `.js` file directly from the [releases page](https://github.com/mowangmowang/clash-rule-scripts/releases) and import it by local path.

### 3. Import into your client

**Clash Verge Rev (desktop):**

1. Profiles → New → type **Script**
2. Paste the script link above, or select a downloaded local `.js` file
3. Save, associate the script with your subscription profile, and reload

**Clash Meta for Android:**

1. Settings → Override → enable JavaScript override
2. Create a new override and paste the script link or code
3. Reload your config

**Stash:** These JavaScript files use the `main(config)` preprocessing interface and cannot be imported directly as Stash YAML `.stoverride` files. A Stash adapter is not provided.

**Bettbox (FlClash core):**

1. Config → Override Script, paste the `ClashScript_ForBettbox.js` link
2. After reload, enable groups via the `ruleOptionsEnable` toggles in the group panel
3. A disabled group is not generated; rules targeting it automatically fall back through the `serviceConfigs` chain (e.g. Telegram off -> Social Media -> Fallback; UHD off -> Foreign Media -> Fallback)

## 📦 File Overview

| File | Client | Comments | Desktop | Mobile |
|------|--------|----------|---------|--------|
| `Clash_script_v1.js` | Clash Verge Rev | Chinese | ✅ | — |
| `Clash_script_v1_en.js` | Clash Verge Rev | English | ✅ | — |
| `Clash_script_mobile.js` | Clash Meta for Android | Chinese | — | ✅ |
| `ClashScript_ForBettbox.js` | Bettbox (FlClash core) / Clash Meta | English | — | ✅ (visual toggles) |

Desktop CN and EN versions are **functionally identical**; any modification must be synced across both. `ClashScript_ForBettbox.js` extends the mobile build with per-group toggles and a fallback chain. File names `_v1` / `_mobile` are series code names and do not change with minor versions — versioning is tracked via [CHANGELOG.md](CHANGELOG.md) + git tags. Desktop and mobile are independent release lines.

## 📊 Proxy Group Structure

The panel displays groups in two sections — **Common** and **Uncommon** — separated by `Fallback`. This is visual clustering only; reference relationships are unchanged.
Common order: `Select Node` -> HK/JP/US -> Google Services -> GitHub -> Foreign Media -> UHD -> Social Media -> Telegram -> Instagram -> VK -> AI Overseas -> OpenCode -> Microsoft/Apple/Steam (desktop only) -> Fallback.
In the Bettbox build any group can be toggled off; the group is omitted and rules targeting it fall back through the chain defined in `serviceConfigs`.

### Common section (`Select Node` → `Fallback`)

| Group | Type | Description |
|-------|------|-------------|
| `Select Node` | select | Top-level manual entry, includes automation groups + all proxies (`include-all`) |
| `HK - 香港` / `JP - 日本` / `US - 美国` | select | Mainstream regions, auto-detected from proxy names via regex |
| `Google Services` | select | Google services, upstream via `standardProxies` |
| `GitHub` | select | GitHub services (github.com / ghcr.io / npm / Copilot), upstream via `standardProxies` (Bettbox: falls back to Fallback) |
| `Foreign Media` | select | Overseas streaming (YouTube / Netflix etc.), upstream via `standardProxies` |
| `UHD` | select | uhdnow.com UHD streaming, upstream via `standardProxies` (Bettbox: falls back to Foreign Media) |
| `Social Media` / `Telegram` / `Instagram` / `VK` | select | Social media plus split-out TG/IG/VK groups, upstream via `standardProxies`; VK group health-check vk.com (Bettbox: TG/IG/VK fall back to Social Media) |
| `AI Overseas` | select | ChatGPT / Gemini etc., health-check `chatgpt.com` |
| `OpenCode` | select | opencode CLI's own traffic (see below) |
| `Microsoft Services` / `Apple Services` / `Steam` | select | Platform services, default DIRECT or proxy per service; Bing domains follow the Microsoft group |
| `Fallback` | select | Catch-all group for unmatched traffic |

### Uncommon section (after `Fallback`)

| Group | Type | Description |
|-------|------|-------------|
| `Others` | select | Aggregates **all proxies** (`include-all`), covering non-mainstream regions (KR/DE/UK etc.) |
| `SG - 新加坡` / `TW - 台湾` | select | Non-mainstream regions, auto-detected via regex |
| `Latency Test` | url-test | Auto-selects the lowest-latency node |
| `Failover` | fallback | Automatically falls through on primary failure |
| `Load Balance (Hash)` / `Load Balance (Round Robin)` | load-balance | Consistent hashing / round-robin (both `hidden`) |
| `Ad Block` / `Global Block` | select | Block groups, default `REJECT` |

### Regional detection mechanism

The `regions` array defines region names and regex patterns, filtering `allProxies` **per region**:
- Match found → generates a `select` group; no match → skipped
- CJK keywords are matched without `\b` (JS `\b` does not fire on CJK); English/numeric alternatives keep `\b` to avoid substring false positives
- `regionalGroupNames` includes all region names (including SG/TW/Others), merged into `standardProxies` as optional upstreams for functional groups

### OpenCode group

Routes `opencode.ai` (Zen API gateway / OAuth login / session sharing / documentation site) and `anoma.ly` (parent-company domain, billing / help site).
Health-check target: `https://opencode.ai`.
**NOTE**: BYOK traffic going directly to third-party LLMs (`api.openai.com`, etc.) does **NOT** traverse this group; it remains governed by the existing `openai` rule-set, `proxy` list and `Fallback` group.

## ⚙️ Customisation

Open any JS file — the top section contains "constants". Edit and save to apply:

| Variable | What it controls | Common tweaks |
|----------|-----------------|---------------|
| `domesticNameservers` | Domestic DNS (CN domains) | Faster DoH, e.g. `https://1.12.12.12/dns-query` |
| `foreignNameservers` | Overseas DNS | Cloudflare / Google |
| `ENABLE_IPV6` | DNS IPv6 on desktop; both DNS and top-level IPv6 on mobile/Bettbox | Default `false`; adjust desktop top-level IPv6 in Settings → Clash Settings → IPv6 |
| `steamCDN` list | Steam CDN domains (direct-connect) | Add newly discovered CDNs |
| `proxyGroups` | Proxy group definitions | Rename / change selection strategy |
| `HEALTH_CHECK_INTERVAL / GROUP_TIERS` | Node health-check interval | Increase on mobile for battery |
| `Latency Test.tolerance` | Latency tolerance | 50 ms for cellular networks |
| `ruleOptionsEnable` (Bettbox) | Whether each group is enabled in the panel | Set `false` to disable; rules auto-fallback |
| `serviceConfigs` (Bettbox) | Fallback target when a group is disabled | Edit the `fallback` field to rewire the chain |

> After editing: sync all four scripts for functional changes + update CHANGELOG + commit + tag when appropriate.

## 🔍 FAQ

<details>
<summary>Common issues and troubleshooting</summary>

| Symptom | Cause | Check |
|---------|-------|-------|
| Steam download 0 bps | Incorrect nameserver-policy order | Ensure `steamCDN` entries precede `geosite:geolocation-!cn` |
| Steam download goes through proxy | Steam CDN in fake-ip-filter | Review the `fake-ip-filter` list |
| Domestic sites resolve to foreign IPs | Domestic DNS unreachable | Test `domesticNameservers` DoH endpoints |
| Mobile node latency spikes | Tolerance too tight | Set `Latency Test.tolerance` to 50+ ms |
| Log error `main is not defined` | JS preprocessing not enabled | Enable Script in profile settings |
| Warning that an `ipv6` write was discarded | Clash Verge owns top-level IPv6 | Use the corrected desktop script and change the Clash Settings switch; DNS override has a separate IPv6 setting, so inspect final configuration |
| Clash Verge syntax error | Syntax or client interface incompatibility | Inspect the error; CRLF is valid JavaScript, while this repo standardizes LF |
| A group is missing from the Bettbox panel | Its toggle is off | Check `ruleOptionsEnable` and ensure the entry is `true` |
| Rules error / dangling after disabling a group | Fallback chain unset | Ensure `serviceConfigs` has a `fallback` pointing to an always-enabled group |

</details>

## 🔄 Traffic Flow

Follow the solid arrows from top to bottom. For a desktop Steam download from `steampipe.akamaized.net`, the fake IP branch leads to domestic DNS and a direct connection to the CDN. The dotted arrow marks mobile routing differences and Bettbox's fallback when it generates the config.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 22
    rankSpacing: 32
    padding: 9
---
flowchart TD
    app([App requests a domain]) --> filter{"DNS query matches<br/>fake-ip-filter?"}
    filter -->|Match| real["Domestic or overseas DoH<br/>Returns a real IP"]
    filter -->|No match| fake["Returns a fake IP<br/>e.g. 198.18.x.x"]

    real -->|Sniff hostname if available| rules{"Check rules in order<br/>First match wins"}
    fake -->|Recover domain from mapping| rules
    variants["Mobile and Bettbox<br/>Steam CDN uses general rules<br/><br/>Bettbox · config generation<br/>Rewrite disabled group targets<br/>Telegram → Social Media<br/>→ Fallback"] -.-> rules

    rules -->|Direct rule| direct["DIRECT<br/>Domestic traffic and<br/>desktop Steam CDN"]
    rules -->|Reject rule| reject["REJECT<br/>e.g. UDP for specific domains"]
    rules -->|Group rule or MATCH| target["Service and block rules → groups<br/>proxy → Select Node<br/>MATCH → Fallback"]

    direct --> lookup["Resolve the real IP as needed<br/>Desktop Steam CDN uses<br/>domestic DoH"]
    lookup --> directOut([Connect directly to the service or CDN])
    reject --> rejectOut([Reject the connection])
    target --> group["Use the group's selected policy<br/>DIRECT or REJECT if offered<br/>Block groups default to REJECT"]
    group -->|Node selected| proxyOut(["Connect via proxy node<br/>Manual, latency test,<br/>failover or load balancing"])

    classDef entry fill:#17365d,stroke:#5b82b2,color:#ffffff,stroke-width:2px;
    classDef dns fill:#eaf4ff,stroke:#6590c3,color:#142e4d;
    classDef decision fill:#fff2cb,stroke:#aa791e,color:#4e3207,stroke-width:2px;
    classDef config fill:#f2edf9,stroke:#9478b3,color:#3e2c54,stroke-dasharray:4 3;
    classDef directFlow fill:#e8f6ed,stroke:#50896a,color:#173e2a;
    classDef rejectFlow fill:#fcecef,stroke:#b96775,color:#5a2430;
    classDef proxyFlow fill:#eaf0fb,stroke:#6886bb,color:#23385e;
    class app entry;
    class filter,rules decision;
    class real,fake dns;
    class variants config;
    class direct,lookup,directOut directFlow;
    class reject,rejectOut rejectFlow;
    class target,group,proxyOut proxyFlow;
    linkStyle default stroke:#74869b,stroke-width:1.5px;
```

When resolving a real IP, `nameserver-policy` selects domestic or overseas DoH for matching domains. Other domains use the default DNS configuration. `Fallback` is the policy group used by the final `MATCH` rule.

## Commit Convention

| Prefix | Purpose |
|--------|---------|
| `feat:` | New rule or feature |
| `fix:` | Bug fix |
| `refactor:` | Refactoring (behaviour unchanged) |
| `perf:` | Performance improvement |
| `docs:` | Documentation only |
| `chore:` | Misc (init, config) |

## Credits

This project references the following third-party open-source resources:

- **Rule sets**: [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) · [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)
- **DNS**: [Alibaba DNS](https://www.alidns.com/) · [DNSPod (Tencent)](https://www.dnspod.cn/) · [Cloudflare](https://developers.cloudflare.com/1.1.1.1/) · [OpenDNS](https://www.opendns.com/) · [Mullvad DNS](https://mullvad.net/en/help/dns-over-https-and-dns-over-tls)
- **Icons**: [clash-verge-rev/clash-verge-rev.github.io](https://github.com/clash-verge-rev/clash-verge-rev.github.io) · [Koolson/Qure](https://github.com/Koolson/Qure)

---

## License

[MIT](./LICENSE)

## Verification and releases

Run `node --test`, `node tools/core-check.cjs`, and `node tools/provider-check.cjs`. Runtime scripts have no npm dependencies; the Node tools are for development and CI only.

Use a `fix/*` branch and PR to merge changes into main. The `required-ci` check must pass. After real client acceptance, manually dispatch `release.yml`. See the [release guide](docs/RELEASING.md) for the process and evidence format.

## ⭐ Star History

<a href="https://www.star-history.com/#mowangmowang/clash-rule-scripts&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=mowangmowang/clash-rule-scripts&amp;type=date&amp;theme=dark">
    <img src="https://api.star-history.com/svg?repos=mowangmowang/clash-rule-scripts&amp;type=date" alt="Cumulative GitHub stars for Clash Rule Scripts">
  </picture>
</a>
