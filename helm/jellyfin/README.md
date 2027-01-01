# Jellyfin

Runs in the `plex-media-server` namespace and reads the shared media volume (`media-library`,
local-path), which is created by `helm/media` and written to by Transmission. The namespace keeps
its historical name from Plex, which has been retired.

- UI: `http://jellyfin.internal.zilinek.fun` / `https://jellyfin.zilinek.cloud`
- The media volume is a local-path volume, which pins Jellyfin to the node holding it.
  `media.colocateWith` can add a required pod affinity for storage that needs one.
- The library is mounted **writable** (`media.readOnly: false`) so Jellyfin can save downloaded
  subtitles next to the media files; Jellyfin's database, metadata and images live in the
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
