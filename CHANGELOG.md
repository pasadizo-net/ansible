# Changelog

## 0.5.1

- A `--check` run checks the configuration with `pasadizo check`. The copy module skips `validate` in check mode, so a configuration the binary would reject passed `--check` and failed only the real run. It is written to a temporary file on the host, checked and deleted (the only write of a check run), with the binary of `pasadizo_version` when that version is installed, else the installed binary, and not at all on a host without Pasadizo.
- A `--check` run for a `pasadizo_version` that is not installed yet skips the extract tasks, instead of failing with `dest '…/pasadizo-<version>' must be an existing dir`: check mode reports the version directory as created without creating it. With `pasadizo_download_on_controller: false` it skips the download on the host too, which failed for the same reason on its download directory.
- A `--check` run on a host where the service or the watchdog timer is not installed yet leaves their state to the real run, instead of failing with `Could not find the requested service`.

## 0.5.0

- `pasadizo_reload_on_config_change` (default `true`): when only the configuration changed, the role reloads the service (SIGHUP) instead of restarting it. From Pasadizo `1.15.0-alpha.16-pasadizo.17` on, a change of `outbounds` only is applied in place and keeps open connections; any other change makes the process start again inside, as a restart did. A change of the binary or the unit still restarts, and then no reload runs.
- `pasadizo_reload_drain_timeout`: how long a replaced or removed outbound keeps its connections after a reload (`--reload-drain-timeout`). Empty keeps the binary's default of 5 minutes.
- The default `pasadizo_version` is `1.15.0-alpha.16-pasadizo.18`.

## 0.4.1

- A `--check` run works on a controller that has not downloaded the release yet: the download on the controller (`pasadizo_download_on_controller`) now runs in check mode too, so the extract tasks find the archive. It touches only the controller.

## 0.4.0

- `pasadizo_watchdog_restart_on` (default `all`): the watchdog restarts the service only when every proxy in `pasadizo_watchdog_proxies` fails a round. When only some fail, it logs them and exits non-zero without a restart, since a restart cannot revive a dead upstream and would drop the connections of the healthy proxies. Set it to `any` for the old behaviour.

## 0.3.0

- `pasadizo_libcronet` (on by default): install `libcronet.so` from the release archive beside the binary, for the NaiveProxy outbound. The Linux archives carry it since `1.15.0-alpha.14-pasadizo.7`; turn it off for an older release.
- The default `pasadizo_version` is `1.15.0-alpha.14-pasadizo.7`.

## 0.2.0

- `pasadizo_tcp_tuning` (opt-in): BBR congestion control, fq, and no TCP slow start after idle on the host, persisted in `/etc/sysctl.d/60-pasadizo.conf` and `/etc/modules-load.d/pasadizo.conf`; `pasadizo_sysctl_extra` adds more sysctls. The collection now depends on `ansible.posix` and `community.general`.

## 0.1.0

- Role `pasadizo.pasadizo.pasadizo`: installs a Pasadizo release from its archive (downloaded on the controller by default and checked against `checksums.txt`), keeps every version beside a symlink, writes the configuration from data after `pasadizo check` accepts it, runs the service as an unprivileged user under a hardened systemd unit, and optionally installs an end-to-end watchdog.
