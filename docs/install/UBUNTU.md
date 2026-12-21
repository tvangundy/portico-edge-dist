# Install PME Edge on Ubuntu

Customer guide for Ubuntu 24.04 LTS (and similar Debian-based hosts). No Windsor or Task required.

Everything lives under one **home directory** (`EDGE_HOME`):

```text
~/PorticoEdge/
  bin/edge     the application
  data/        agent state, WireGuard, logs
```

## 1. Prerequisites

```bash
sudo apt update
sudo apt install -y wireguard wireguard-tools dnsmasq nftables iptables curl
```

Kernel WireGuard is used on Linux. Identify your LAN NIC (often `eth0`, `enp*`, or `wlp*`):

```bash
ip -br link
```

You will pass that name to `edge install --lan-interface`.

## 2. Create your Edge home

Expand `$HOME` **before** any `sudo` (sudo may change home):

```bash
export EDGE_HOME="${HOME}/PorticoEdge"
mkdir -p "${EDGE_HOME}/bin" "${EDGE_HOME}/data"
```

## 3. Get the binary into `bin/`

**Option A — helper script**

```bash
curl -fsSL -o /tmp/install-edge.sh \
  https://web.porticoworks.dev/install.sh
chmod +x /tmp/install-edge.sh
/tmp/install-edge.sh -o "${EDGE_HOME}/bin"
```

**Option B — curl the binary asset**

On the GitHub release, use an **`edge_*_linux_amd64.tar.gz`** (or `linux_arm64`) link under **Assets**. Do **not** use **Source code** zip/tar.gz.

```bash
curl -fsSL -o /tmp/edge.tgz "PASTE_ASSET_URL"
rm -rf /tmp/portico-edge-extract
mkdir -p /tmp/portico-edge-extract "${EDGE_HOME}/bin"
tar -xzf /tmp/edge.tgz -C /tmp/portico-edge-extract
cp /tmp/portico-edge-extract/edge "${EDGE_HOME}/bin/edge"
chmod +x "${EDGE_HOME}/bin/edge"
```

## 4. Always-on — `edge install`

Installs packages if needed, writes `/etc/default/edge` with `EDGE_DATA_DIR=$EDGE_HOME/data`, places/keeps the binary at `$EDGE_HOME/bin/edge`, and enables a systemd unit with `CAP_NET_ADMIN`:

```bash
sudo "${EDGE_HOME}/bin/edge" install --prefix "${EDGE_HOME}" --add-to-path --port next
"${EDGE_HOME}/bin/edge" doctor
```

Install detects the LAN NIC and subnet from this host, then prints the LAN IP and `Share this agent: <ip>/32`. Override with `--lan-interface` / `--lan-subnet` on a multi-homed machine. Optional flags: `--dry-run`, `--add-to-path` (symlink `/usr/local/bin/edge`), `--port 9191` or `--port next` (first free TCP port from 9191), `--name NAME` (multi-Home: `edge-NAME.service` + `/etc/default/edge-NAME`; prefer `task edge:new -- --target prefix` for fleet), `--no-split-dns`, `--pme-server-url URL`, `--listen-addr 0.0.0.0:9191`.

### Multiple agents on one host

Omit `--name` for the household singleton (`edge.service`). For N agents with distinct ports, use the fleet factory (`--target prefix` or `--target systemd`) — see [FLEET.md](../runbooks/edge/FLEET.md).

Open `http://<host-ip>:9191` (printed at the end of install).

```bash
sudo "${EDGE_HOME}/bin/edge" uninstall --prefix "${EDGE_HOME}"
```

Optional:

```bash
sudo "${EDGE_HOME}/bin/edge" uninstall --purge --prefix "${EDGE_HOME}"
```

## 5. Foreground (optional)

Without systemd (debug / temporary):

```bash
export EDGE_DATA_DIR="${EDGE_HOME}/data"
export PME_RELAY_ENABLED=true
export VPN_LAN_INTERFACE=eth0
"${EDGE_HOME}/bin/edge" run
```

Change to your NIC.

## 6. Register

Open **http://127.0.0.1:9191/host** (agent console) or **http://127.0.0.1:9191/** (ShareAList):

1. Set **PME Server URL** to `https://api.porticoworks.dev`
2. Sign in with your PME account
3. Tap **Register with PME Server**
4. Confirm relay connected when entitled
5. Create an invite under **Invitations**

Several agents on one host: install `packaging/systemd/edge@.service` and use `/etc/default/edge-<name>` with `systemctl enable --now edge@garage`. Homelab Incus: [INCUS.md](./INCUS.md).

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `Operation not permitted` creating WG iface | Use `sudo … install --prefix` so the unit has `CAP_NET_ADMIN` |
| Wrong LAN / no NAT | Set `--lan-interface` / `VPN_LAN_INTERFACE` to the NIC that reaches your router; set `--lan-subnet` / `VPN_LAN_SUBNET` to the agent LAN CIDR |
| `dnsmasq` / port 53 busy | Stop conflicting resolvers; check `ss -ulnp \| grep :53` |
| Relay disconnected | `PME_RELAY_ENABLED=true` in `/etc/default/edge`; trial or Mesh Pro on account |
| `--prefix` rejected | Use an absolute path; `export EDGE_HOME="$HOME/PorticoEdge"` before `sudo` |

More: website `/troubleshooting/#install`.
