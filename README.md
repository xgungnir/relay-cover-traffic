# Relay Cover Traffic

Scheduled iperf3 cover traffic for Debian 12+. Does not manage proxy services or tc.

## Install

Run from the repository root. Keep the deployment directory after installation.

```bash
role=receiver # Use relay for the sender
cp config/$role.env.example config/$role.env
nano config/$role.env
sudo bash $role/install.sh
```

Configure receiver source whitelists and port (default: 11222). Firewall backend detection is automatic; mixed backends block installation or refresh.

Configure the sender interface and targets. Defaults: 512 Kbit/s and 400–800 seconds per hour, shared across targets sent serially.

## Manage

```bash
sudo bash $role/status.sh
sudo bash relay/apply-env.sh # Apply sender config changes
sudo bash $role/uninstall.sh
```

Rerun receiver installation after changing its config. Add `--purge` when uninstalling to remove runtime config.

### Migrate a receiver to nftables

From the receiver's deployment directory, run:

```bash
sudo bash receiver/setup-firewall.sh --check
sudo bash receiver/setup-firewall.sh --migrate-to nftables
sudo systemctl start relay-cover-receiver-firewall-refresh.service
sudo systemctl start relay-cover-receiver-v4.service  # If installed and inactive
```

`--check` displays the recorded backend and the other firewall rules it detected.
Move any host-wide legacy firewall or NAT rules to nftables first. If
`/etc/iptables/rules.v4` or `rules.v6` contains saved receiver chains, remove those
saved rules before migrating so they cannot return at boot.

The migration installs the nftables whitelist from `config/receiver.env`, removes
the receiver's legacy IPv4 and IPv6 chains, and records the new backend. It can be
rerun and rolls back project rules if the switch fails. Verify that an allowed
sender can reach the configured port. If the host has a separate default-deny
policy, allow the receiver traffic in that policy too.
