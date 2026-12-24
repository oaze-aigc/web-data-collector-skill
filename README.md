# 全网数据采集 Skill（Web Data Collector）

[![GitHub stars](https://img.shields.io/github/stars/oaze-aigc/web-data-collector-skill?style=social)](https://github.com/oaze-aigc/web-data-collector-skill/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

合规采集公开网页数据：字段设计、选抓取方式、限速与 robots 合规、结构化导出、增量监控。

> 触发词：**「帮我采集数据」**。面向所有 Muse 用户的通用版 skill，不绑定任何个人账号场景。

## 安装

把本仓库链接发给你的 Muse，说：「学一下这个 skill，装到 custom-skills/web_data_collector/ 里」。

或者手动：

```bash
git clone https://github.com/oaze-aigc/web-data-collector-skill.git
cp -r web-data-collector-skill ~/workspace/custom-skills/web_data_collector
```

## 怎么用

说一句「帮我采集数据，把 XX 网站的商品价格整理成表」，Muse 先定字段和合规边界，再试跑校验、正式采集导出。

完整流程、边界、依赖与成本说明见 [SKILL.md](SKILL.md)；使用示例见 [examples/usage.md](examples/usage.md)。

## 边界（摘要）

- 本 skill 是原创方法论/工作流，不承诺效果或收益；依赖、付费、登录态等限制在 SKILL.md 里如实写明，开工前先讲清。
- 涉及第三方工具/服务时，以其官方文档和授权条款为准。

## 致谢

灵感来自开源爬虫框架 Scrapling（BSD-3-Clause，https://github.com/D4Vinci/Scrapling）；本仓库为原创工作流，不含其代码。

作者 [@oaze-aigc](https://github.com/oaze-aigc) 的其他开源 skill 见其 GitHub 主页。

## License

MIT

## 相关 Skill

> ⭐ 旗舰 Skill：[微信公众号全链路托管](https://github.com/oaze-aigc/wechat-official-account-ops-skill)（67 Star）——选题、写稿、配图、排版、定时草稿，发表前管理员扫码确认。
