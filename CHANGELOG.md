# Changelog

All notable changes to NetAssign. Versions follow `MAJOR.MINOR.PATCH-BUILD`, the DSM package version format.

## 1.0.1-0016

### Fixes

- **Per-service restrictions on Linux 5.x models** (e.g. SA6400 on
  DSM 7.4.1): DSM loads the netfilter modules there only while the DSM
  firewall is enabled, so applying a restriction failed with
  "can't initialize iptables table `filter`". The helper now loads the
  modules it needs (`x_tables`, `ip_tables`, `iptable_filter`,
  `nf_conntrack` and its dependencies, `xt_conntrack`/`xt_state`,
  `xt_multiport`, `xt_tcpudp`) from `/lib/modules` before it builds
  its chain, and only when at least one restriction exists. The DSM
  firewall can stay off.
- The `ESTABLISHED,RELATED` match is now detected by appending it to a
  scratch chain, so any failure counts, not only two known error texts.
- Chain lookups use `iptables -S` (whole table) and `iptables -S
  NETASSIGN` instead of `iptables -n -L <chain>`. On DSM 7.4.1 (SA6400)
  any lookup of a built-in chain by name (`-L INPUT`, `-S INPUT`) reports
  "No chain/target/match by that name" although the chain exists, which
  made the readiness check fail and would have re-created or kept stale
  chains. Inserting the jump into INPUT still works; DSM moves it into
  `DEFAULT_INPUT`, as on older models.
- Verified on an SA6400 with DSM 7.4.1-90080 (Arc loader, Proxmox VM):
  modules loaded at boot, chain re-applied, SMB reachable only on the
  assigned interface, auto-revert after 300 s.

## 1.0.0-0014 — first public release

### Features

- **Status overview:**
  - interfaces, routing, DNS, Open vSwitch, VMM virtual switches and
    DSM firewall profiles,
  - findings about exposure,
  - a service inventory with live ports and current reachability.
- **Assignment tab** as the single place for changes:
  - the draft starts from the live configuration,
  - changed rows are highlighted,
  - per-row **Apply** and **Apply all**,
  - Import/Export JSON for plans.
- **VLAN sub-interfaces:** Open vSwitch internal ports with a VLAN tag,
  their address and a source-based route table. Requires Open vSwitch.
- **Per-service restrictions:**
  - allow a service on selected networks, optionally only from
    selected sources, or block it everywhere,
  - implemented in NetAssign's own iptables chain, independent of the
    DSM firewall,
  - works on Open vSwitch bridges and on plain `ethN`/`bondN` ports.
- **Safe changes:**
  - validation of the whole resulting state,
  - a snapshot before every change,
  - automatic revert after 5 minutes unless confirmed,
  - lock-out protection for the session that applies the change.
- **Persistence:** managed sub-interfaces and restrictions are restored
  at boot and whenever DSM rebuilds networking or iptables.
- **Root helper** with explicit installation, a root-owned copy,
  strict request validation, and `install`/`start`/`stop`/`status`/`uninstall`
  commands.

### Known limitations

- NetAssign does not change a port's own (untagged) address or the
  default route; use *Control Panel → Network*.
- Service restrictions are IPv4 only.
- Login Portal aliases on ports 80/443/5000/5001 follow the DSM web UI's
  restriction.
- Verified on hardware with Open vSwitch only (DS916+, DSM 7.4-90075).
  Plain-port restrictions without Open vSwitch are covered by tests.
