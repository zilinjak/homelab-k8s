# media

Transmission and Filebrowser as plain Deployments on top of the shared media library volume.
Jellyfin (`helm/jellyfin`) reads the same volume.

- Transmission: `http://transmission.internal.zilinek.fun`, downloads to `/downloads` on the media volume.
- Filebrowser: `http://filebrowser.internal.zilinek.fun`, serves the media volume at `/srv`.

## History

This used to be the upstream Plex chart (`plex-media-server`) with Transmission and Filebrowser
bolted on as sidecars in the Plex StatefulSet. Plex was replaced by Jellyfin and the StatefulSet
was split into Deployments. The library later moved from a Longhorn volume
(`pms-config-plex-media-server-0`) to local-path.

## Volumes

Both PVCs are created by this chart, on local-path:

| PVC                   | Size  | Used by                                                  |
|-----------------------|-------|----------------------------------------------------------|
| `media-library`       | 700Gi | media library: transmission, filebrowser, jellyfin       |
| `transmission-config` | 1Gi   | Transmission's settings, resume data and .torrent files  |

ArgoCD is told never to prune or delete `media-library`.

The namespace and the ArgoCD Application are still called `plex-media-server` (`apps/plex.yaml`):
renaming either means re-binding the PVs by hand.

## Co-location

The media volume is ReadWriteOnce and local to one node. `filebrowser` uses a required pod
affinity on `app.kubernetes.io/name=transmission`.

## Filebrowser credentials

Filebrowser's database is an `emptyDir`, so it is bootstrapped on every start and the admin
user always has the credentials from `filebrowser.admin`. `passwordHash` is a bcrypt hash:

```sh
docker run --rm filebrowser/filebrowser hash '<password>'
# or
htpasswd -nbBC 10 "" '<password>' | cut -d: -f2
```

Users/settings changed in the UI are lost on restart; put them in values instead.

## Validate

```sh
helm lint helm/media
helm template media helm/media -n plex-media-server \
  | kubectl --context homelab apply --dry-run=server -f -
```
