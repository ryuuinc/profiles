# profiles

[![Build Status](https://github.com/ryuuinc/profiles/workflows/Update/badge.svg)](https://github.com/ryuuinc/profiles/actions)

## 介绍

每天 10 点自动更新用于 `Clash`、`Quantumult`、`Shadowrocket` 等软件的规则碎片和一些工具

## 在线地址（URL）

- **本地地址和路由器直连域名等**：
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/LocalAreaNetwork.list](https://raw.githubusercontent.com/ryuuinc/profiles/release/LocalAreaNetwork.list)
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/LocalAreaNetwork.yaml](https://raw.githubusercontent.com/ryuuinc/profiles/release/LocalAreaNetwork.yaml)
- **苹果公司的所有域名**：
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/Apple.list](https://raw.githubusercontent.com/ryuuinc/profiles/release/Apple.list)
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/Apple.yaml](https://raw.githubusercontent.com/ryuuinc/profiles/release/Apple.yaml)
- **中国媒体网址列表**：
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaMedia.list](https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaMedia.list)
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaMedia.yaml](https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaMedia.yaml)
- **国内常见域名、直连 CDN 等（很全，常用网址都有）**：
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaDomain.list](https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaDomain.list)
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaDomain.yaml](https://raw.githubusercontent.com/ryuuinc/profiles/release/ChinaDomain.yaml)
- **GFW 的全量列表**：
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/ProxyGFWlist.list](https://raw.githubusercontent.com/ryuuinc/profiles/release/ProxyGFWlist.list)
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/ProxyGFWlist.yaml](https://raw.githubusercontent.com/ryuuinc/profiles/release/ProxyGFWlist.yaml)
- **更加好用的 GeoIP**：
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/Country.mmdb](https://raw.githubusercontent.com/ryuuinc/profiles/release/Country.mmdb)
- **Quantumult X 资源解析器**：
  - [https://raw.githubusercontent.com/ryuuinc/profiles/release/resource-parser.js](https://raw.githubusercontent.com/ryuuinc/profiles/release/resource-parser.js)

## 部署

无需额外配置 `Actions secrets`。工作流使用 GitHub Actions 内置的 `GITHUB_TOKEN`，并通过 `permissions: contents: write` 授权发布 Release 和推送 `release` 分支。

如果后续新增了由 `release` 事件或 tag 推送触发的工作流，由于内置 `GITHUB_TOKEN` 不会触发新的工作流运行，届时再改用 Personal Access Token。

每周日 11:00（北京时间）会自动清理旧 Release，保留最新 14 个并删除对应 tag；单次最多删除 400 个，避免触发 API 频率限制。清理不会影响 `release` 分支上的最新文件。保留数量和单次删除上限可在 `cleanup.yaml` 中调整。

## 感谢

- [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR/tree/master)
- [KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX)
- [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)

## License

[MIT](./LICENSE)
