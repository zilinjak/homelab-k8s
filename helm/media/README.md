# media

Transmission and Filebrowser as plain Deployments on top of the shared media library volume.
Jellyfin (`helm/jellyfin`) reads the same volume.

- Transmission: `http://transmission.internal.zilinek.fun`, downloads to `/downloads` on the media volume.
- Filebrowser: `http://filebrowser.internal.zilinek.fun`, serves the media volume at `/srv`.

## History

This used to be the upstream Plex chart (`plex-media-server`) with Transmission and Filebrowser
bolted on as sidecars in the Plex StatefulSet. Plex was replaced by Jellyfin and the StatefulSet
was split into Deployments. One PVC survives from that era and is deliberately **not** managed
by this chart:

| PVC                                                  | Used by                     |
|------------------------------------------------------|-----------------------------|
| `pms-config-plex-media-server-0` (700Gi, Longhorn)   | media library, all services |

Transmission's settings and state live in the `transmission-config` PVC (local-path), which this
chart creates.

The chart also creates `media-library` (700Gi, local-path), the library's new home. It is unused
until the data has been moved off the Longhorn PVC above; ArgoCD is told never to prune or delete it.

The media PVC lives in the `plex-media-server` namespace, which is also kept: moving a Longhorn volume to
another namespace means re-binding the PV by hand. The ArgoCD Application is still called
`plex-media-server` for the same reason (`apps/plex.yaml`).

## Co-location

The media volume is ReadWriteOnce. `transmission` is the anchor; `filebrowser` and `jellyfin`
use a required pod affinity on `app.kubernetes.io/name=transmission`.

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
