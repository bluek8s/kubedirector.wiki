KubeDirector is in "alpha" development and this page documents data structures as per the current state of development. For documentation for a specific KubeDirector release, see:
* [[KubeDirectorCluster definition for KubeDirector v0.3.1 and v0.3.2|0.3.1-and-0.3.2-Type-Definitions-for-KubeDirectorCluster]]
* [[KubeDirectorCluster definition for KubeDirector v0.3.0|0.3.0-Type-Definitions-for-KubeDirectorCluster]]
* [[KubeDirectorCluster definition for KubeDirector v0.2.0|0.2.0-Type-Definitions-for-KubeDirectorCluster]]
* [[KubeDirectorCluster definition for KubeDirector v0.1.0|0.1.0-Type-Definitions-for-KubeDirectorCluster]]

KubeDirectorCluster is a representation of a virtual cluster; i.e. an instance of an application defined by [[KubeDirectorApp|Type-Definitions-for-KubeDirectorApp]].

Once a KubeDirectorCluster resource is created, the spec.app and spec.appCatalog property values cannot be modified. The spec.serviceType property value, the spec.defaultSecret property value, and/or the spec.roles array can be modified (by PUT or PATCH).

[RoleSpec](#rolespec) elements can be added to or removed from spec.roles. Also, an existing element in that array can be modified if it currently has a zero value for its members property.

Note about mounting K8s secrets within role members via KubeDirectorCluster properties: once a secret is mounted, its name will be visible to clients that have permission (in the KubeDirectorCluster's namespace) to see the KubeDirectorCluster object or its component K8s statefulset or pods. If that client has permission to create resources that can mount secrets, that client could then access the secret whose name has been revealed. For secrets that truly need to be kept hidden, this feature has limited utility in its present form; more work is pending to support secrets with encrypted content that will not have this vulnerability.

## Spec

The virtual cluster definition and its component types.

### PersistentStorageSpec
| Field                           | Description   |
| ------------------------------- | ------------- |
| **size**<br/>string             | Size of the persistent storage volume to request. Value can be expressed in the same "quantity" format as CPU or memory resources. Examples: "40Gi", "1T" |
| **storageClassName**<br/>string | Name of the storage class to request the volume from. Optional: defaults to the storage class specified in KubeDirector's configuration, or if not specified there then to the K8s default storage class. |

### PermissionsSpec
| Field                    | Description   |
| ------------------------ | ------------- |
| **fileMode**<br/>integer | Mode bits to set for the file, usually specified in octal form e.g. 0644. Optional: if omitted, the file will be created with mode bits determined by the umask that applies to the container user within the container environment. |
| **fileOwner**<br/>string | File owner name, or string representation of owner ID. Optional: if omitted, the file will be created as owned by the container user. |
| **fileGroup**<br/>string | File group name, or string representation of group ID. Optional: if omitted, the file will be created in the primary group of the container user. |

### FileInjectionSpec
| Field                           | Description   |
| ------------------------------- | ------------- |
| **srcURL**<br/>string           | URL to download into the container. Must be from a server accessible to the container network. |
| **destDir**<br/>string          | Absolute path of a directory within the container filesystem where the downloaded file will be placed. Will be created if necessary, acting as the container's user ID. |
| **permissions**<br/>[PermissionsSpec](#permissionsspec) | Mode, owner, and group for the downloaded file; will be set while acting as the container's user ID. Optional: if unspecified, will act as if each individual property in the [PermissionsSpec](#permissionsspec) is unspecified, with the appropriate default behaviors. |

### SecretSpec
| Field                       | Description   |
| --------------------------- | ------------- |
| **name**<br/>string         | The name of a K8s secret resource within the same namespace as the KubeDirectorCluster. Note that KubeDirector's configuration may restrict which secret names may be specified here. |
| **mountPath**<br/>string    | The filepath where the secret volume should be mounted within the container's filesystem. |
| **defaultMode**<br/>integer | Default mode bits to use on any files created within the secret volume, usually specified in octal form e.g. 0644. Passed directly to the [SecretVolumeSource]https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#secretvolumesource-v1-core) used to implement the mount. Optional: defaults to 0644. |
| **readOnly**<br/>boolean    | Whether the secret volume should be mounted read-only. Optional: defaults to false. |

### RoleSpec
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **id**<br/>string                                               | Corresponds to a role ID in the KubeDirectorApp associated with this cluster. |
| **members**<br/>integer                                         | How many role members to deploy. Must be valid according to the declared role cardinality. Optional: defaults to the valid minimum. |
| **resources**<br/>[ResourceRequirements](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#resourcerequirements-v1-core) | Container resource requirements to be applied to each deployed role member. Currently, "memory" and "cpu" limits must be specified, and an "ephemeral-storage" limit is optional. Optionally "memory", "cpu", and "ephemeral-storage" requests may be specified. Integer-valued limits for "nvidia.com/gpu" and "amd.com/gpu" are also supported; and if a GPU limit value is specified, its request value will implicitly be the same. |
| **env**<br/>[EnvVar](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#envvar-v1-core) array | Container environment variables to be set for each deployed role member. Only name and value (not valueFrom) properties supported. |
| **storage**<br/>[PersistentStorageSpec](#persistentstoragespec) | Requirement for persistent shared storage for each role member. Optional. If omitted, the role's members will not use persistent storage. |
| **fileInjections**<br/>[FileInjectionSpec](#fileinjectionspec) array | A list of URLs to be downloaded into each container of this role at container creation time. Optional: defaults to empty list. |
| **secret**<br/>[SecretSpec](#secretspec) | A specification for mounting a K8s secret within each container of this role. See the top of this page for further discussion of the use of secrets. Optional: if unspecified, the resource's defaultSecret value will be used if it is specified; or if both this property and defaultSecret are unspecified then no secret will be mounted. |
| **podLabels**<br/>string dictionary | Additional user-specified labels that will be attached to any member pod created for this role. |
| **serviceLabels**<br/>string dictionary | Additional user-specified labels that will be attached to any member service created for this role. |

### KubeDirectorClusterSpec
| Field                                     | Description   |
| ----------------------------------------- | ------------- |
| **app**<br/>string                        | Name of the KubeDirectorApp object used to define the app for this virtual cluster. |
| **appCatalog**<br/>string                 | May be "local" or "system" to indicate that the KubeDirectorApp CR resides in this namespace or in the namespace of the KubeDirector deployment, respectively. If omitted on KubeDirectorCluster creation, a value for this property will be chosen based on where a KubeDirectorApp with the given name can be found; first the local namespace is checked, then the KubeDirector namespace. |
| **serviceType**<br/>string                | Service type used to expose role member ports for external access. May be "ClusterIP", "NodePort", or "LoadBalancer". Optional: defaults to the service type specified in KubeDirector's configuration, or if not specified there then to "LoadBalancer". |
| **defaultSecret**<br/>[SecretSpec](#secretspec) | A specification for mounting a K8s secret within a container. If this value is provided, and if a [RoleSpec](#rolespec) does not have its own specification for a secret, then this value will be used to populate the secret property in the role's spec. See the top of this page for further discussion of the use of secrets. Optional. |
| **roles**<br/>[RoleSpec](#rolespec) array | Role configurations to deploy. |

## Status

Information about the virtual cluster that is available after deployment. Status is read-only; an operation that attempts to change the status will be rejected.

### MemberStatus
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **state**<br/>string                          | Overall state of this role member. May be "create_pending", "creating", "delete_pending", "deleting", "config_error", or "ready". |
| **nodeID**<br/>integer                       | A number assigned to members created in this cluster, from a monotonically increasing sequence. Unlike pod names, this ID will *not* be re-used if a role shrinks and then later expands. |
| **pod**<br/>string                          | The name of the [Pod](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#pod-v1-core) object that provides the container(s) for this role member. The FQDN for the role member is formed from the pod name and the virtual cluster's DNS subdomain (cf. [KubeDirectorClusterStatus](#kubedirectorclusterstatus)). |
| **service**<br/>string                | The name of the [Service](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#service-v1-core) object that provides access to the service endpoints of this role member. |
| **pvc**<br/>string                | The name of the [PersistentVolumeClaim](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#persistentvolumeclaim-v1-core) object, if any, used for persistent shared storage of some of this role member's filesystem directories. |

### RoleStatus
| Field                                               | Description   |
| --------------------------------------------------- | ------------- |
| **id**<br/>string                                 | Identifies a role in this cluster that has a nonzero members count specified. |
| **statefulSet**<br/>string                         | The name of the [StatefulSet](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#statefulset-v1-apps) object that provides the pods for this role. |
| **members**<br/>[MemberStatus](#memberstatus) array | Current state of the role members. |

### KubeDirectorClusterStatus
| Field                                         | Description   |
| --------------------------------------------- | ------------- |
| **state**<br/>string                          | Overall state of the cluster. May be "creating", "updating", or "ready". |
| **generationUID**<br/>string                  | A UID that changes each time the status object changes. Used internally by KubeDirector. |
| **clusterService**<br/>string                 | The name of the [Service](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#service-v1-core) object that provides the "headless service" for the virtual cluster. The DNS subdomain for the virtual cluster will be: \<cluster_service_name>.\<namespace>.svc.cluster.local |
| **lastNodeID**<br/>integer                    | The most recent value from the sequence used to assign nodeID values in each [MemberStatus](#MemberStatus). |
| **roles**<br/>[RoleStatus](#rolestatus) array | Current state of the deployed roles. |

## KubeDirectorCluster
| Field                                                                  | Description   |
| ---------------------------------------------------------------------- | ------------- |
| **apiVersion**<br/>string                                              | Must be "kubedirector.bluedata.io/v1alpha1". |
| **kind**<br/>string                                                    | Must be "KubeDirectorCluster". |
| **metadata**<br/>[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#objectmeta-v1-meta) | |
| **spec**<br/>[KubeDirectorClusterSpec](#kubedirectorclusterspec)       | |
| **status**<br/>[KubeDirectorClusterStatus](#kubedirectorclusterstatus) | Read-only. Do not specify status when creating or updating the resource. Can be read directly as a "status" sub-resource of the KubeDirectorCluster resource. |
