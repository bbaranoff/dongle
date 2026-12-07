# dongle

A real modem plugged in: Huawei dongle, chan_mobile.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: chan_dongle, chan_mobile.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/dongle`), `make deb`, the PPA.

## Files (9)

| file | from osmo-operator |
|---|---|
| `configs/bluetooth-chan-mobile.conf` | same path |
| `configs/chan_mobile.conf.example` | same path |
| `configs/dongle.conf` | same path |
| `tools/at-cmd.py` | same path |
| `tools/huawei_at.py` | same path |
| `tools/osmo-dongle-call.py` | same path |
| `tools/osmo-dongle-install.sh` | same path |
| `tools/osmo-dongle-passerelle.py` | same path |
| `tools/osmo-dongle-sms.py` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
