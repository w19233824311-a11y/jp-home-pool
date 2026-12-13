# jp-home-pool

Japan home-broadband node pool generated from the public
[VPN Gate](https://www.vpngate.net/) volunteer list, refreshed every
6 hours by GitHub Actions into `jp-home.yaml` (a Mihomo proxy-provider
file, TCP-only, up to 12 nodes).

Generation script: `scripts/build_clash.py`, vendored at a pinned
revision from
[erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)
(commit `fc93fadec6ee24464387f1cca006524a728d5943`, v0.5.0).
See `LICENSE.upstream` for its MIT license.

This repository contains no credentials and no subscription URLs other
than the public pool file itself.
