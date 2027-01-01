# 2026-09 release notes

Only tags that match `config/tag-rules.csv` are included.
Release notes come from GitHub/GitLab Releases and fall back to annotated tag messages.
Optional DeepSeek upgrade checks are advisory; verify against the release notes before upgrading.

## injective-core

- Mirror repository: `injective-core`
- Platform: `github`
- Upstream: `InjectiveFoundation/injective-core`

### v1.21.1-pq-frontier-1798712726

- Tag date: 2026-09-15T02:22:32+08:00
- Commit: `0000000000007db3f24def71647f401c32d64605`
- Tag: https://github.com/InjectiveFoundation/injective-core/tree/v1.21.1-pq-frontier-1798712726
- Release name: v1.21.1-pq-frontier
- Release: https://github.com/InjectiveFoundation/injective-core/releases/tag/v1.21.1-pq-frontier-1798712726
- Release published: 2026-12-31T18:40:45+08:00
- Notes source: github_release
- Upgrade check: **no** — 仅为测试网 Frontier 沙盒发布，非主网共识或安全修复，运维节点无需升级。

# Injective PQC Frontier Sandbox Release 🥷

Announcement:
[Injective Launches Frontier: Post-Quantum Finance Goes Live on Testnet](https://injective.com/blog/injective-launches-frontier-post-quantum-finance-goes-live-on-testnet)

See the documentation:
[Sending a Post-Quantum Transaction on Injective Frontier](https://blog.injective.dev/sending-a-post-quantum-transaction-on-injective-frontier/)

### Versions

| Binary    | Version | Code Commit|
| -------- | ------- |------- |
| injectived  | v1.21.1-pq-frontier   |`b8a4d70`|
| peggo  | v1.21.1-pq-frontier |`b8a4d70`|

`Go version 1.27.4`

Verify you're using the correct version by running the below commands:

```bash
injectived version
peggo version
```

```bash
docker run -it --rm injectivelabs/injective-core:v1.21.1-pq-frontier injectived version
docker run -it --rm injectivelabs/injective-core:v1.21.1-pq-frontier peggo version
```

Results:

```
[A] injectived
Version v1.21.1-pq-frontier (b8a4d70)
Compiled at 20261231-1029 using Go go1.27.4 (amd64)

[B] peggo
Version v1.21.1-pq-frontier (b8a4d70)
Compiled at 20261231-1038 using Go go1.27.4 (amd64)
```

### 🐳 Docker

Docker image have support for both `amd64` and `arm64` architectures.

| Image    | Description |
| -------- | ------- |
| injectivelabs/injective-core:v1.21.1-pq-frontier | Debian image |

### 🕊️ Download Binaries

```bash
wget https://github.com/InjectiveFoundation/injective-core/releases/download/v1.21.1-pq-frontier-1798712726/linux-amd64.zip
unzip linux-amd64.zip
sudo mv injectived peggo /usr/bin
sudo mv libwasmvm.x86_64.so /usr/lib
sudo ldconfig
```

### 🔀 Hermes (IBC relayer) Release

Hermes `v1.13.3-pq-inj` relays between Frontier, whose validators sign with both Ed25519 and ML-DSA-65 keys, and other IBC chains. Relayers that already run a regular Hermes build do not have to upgrade to connect to Frontier.

| Binary    | Version | Code Commit|
| -------- | ------- |------- |
| hermes  | v1.13.3-pq-inj |[`f8b0271`](https://github.com/InjectiveLabs/hermes/tree/v1.13.3-pq-inj)|

#### Docker image

| Image    | Description |
| -------- | ------- |
| injectivelabs/hermes:v1.13.3-pq-inj | Ubuntu 24.04 image, `amd64` and `arm64` |

```bash
docker run --rm injectivelabs/hermes:v1.13.3-pq-inj version
# hermes 1.13.3-pq-inj+f8b0271
```

| Container spec | Value |
| -------- | ------- |
| Entrypoint | `/usr/bin/hermes`, pass the Hermes command as arguments (`start`, `keys add`, …) |
| User | `hermes`, uid/gid `2000` |
| Volume | `/home/hermes/.hermes` holds the relayer keys, keep it on a persistent volume |
| Config | `/home/hermes/.hermes/config.toml` |
| Ports | `3000` REST API, `3001` Prometheus metrics |
| Resources | 1 CPU and 1 GB of memory is more than enough for a few channels (one channel used under 1% CPU and about 20 MB in our test) |

#### Binaries

| Platform | Archive | SHA-256 |
| -------- | ------- | ------- |
| Linux x86_64 (glibc 2.38+, for example Ubuntu 24.04) | [hermes-v1.13.3-pq-inj-x86_64-unknown-linux-gnu.zip](https://github.com/InjectiveFoundation/injective-core/releases/download/v1.21.1-pq-frontier-1798712726/hermes-v1.13.3-pq-inj-x86_64-unknown-linux-gnu.zip) | `f9dc5fbd1939e25a2430395b2f9ca3df43cb0bd3b7c9abf2c4c752298ce27a05` |
| Linux arm64 (glibc 2.34+) | [hermes-v1.13.3-pq-inj-aarch64-unknown-linux-gnu.zip](https://github.com/InjectiveFoundation/injective-core/releases/download/v1.21.1-pq-frontier-1798712726/hermes-v1.13.3-pq-inj-aarch64-unknown-linux-gnu.zip) | `7ea036554d23abdcae8f0ba63ef1e6327660203f16baf5a80a210be6fe044bd9` |

macOS builds are in the [Hermes release](https://github.com/InjectiveLabs/hermes/releases/tag/v1.13.3-pq-inj).

```bash
wget https://github.com/InjectiveFoundation/injective-core/releases/download/v1.21.1-pq-frontier-1798712726/hermes-v1.13.3-pq-inj-$(uname -m)-unknown-linux-gnu.zip
unzip hermes-v1.13.3-pq-inj-$(uname -m)-unknown-linux-gnu.zip
sudo mv hermes /usr/bin
hermes version
```

#### Run a relayer

**1.** Save this as `config.toml`. The `frontier-1` part is ready to use; replace the `counterparty-1` part with the chain you want to connect.

<details>
<summary>config.toml</summary>

```toml
[global]
log_level = 'info'

[mode.clients]
enabled = true
refresh = true
misbehaviour = true

[mode.connections]
enabled = false

[mode.channels]
enabled = false

[mode.packets]
enabled = true
clear_interval = 100
clear_on_start = true
tx_confirmation = false

[rest]
enabled = true
host = '0.0.0.0'
port = 3000

[telemetry]
enabled = true
host = '0.0.0.0'
port = 3001

[[chains]]
id = 'frontier-1'
type = 'CosmosSdk'
rpc_addr = 'https://tm.frontier.injective.dev'
grpc_addr = 'https://grpc.frontier.injective.dev'
event_source = { mode = 'pull', interval = '1s' }
rpc_timeout = '30s'
trusted_node = false
account_prefix = 'inj'
key_name = 'relayer'
address_type = { derivation = 'ethermint', proto_type = { pk_type = '/injective.crypto.v1beta1.ethsecp256k1.PubKey' } }
store_prefix = 'ibc'
default_gas = 500000
max_gas = 10000000
gas_price = { price = 500000000, denom = 'inj' }
gas_multiplier = 1.5
max_msg_num = 30
max_tx_size = 2097152
clock_drift = '20s'
max_block_time = '30s'
trusting_period = '14days'
trust_threshold = '2/3'

# The chain you connect to Frontier. Replace every value with your chain's.
[[chains]]
id = 'counterparty-1'
type = 'CosmosSdk'
rpc_addr = 'https://rpc.counterparty.example'
grpc_addr = 'https://grpc.counterparty.example'
event_source = { mode = 'pull', interval = '1s' }
rpc_timeout = '30s'
trusted_node = false
account_prefix = 'cosmos'
key_name = 'relayer'
address_type = { derivation = 'cosmos' }
store_prefix = 'ibc'
default_gas = 500000
max_gas = 10000000
gas_price = { price = 0.025, denom = 'uatom' }
gas_multiplier = 1.5
max_msg_num = 30
max_tx_size = 2097152
clock_drift = '20s'
max_block_time = '30s'
trusting_period = '14days'
trust_threshold = '2/3'
```

</details>

**2.** Save this as `compose.yaml` in the same folder.

<details>
<summary>compose.yaml</summary>

```yaml
services:
  hermes:
    image: injectivelabs/hermes:v1.13.3-pq-inj
    command: start
    restart: unless-stopped
    volumes:
      - hermes-home:/home/hermes/.hermes
      - ./config.toml:/home/hermes/.hermes/config.toml:ro
    ports:
      - "127.0.0.1:3000:3000" # REST API
      - "127.0.0.1:3001:3001" # Prometheus metrics
    healthcheck:
      test: ["CMD", "bash", "-c", "</dev/tcp/127.0.0.1/3000"]
      interval: 30s
      timeout: 5s
      start_period: 60s
    cpus: 1
    mem_limit: 1g

volumes:
  hermes-home:
```

</details>

**3.** Import the relayer keys. Each file holds the seed phrase of an account used only for relaying; delete the files afterwards. Relayer accounts use regular (secp256k1) keys.

```bash
docker compose run --rm -T hermes keys add --chain frontier-1 --key-name relayer \
  --hd-path "m/44'/60'/0'/0/0" --mnemonic-file /dev/stdin < frontier.mnemonic
docker compose run --rm -T hermes keys add --chain counterparty-1 --key-name relayer \
  --mnemonic-file /dev/stdin < counterparty.mnemonic
```

**4.** Fund both accounts. For Frontier, use the [faucet](https://faucet.frontier.injective.dev) with the `inj1…` address printed in step 3.

**5.** Check the connection to both chains, then create a transfer channel. The last lines of the output show the new channel IDs.

```bash
docker compose run --rm hermes health-check
docker compose run --rm hermes create channel --a-chain frontier-1 --b-chain counterparty-1 \
  --a-port transfer --b-port transfer --new-client-connection --yes
```

**6.** Start relaying.

```bash
docker compose up -d
docker compose logs -f hermes
```

Running the binary instead of Docker: put the config in `~/.hermes/config.toml`, use the same commands without `docker compose run --rm`, and start with `hermes start`.

If the other chain runs ibc-go v10, Hermes logs `misbehaviour checking is being disabled … could not extract header`. This does not affect transfers.

Frontier resets daily. After a reset, fund the relayer again and create a new channel (steps 4 and 5), then restart Hermes.

---
