## Quick Start

```ruby
volumes do
  config_map 'config-volume', appsettings: 'appsettings.json'
  empty_dir :temp
  host_path :logs, '/var/log'
  nfs :export, 'files.example.org', '/data/export'
  persistent_volume_claim :data, 'db-data'
end
```

## VolumeArray

`VolumeArray` contains list of volumes to be mount to the Pod. To mount the volume use one of the following helpers:

### config_map

Adds a named volume with the configured [ConfigMapVolumeSource](#ConfigMapVolumeSource) to the Pod. You can specify the name of the ConfigMap (if not then current Scope will be used as a name) and the Hash of ConfigMap keys and file names:

```ruby
R.scope :backend do
  config_map do
    file appsettings: 'files/appsettings.json'
  end

  deployment do
    container do
      mount_volume 'config-volume', '/etc/config'
    end

    volumes.config_map 'config-volume', appsettings: 'appsettings.json'
  end
end
```

### empty_dir

Adds a named volume with the configured [EmptyDirVolumeSource](#EmptyDirVolumeSource) to the Pod:

```ruby
volumes do
  # Create default empty directory volume without size limit
  empty_dir :temp

  # Create empty directory volume with size limit set to 4Gi
  empty_dir :temp, size_limit: '4Gi'

  # Create in-memory empty directory with size limit set to 200Mi
  empty_dir :temp, size_limit: '200Mi', in_memory: true
end
```

### host_path

Adds a named volume with the configured [HostPathVolumeSource](#HostPathVolumeSource) to the Pod:

```ruby
volumes do
  host_path :logs, '/var/log'
end
```

### nfs

Adds a named volume with the configured [NFSVolumeSource](#NFSVolumeSource) to the Pod:

```ruby
volumes do
  # Add path /data from server files.example.org as the volume named 'data'
  nfs :data, 'files.example.org', '/data'

  # The same, but volume is read-only
  nfs :data, 'files.example.org', '/data', readonly: true
end
```

### persistent_volume_claim

Adds a named volume with the configured [PersistentVolumeClaimVolumeSource](#PersistentVolumeClaimVolumeSource) to the Pod:

```ruby
volumes do
  # Add volume 'data' bound to PVC 'db-data'
  persistent_volume_claim :data, 'db-data'

  # The same, but add volume as read only and using an alias
  pvc :data, 'db-data', readonly: true
end
```

An alias `pvc` is also available to save some characters when typing.

## ConfigMapVolumeSource

<a name="ConfigMapVolumeSource"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#configmapvolumesource-v1-core)

| Property | Kubernetes property | Type |
|:---|:---|:---|
| default_mode | defaultMode | Integer |
| items | items | Array of [KeyToPath](#KeyToPath) |
| name | name | String |
| optional | optional | Boolean |

## KeyToPath

<a name="KeyToPath"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#keytopath-v1-core)

| Property | Kubernetes property | Type |
|:---|:---|:---|
| key | key | String |
| mode | mode | Integer |
| path | path | String |

## EmptyDirVolumeSource

<a name="EmptyDirVolumeSource"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#emptydirvolumesource-v1-core)

| Property | Kubernetes property | Type |
|:---|:---|:---|
| medium | medium | String |
| size_limit | sizeLimit | Integer or String |

## HostPathVolumeSource

<a name="HostPathVolumeSource"></a>[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#hostpathvolumesource-v1-core)

| Property | Kubernetes property | Type |
|:---|:---|:---|
| path | path | String |
| type | type | String |

## NFSVolumeSource

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#nfsvolumesource-v1-core)

| Property | Kubernetes property | Type |
|:---|:---|:---|
| path | path | String |
| readonly | readOnly | Boolean |
| server | server | String |

## PersistentVolumeClaimVolumeSource

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#persistentvolumeclaimvolumesource-v1-core)

| Property | Kubernetes property | Type |
|:---|:---|:---|
| claim_name | claimName | String |
| readonly | readOnly | Boolean |
