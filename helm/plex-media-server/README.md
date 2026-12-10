# plex-media-server

Transmission and Filebrowser on top of the media library volume (formerly also Plex)

Plex has been retired in favour of [Jellyfin](../jellyfin). This chart now only runs the
sidecars that used to live next to it:

- **Transmission** - torrent client, downloads straight into the media volume.
- **Filebrowser** - web UI over the media volume.

## Why is it still called `plex-media-server`?

The chart name ends up in the StatefulSet selector labels and in the PVC names created by its
`volumeClaimTemplates`, e.g. `pms-config-plex-media-server-0` which holds the whole media
library. Both are immutable, and Jellyfin targets the same labels for its pod affinity
(ReadWriteOnce volume -> same node). Renaming would mean re-binding the Longhorn volume by hand.

## Filebrowser credentials

Filebrowser's database is an `emptyDir`, so it is bootstrapped on every start and the admin
user always has the credentials from `filebrowser.admin`. `passwordHash` is a bcrypt hash:

```sh
docker run --rm filebrowser/filebrowser hash '<password>'
# or
htpasswd -nbBC 10 "" '<password>' | cut -d: -f2
```

Any users/settings changed in the UI are lost on restart; put them in values instead.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| commonLabels | object | `{}` | Common Labels for all resources created by this chart. |
| filebrowser.admin.passwordHash | string | `""` |  |
| filebrowser.admin.username | string | `"admin"` |  |
| filebrowser.host | string | `"filebrowser.local"` |  |
| filebrowser.ingressClassName | string | `"nginx-internal"` |  |
| fullnameOverride | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| media.storage | string | `"2Gi"` | The size of the media volume |
| media.storageClassName | string | `nil` | The storage class to use when provisioning the media volume; null uses the default |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| serviceAccount.annotations | object | `{}` | Annotations to add to the service account |
| serviceAccount.automountServiceAccountToken | bool | `false` | If the service account token should be auto mounted |
| serviceAccount.create | bool | `true` | Specifies whether a service account should be created |
| serviceAccount.name | string | `""` | The name of the service account to use. If not set and create is true, a name is generated using the fullname template |
| statefulSet.annotations | object | `{}` | Optional extra annotations to add to the statefulset resource |
| statefulSet.podAnnotations | object | `{}` | Optional extra annotations to add to the pods in the statefulset |
| tolerations | list | `[]` |  |
| transmission.host | string | `"transmission.local"` |  |
| transmission.ingressClassName | string | `"nginx-internal"` |  |

## Validate

```sh
helm lint helm/plex-media-server
helm template plex-media-server helm/plex-media-server -n plex-media-server \
  | kubectl --context homelab apply --dry-run=server -f -
```
