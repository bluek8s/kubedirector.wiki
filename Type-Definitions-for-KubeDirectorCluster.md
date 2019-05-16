KubeDirector is in "alpha" development and this page documents data structures as per the current state of development. For documentation for a specific KubeDirector release, see:
* [[KubeDirectorCluster definition for KubeDirector v0.2.0|0.2.0-Type-Definitions-for-KubeDirectorCluster]]
* [[KubeDirectorCluster definition for KubeDirector v0.1.0|0.1.0-Type-Definitions-for-KubeDirectorCluster]]

KubeDirectorCluster is a representation of a virtual cluster; i.e. an instance of an application defined by [[KubeDirectorApp|Type-Definitions-for-KubeDirectorApp]].

Once a KubeDirectorCluster resource is created, the spec.app property value cannot be modified. The spec.serviceType property value or the spec.roles array can be modified (by PUT or PATCH).

[RoleSpec](#rolespec) elements can be added to or removed from spec.roles. Also, an existing element in that array can be modified if it currently has a zero value for its members property.

## Spec

The virtual cluster definition and its component types.

### PersistentStorageSpec
| Field                           | Description   |
| ------------------------------- | ------------- |
| **size**<br/>string             | Size of the persistent storage volume to request. Value can be expressed in the same "quantity" format as CPU or memory resources. Examples: "40Gi", "1T" |
| **storageClassName**<br/>string | Name of the storage class to request the volume from. Optional: defaults to the storage class specified in KubeDirector's configuration, or if not specified there then to the K8s default storage class. |

### RoleSpec
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **id**<br/>string                                               | Corresponds to a role ID in the KubeDirectorApp associated with this cluster. |
| **members**<br/>integer                                         | How many role members to deploy. Must be valid according to the declared role cardinality. Optional: defaults to the valid minimum. |
| **resources**<br/>[ResourceRequirements](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#resourcerequirements-v1-core) | Container resource requirements to be applied to each deployed role member. Currently, "memory" and "cpu" limits must be specified, and an "ephemeral-storage" limit is optional. Optionally "memory", "cpu", and "ephemeral-storage" requests may be specified. Integer-valued limits for "nvidia.com/gpu" and "amd.com/gpu" are also supported; and if a GPU limit value is specified, its request value will implicitly be the same. |
| **env**<br/>[EnvVar](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#envvar-v1-core) array | Container environment variables to be set for each deployed role member. Only name and value (not valueFrom) properties supported. |
| **storage**<br/>[PersistentStorageSpec](#persistentstoragespec) | Requirement for persistent shared storage for each role member. Optional. If omitted, the role's members will not use persistent storage. |

### KubeDirectorClusterSpec
| Field                                     | Description   |
| ----------------------------------------- | ------------- |
| **app**<br/>string                        | Name of the KubeDirectorApp object used to define the app for this virtual cluster. The namespace of the KubeDirectorCluster will first be checked for a KubeDirectorApp with this name; if none is found, the namespace of the KubeDirector deployment will then be checked. |
| **serviceType**<br/>string                | Service type used to expose role member ports for external access. May be "NodePort" or "LoadBalancer". Optional: defaults to the service type specified in KubeDirector's configuration, or if not specified there then to "LoadBalancer". |
| **roles**<br/>[RoleSpec](#rolespec) array | Role configurations to deploy. |

## Status

Information about the virtual cluster that is available after deployment. Status is read-only; an operation that attempts to change the status will be rejected.

### MemberStatus
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **state**<br/>string                          | Overall state of this role member. May be "create_pending", "creating", "delete_pending", "deleting", "config_error", or "ready". |
| **node_id**<br/>integer                       | A number assigned to members created in this cluster, from a monotonically increasing sequence. Unlike pod names, this ID will *not* be re-used if a role shrinks and then later expands. |
| **pod**<br/>string                | The name of the [Pod](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#pod-v1-core) object that provides the container(s) for this role member. The FQDN for the role member is formed from the pod name and the virtual cluster's DNS subdomain (cf. [KubeDirectorClusterStatus](#kubedirectorclusterstatus)). |
| **service**<br/>string                | The name of the [Service](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#service-v1-core) object that provides access to the service endpoints of this role member. |
| **pvc**<br/>string                | The name of the [PersistentVolumeClaim](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#persistentvolumeclaim-v1-core) object, if any, used for persistent shared storage of some of this role member's filesystem directories. |

### RoleStatus
| Field                                               | Description   |
| --------------------------------------------------- | ------------- |
| **id**<br/>string                                 | Identifies a role in this cluster that has a nonzero members count specified. |
| **stateful_set**<br/>string                         | The name of the [StatefulSet](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#statefulset-v1-apps) object that provides the pods for this role. |
| **members**<br/>[MemberStatus](#memberstatus) array | Current state of the role members. |

### KubeDirectorClusterStatus
| Field                                         | Description   |
| --------------------------------------------- | ------------- |
| **state**<br/>string                          | Overall state of the cluster. May be "creating", "updating", or "ready". |
| **generation_uid**<br/>string                 | A UID that changes each time the status object changes. Used internally by KubeDirector. |
| **cluster_service**<br/>string                | The name of the [Service](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#service-v1-core) object that provides the "headless service" for the virtual cluster. The DNS subdomain for the virtual cluster will be: \<cluster_service_name>.\<namespace>.svc.cluster.local |
| **last_node_id**<br/>integer | The most recent value from the sequence used to assign node_id values in each [MemberStatus](#MemberStatus). |
| **roles**<br/>[RoleStatus](#rolestatus) array | Current state of the deployed roles. |

## KubeDirectorCluster
| Field                                                                  | Description   |
| ---------------------------------------------------------------------- | ------------- |
| **apiVersion**<br/>string                                              | Must be "kubedirector.bluedata.io/v1alpha1". |
| **kind**<br/>string                                                    | Must be "KubeDirectorCluster". |
| **metadata**<br/>[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#objectmeta-v1-meta) | |
| **spec**<br/>[KubeDirectorClusterSpec](#kubedirectorclusterspec)       | |
| **status**<br/>[KubeDirectorClusterStatus](#kubedirectorclusterstatus) | Read-only. Do not specify status when creating or updating the resource. |
