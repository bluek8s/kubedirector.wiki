### PersistentStorageSpec
| Field                           | Description   |
| ------------------------------- | ------------- |
| **size**<br/>string             | Size of the persistent storage volume to request. Value can be expressed in the same "quantity" format as CPU or memory resources. Examples: "40Gi", "1T" |
| **storageClassName**<br/>string | Name of the storage class to request the volume from. |

### RoleSpec
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **id**<br/>string                                               | Corresponds to a role ID in the KubeDirectorApp associated with this cluster. |
| **members**<br/>integer                                         | How many role members to deploy. Must be valid according to the declared role cardinality. Optional: defaults to the valid minimum. |
| **resources**<br/>[ResourceRequirements](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#resourcerequirements-v1-core) | Container resource requirements to be applied to each deployed role member. Currently, memory and CPU limits must be specified. |
| **env**<br/>[EnvVar](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#envvar-v1-core) array | Container environment variables to be set for each deployed role member. Only name and value (not valueFrom) properties supported. |
| **storage**<br/>[PersistentStorageSpec](#persistentstoragespec) | Requirement for persistent shared storage for each role member. Optional. |

### KubeDirectorClusterSpec
| Field                                     | Description   |
| ----------------------------------------- | ------------- |
| **app**<br/>string                        | Name of the KubeDirectorApp object used to define the app for this virtual cluster. |
| **serviceType**<br/>string                | Service type used to expose role member ports for external access. May be "NodePort" or "LoadBalancer". Optional: defaults to "NodePort". |
| **roles**<br/>[RoleSpec](#rolespec) array | Role configurations to deploy. |

## KubeDirectorCluster
| Field                                                    | Description   |
| -------------------------------------------------------- | ------------- |
| **apiVersion**<br/>string                                | Must be "kubedirector.bluedata.io/v1alpha1". |
| **kind**<br/>string                                      | Must be "KubeDirectorCluster". |
| **metadata**<br/>[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#objectmeta-v1-meta) | |
| **spec**<br/>[KubeDirectorClusterSpec](#kubedirectorclusterspec) | |
