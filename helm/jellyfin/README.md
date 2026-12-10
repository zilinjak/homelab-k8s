# Jellyfin

Runs in the `plex-media-server` namespace and reads the shared media volume
(`pms-config-plex-media-server-0`). The volume keeps its historical name because it is owned by
the `plex-media-server` StatefulSet, which now only runs Transmission and Filebrowser - Plex
itself has been retired.

- UI: `http://jellyfin.internal.zilinek.fun` / `https://jellyfin.zilinek.cloud`
- The media volume is ReadWriteOnce, so a required pod affinity keeps Jellyfin on the same node
  as the `plex-media-server` pod.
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
3. Sonarr can notify Jellyfin at `http://jellyfin.plex-media-server.svc.cluster.local:8096`
   with an API key created in Dashboard -> API Keys.

## Validate

```sh
helm lint helm/jellyfin
helm template jellyfin helm/jellyfin -n plex-media-server \
  | kubectl --context homelab apply --dry-run=server -f -
```
