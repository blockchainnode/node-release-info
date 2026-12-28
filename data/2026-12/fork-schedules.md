# 2026-12 补充硬分叉发布说明

## optimism

- Mirror repository: `optimism`
- Platform: `github`
- Upstream: `ethereum-optimism/optimism`

### op-node/v1.21.0

- Tag date:
- Tag: https://github.com/ethereum-optimism/optimism/tree/op-node/v1.21.0
- Release: https://github.com/ethereum-optimism/optimism/releases/tag/op-node%2Fv1.21.0

- Lagoon（Upgrade 22）硬分叉计划于 2027-01-11 16:00:01 UTC 激活（北京时间次日 00:00:01），适用于 OP Mainnet、Unichain、Ink 和 Soneium。激活前需升级 op-node 和对应的执行客户端。官方公告标注待 Optimism Governance 批准，主网排期以最终治理结果为准：https://docs.optimism.io/notices/upgrade-22

### op-reth/v2.10.0

- Tag date:
- Tag: https://github.com/ethereum-optimism/optimism/tree/op-reth/v2.10.0
- Release: https://github.com/ethereum-optimism/optimism/releases/tag/op-reth%2Fv2.10.0
- Calendar type: hardfork
- Calendar dates: 2027-01-11
- Calendar status: Lagoon 排期 · 待治理批准
- Calendar reason: OP Stack 执行客户端参考版本。节点需配套升级 op-node，执行客户端版本以各网络公告为准。

- Lagoon 计划于 2027-01-11 16:00:01 UTC 激活，涉及 OP Mainnet、Unichain、Ink 和 Soneium。

### op-contracts/v10.0.0

- Tag date:
- Tag: https://github.com/ethereum-optimism/optimism/tree/op-contracts/v10.0.0
- Release: https://github.com/ethereum-optimism/optimism/releases/tag/op-contracts%2Fv10.0.0
- Calendar type: hardfork
- Calendar dates: 2027-01-11
- Calendar status: 关联 Lagoon 排期 · 合约版本
- Calendar reason: Upgrade 22 对应的 L1 合约版本。月历日期指 Lagoon 网络激活，合约升级和迁移日期在汇总中另列为 2026-12-14。

- Lagoon 计划于 2027-01-11 16:00:01 UTC 激活，主网排期以最终治理结果为准。

### op-supernode/v1.2.0

- Tag date:
- Tag: https://github.com/ethereum-optimism/optimism/tree/op-supernode/v1.2.0
- Release: https://github.com/ethereum-optimism/optimism/releases/tag/op-supernode%2Fv1.2.0
- Calendar type: hardfork
- Calendar dates: 2027-01-11
- Calendar status: 关联 Lagoon 排期 · 参考版本
- Calendar reason: 硬分叉汇总列出的 OP Supernode 参考版本。主网排期及各网络客户端要求以公告为准。

- Lagoon 计划于 2027-01-11 16:00:01 UTC 激活。

## story

- Mirror repository: `story`

### v1.9.0

- Tag date:
- Tag: https://github.com/piplabs/story/tree/v1.9.0
- Release: https://github.com/piplabs/story/releases/tag/v1.9.0
- Calendar type: hardfork
- Calendar dates: 2027-01-03
- Calendar height: 26488000
- Calendar status: 估算 · 约 19:00 UTC
- Calendar reason: Story Mainnet Frontinus 强制升级。先安装 v1.8.2，并以 Cosmovisor 升级名 frontinus 准备 v1.9.0。

- 发布说明确认激活高度 26488000。日期来自 2026-12-27 汇总中的链高与出块速度估算。

## rskj

- Mirror repository: `rskj`

### CARDAMOM-10.0.0

- Tag date:
- Tag: https://github.com/rsksmart/rskj/tree/CARDAMOM-10.0.0
- Release: https://github.com/rsksmart/rskj/releases/tag/CARDAMOM-10.0.0
- Calendar type: hardfork
- Calendar dates: 2027-01-14
- Calendar height: MainNet=9583600, TestNet=8479600
- Calendar status: 估算 · 主网约 16:40 UTC
- Calendar reason: Rootstock Cardamom 修改共识规则，旧节点须在对应网络的激活高度前升级。

- 日期来自 2026-12-27 汇总中的主网链高估算。测试网以区块 8479600 为准。

## bsc

- Mirror repository: `bsc`

### 版本待定

- Tag date:
- Release: https://docs.bnbchain.org/announce/hooke-bsc/
- Calendar type: hardfork
- Calendar status: 目标为 2027 年 1 月中下旬 · 待官方排期
- Calendar reason: BSC Mainnet Hooke 的精确激活时间和主网客户端版本待公告。

- v1.8.3 对应已于 2026-12-21 激活的 Chapel 测试网。主网版本待后续发布。

## cardano-node

- Mirror repository: `cardano-node`

### 版本待定

- Tag date:
- Release: https://github.com/IntersectMBO/cardano-node/releases
- Calendar type: hardfork
- Calendar status: 主网待排期
- Calendar reason: Cardano Mainnet Dijkstra 等待正式公告和主网版本推荐。

- 12.0.1 已用于 Preview 网络，Preview 计划于 2026-12-28 激活。

## chia-blockchain

- Mirror repository: `chia-blockchain`

### 3.0.0-b2

- Tag date:
- Tag: https://github.com/Chia-Network/chia-blockchain/tree/3.0.0-b2
- Release: https://github.com/Chia-Network/chia-blockchain/releases/tag/3.0.0-b2
- Calendar type: hardfork
- Calendar status: 主网待排期 · 测试网参考版本
- Calendar reason: Chia Mainnet Hard Fork 2 等待正式排期。3.0.0-b2 为预发布参考版本。

- testnet11 的配置高度为 5086000。主网仍使用未排期的占位值。

## dymension

- Mirror repository: `dymension`

### v4.0.4

- Tag date:
- Tag: https://github.com/dymensionxyz/dymension/tree/v4.0.4
- Release: https://github.com/dymensionxyz/dymension/releases/tag/v4.0.4
- Calendar type: security
- Calendar status: 激活高度待链上确认
- Calendar reason: 滚动安全升级。v4.0.3 节点在链上设置的激活高度后会停止跟链。

- 用 dymd q circuit disabled-list -o json 查看 /dymension.v404.activate/<HEIGHT> 条目。

## pearl

- Mirror repository: `pearl`

### v1.6.2

- Tag date:
- Tag: https://github.com/pearl-research-labs/pearl/tree/v1.6.2
- Release: https://github.com/pearl-research-labs/pearl/releases/tag/v1.6.2
- Calendar type: hardfork
- Calendar status: 主网待排期 · 参考版本
- Calendar reason: Pearl Mainnet FP8 等待正式切换公告。测试网采用各自的激活高度。

## zebra

- Mirror repository: `zebra`

### v8.0.x

- Tag date:
- Tag: https://github.com/ZcashFoundation/zebra/tree/v8.0.1
- Release: https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.1
- Calendar type: notice
- Calendar dates: 2027-01-12
- Calendar status: 估算 · 主网支持截止约 19:00 UTC
- Calendar reason: Zebra 8.0.0 和 8.0.1 在 Mainnet 高度 3777123 后停止支持。

- 高度 3752931 后开始告警，汇总估算约为 2027-01-05。

## prysm

- Mirror repository: `prysm`

### v7.5.0-rc.2

- Tag date:
- Tag: https://github.com/OffchainLabs/prysm/tree/v7.5.0-rc.2
- Release: https://eips.ethereum.org/EIPS/eip-8560
- Calendar type: hardfork
- Calendar dates: 2027-01-07
- Calendar status: EIP-8560 软分叉 · RC 配置参考
- Calendar reason: 主网在 epoch 501248 启用 EIP-8560。v7.5.0-rc.2 用于核对配置，生产部署以 Prysm 正式发行建议为准。

- 主网时间为 2027-01-07 06:27:35 UTC。该条目的日期对应 EIP-8560。

## nimbus-eth2

- Mirror repository: `nimbus-eth2`

### v26.12.0

- Tag date:
- Tag: https://github.com/status-im/nimbus-eth2/tree/v26.12.0
- Release: https://github.com/status-im/nimbus-eth2/releases/tag/v26.12.0
- Calendar type: hardfork
- Calendar status: Hoodi 参考版本 · 主网版本待核实
- Calendar reason: 发布说明明确排期的是 Hoodi 的 Glamsterdam。主网版本需依据 Nimbus 的主网公告确认。

## reth

- Mirror repository: `reth`

### v2.12.0

- Tag date:
- Tag: https://github.com/paradigmxyz/reth/tree/v2.12.0
- Release: https://github.com/paradigmxyz/reth/releases/tag/v2.12.0
- Calendar type: hardfork
- Calendar status: Hoodi 参考版本 · 主网版本待核实
- Calendar reason: 该版本发布说明列出 Hoodi 的 Amsterdam，时间为 2026-12-15 19:12:24 UTC。主网版本需依据 Reth 的主网公告确认。

## erigon

- Mirror repository: `erigon`

### v3.9.0

- Tag date:
- Tag: https://github.com/erigontech/erigon/tree/v3.9.0
- Calendar type: hardfork
- Calendar status: 主网适用版本待核实
- Calendar reason: 硬分叉汇总将其列为参考 Tag，现有本地资料缺少该版本的 Ethereum 主网激活配置依据。
