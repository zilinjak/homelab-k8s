# Jellyfin

Runs in the `plex-media-server` namespace and reads the shared media volume
(`pms-config-plex-media-server-0`). The volume and namespace keep their historical names from
Plex, which has been retired; the volume is now written to by Transmission (`helm/media`).

- UI: `http://jellyfin.internal.zilinek.fun` / `https://jellyfin.zilinek.cloud`
- The media volume is ReadWriteOnce, so a required pod affinity keeps Jellyfin on the same node
  as the `transmission` pod (`media.colocateWith`).
- The library is mounted **read-only**; Jellyfin's database, metadata and images live in the
  separate `jellyfin-config` PVC. `/cache` (transcodes) is an emptyDir.

## Library paths

| Jellyfin library | Content type | Path in Jellyfin | Path on the media volume |
|------------------|--------------|------------------|--------------------------|
| Movies           | Movies       | `/media/movies`  | `Library/Movies`         |
| TV Shows         | Shows        | `/media/tv`      | `Library/Series`         |

## First start

1. Open the UI and finish the setup wizard (create the admin user) and add the libraries above.
2. Only after that, set `publicIngress.enabled: true` to expose `jellyfin.zilinek.cloud`.

## Validate

```sh
helm lint helm/jellyfin
helm template jellyfin helm/jellyfin -n plex-media-server \
  | kubectl --context homelab apply --dry-run=server -f -
```
