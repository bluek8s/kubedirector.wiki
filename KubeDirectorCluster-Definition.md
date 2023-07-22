This page documents the v1beta1 KubeDirectorCluster data structure.

KubeDirectorCluster is a representation of a virtual cluster; i.e. an instance of an application defined by [[KubeDirectorApp|KubeDirectorApp-Definition]].

Once a KubeDirectorCluster resource is created, the spec.app and spec.appCatalog property values cannot be modified. The spec.serviceType property value, the spec.defaultSecret property value, and/or the spec.roles array can be modified (by PUT or PATCH).

[RoleSpec](#rolespec) elements can be added to or removed from spec.roles. Also, an existing element in that array can be modified if it currently has a zero value for its members property.

Note about making K8s Secret resources available within role members via KubeDirectorCluster properties: once a Secret is mounted or specified as a connection, its name will be visible to clients that have permission (in the KubeDirectorCluster's namespace) to see the KubeDirectorCluster object or (in the case of mounts) its component K8s statefulset or pods. For Secrets that need to be kept secure from such clients, consider encrypting the contents of the Secret and passing the decryption key to the application using the ["secret keys"](https://github.com/bluek8s/kubedirector/blob/master/doc/secret-keys.md) feature.

## Spec

The virtual cluster definition and its component types.

### PersistentStorageSpec
| Field                           | Description   |
| ------------------------------- | ------------- |
| **size**<br/>string             | Size of the persistent storage volume to request. Value can be expressed in the same "quantity" format as CPU or memory resources. Examples: "40Gi", "1T" |
| **storageClassName**<br/>string | Name of the storage class to request the volume from. Optional: defaults to the storage class specified in KubeDirector's configuration, or if not specified there then to the K8s default storage class. |

### BlockStorageSpec
| Field                           | Description   |
| ------------------------------- | ------------- |
| **storageClassName**<br/>string | Name of the storage class to request the volume from. |
| **numDevices**<br/>string | The number of volume devices to mount. Minimum value is 1. |
| **pathPrefix**<br/>string | The absolute path where the volume devices would be mounted. The mount locations will be `pathPrefix0`, `pathPrefix1`, ..., `pathPrefixn` where `numDevices` are `n+1`.  |
| **size**<br/>string             | Size of the volume device to request. Optional: Value can be expressed in the same "quantity" format as CPU or memory resources. Examples: `40Gi`, `1T`. The default size is `1Gi`. |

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
| **defaultMode**<br/>integer | Default mode bits to use on any files created within the secret volume, usually specified in octal form e.g. 0644. Passed directly to the [SecretVolumeSource](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#secretvolumesource-v1-core) used to implement the mount. Optional: defaults to 0644. |
| **readOnly**<br/>boolean    | Whether the secret volume should be mounted read-only. Optional: defaults to false. |

### SecretKeySpec
| Field                       | Description   |
| --------------------------- | ------------- |
| **name**<br/>string         | An application-specific identifier for the information contained in the "value" property. |
| **value**<br/>string        | Information to be passed securely to application scripts running within the container. This property is write-only, i.e. it is client-specified but then is never visible through the K8s API. See the [secret-keys.md](https://github.com/bluek8s/kubedirector/blob/master/doc/secret-keys.md) doc for more details. |
| **encryptedValue**<br/>string | An AES-GCM encryption of the information in the "value" string. Purely for use by KubeDirector; neither client nor application needs to explicitly decrypt this value. This property is read-only, i.e. it may not be modified by the client. See the [secret-keys.md](https://github.com/bluek8s/kubedirector/blob/master/doc/secret-keys.md) doc for more details. |

### VolumeProjectionSpec
| Field                       | Description   |
| --------------------------- | ------------- |
| **pvcName**<br/>string      | The name of an existing [PersistentVolumeClaim](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#persistentvolumeclaim-v1-core) resource. The PVC's spec must be configured for the Filesystem volume mode, and the PVC must be readable by the user who is submitting this create or edit request. The PVC must include ReadWriteMany or ReadOnlyMany among its access modes if it is to be used by more than one member in this kdcluster. Note that successful mounting of a volume depends on multiple factors (PV and PVC access modes, use of the volume by other K8s resources, behavior of the specific storage backing the PV) and a role member will stay in "create pending" state if it is unable to mount a requested volume. |
| **mountPath**<br/>string    | The filepath to mount the associated persistent volume within the member pod. Must be a unique path among the VolumeProjectionSpec objects in a list. |
| **readOnly**<br/>boolean    | Whether to mount the volume as read-only. Optional: defaults to false |

### RoleSpec
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **id**<br/>string                                               | Corresponds to a role ID in the KubeDirectorApp associated with this cluster. |
| **members**<br/>integer                                         | How many role members to deploy. Must be valid according to the declared role cardinality. Optional: defaults to the valid minimum. |
| **resources**<br/>[ResourceRequirements](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#resourcerequirements-v1-core) | Container resource requirements to be applied to each deployed role member. Currently, "memory" and "cpu" limits must be specified, and an "ephemeral-storage" limit is optional. Optionally "memory", "cpu", and "ephemeral-storage" requests may be specified. Integer-valued limits for "nvidia.com/gpu" and "amd.com/gpu" are also supported; and if a GPU limit value is specified, its request value will implicitly be the same. |
| **env**<br/>[EnvVar](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#envvar-v1-core) array | Container environment variables to be set for each deployed role member. Only name and value (not valueFrom) properties supported. |
| **storage**<br/>[PersistentStorageSpec](#persistentstoragespec) | Requirement for persistent shared storage for each role member. Optional. If omitted, the role's members will not use persistent storage. |
| **fileInjections**<br/>[FileInjectionSpec](#fileinjectionspec) array | A list of URLs to be downloaded into each container of this role at container creation time. Optional: defaults to empty list. |
| **secret**<br/>[SecretSpec](#secretspec) | A specification for mounting a K8s secret within each container of this role. See the top of this page for further discussion of the use of secrets. Optional: if unspecified, the resource's defaultSecret value will be used if it is specified; or if both this property and defaultSecret are unspecified then no secret will be mounted. |
| **podLabels**<br/>string dictionary | Additional user-specified labels that will be attached to any member pod created for this role. |
| **serviceLabels**<br/>string dictionary | Additional user-specified labels that will be attached to any member service created for this role. |
| | **properties supported by KD v0.5.3+ below** |
| **blockStorage**<br/>[BlockStorageSpec](#blockstoragespec) | Requirement for block device storage for each role member. Optional. If omitted, the role's members will not use block device storage. |
| | **properties supported by KD v0.6.0+ below** |
| **affinity**<br/>[Affinity](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#affinity-v1-core) | Optional affinity spec to be applied to each member pod in the role. |
| | **properties supported by KD v0.7.0+ below** |
| **podAnnotations**<br/>string dictionary | Additional user-specified annotations that will be attached to any member pod created for this role. |
| **serviceAnnotations**<br/>string dictionary | Additional user-specified annotations that will be attached to any member service created for this role. |
| **secretKeys**<br/>[SecretKeySpec](#secretkeyspec) array | A list of pieces of information to securely pass into each container in this role. See the [secret-keys.md](https://github.com/bluek8s/kubedirector/blob/master/doc/secret-keys.md) doc for more details. Optional: defaults to empty list. |
| **serviceAccountName**<br/>string | The name of a [ServiceAccount](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#serviceaccount-v1-core) resource within this namespace to mount into each container in this role, for use by K8s-aware applications. The client creating this KubeDirectorCluster must have the necessary privileges to read the identified ServiceAccount. Optional. |
| | **properties supported by KD v0.9.0+ below** |
| **volumeProjections**<br/>[VolumeProjectionSpec](#volumeprojectionspec) array | Existing Filesystem-mode persistent volumes identified by [PersistentVolumeClaims](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#persistentvolumeclaim-v1-core), to mount into each role member. Optional. If omitted, the role's members will not any such use existing volumes. |
| | **properties supported only on KD master-branch builds below** |
| **sharedMemory**<br/>string | Size of the memory backing /dev/shm in each member of this role. Optional: Value can be expressed in the same "quantity" format as CPU or memory resources. Examples: `256M`, `10Gi`. If omitted, the /dev/shm backing defaults to 64M. Normally a value can only be set for this attribute when running on K8s version 1.22 or later; however, the "forceSharedMemorySizeSupport" flag in the KubeDirectorConfig can be used to change that behavior. |

### ConnectionsSpec
| Field                           | Description   |
| ------------------------------- | ------------- |
| **clusters**<br/>string array   | A list of KubeDirectorCluster resource names within this namespace, the configurations of which will be made available within each member of this KD cluster. Cf. [connections documentation](https://github.com/bluedatainc/solutions/tree/master/MLOps/examples/KDApp%20connections). |
| **configmaps**<br/>string array | A list of ConfigMap resource names within this namespace, the metadata and content of which will be made available within each member of this KD cluster. Cf. [connections documentation](https://github.com/bluedatainc/solutions/tree/master/MLOps/examples/KDApp%20connections). To be consumed as a connection, a ConfigMap must have the "kubedirector.hpe.com/cmType" label, the value of which can be used to further identify or categorize the ConfigMap. Examples TBD. |
| **secrets**<br/>string array | A list of Secret resource names within this namespace, the metadata and content of which will be made available within each member of this KD cluster. Cf. [connections documentation](https://github.com/bluedatainc/solutions/tree/master/MLOps/examples/KDApp%20connections), and see the top of this page for further discussion of the use of secrets. To be consumed as a connection, a Secret must have the "kubedirector.hpe.com/secretType" label, the value of which can be used to further identify or categorize the Secret. Examples TBD. |

### KubeDirectorClusterSpec
| Field                                     | Description   |
| ----------------------------------------- | ------------- |
| **app**<br/>string                        | Name of the KubeDirectorApp object used to define the app for this virtual cluster. |
| **appCatalog**<br/>string                 | May be "local" or "system" to indicate that the KubeDirectorApp CR resides in this namespace or in the namespace of the KubeDirector deployment, respectively. If omitted on KubeDirectorCluster creation, a value for this property will be chosen based on where a KubeDirectorApp with the given name can be found; first the local namespace is checked, then the KubeDirector namespace. |
| **serviceType**<br/>string                | Service type used to expose role member ports for external access. May be "ClusterIP", "NodePort", or "LoadBalancer". Optional: defaults to the service type specified in KubeDirector's configuration, or if not specified there then to "LoadBalancer". |
| **defaultSecret**<br/>[SecretSpec](#secretspec) | A specification for mounting a K8s secret within a container. If this value is provided, and if a [RoleSpec](#rolespec) does not have its own specification for a secret, then this value will be used to populate the secret property in the role's spec. See the top of this page for further discussion of the use of secrets. Optional. |
| **roles**<br/>[RoleSpec](#rolespec) array | Role configurations to deploy. |
| | **properties supported by KD v0.5.0+ below** |
| **connections**<br/>[ConnectionsSpec](#connectionsspec) | Other resources in this namespace to be made available for consumption from within the member. The advertised info about these resources will change as the set of resources and/or their contents change. |
| | **properties supported by KD v0.5.2+ below** |
| **namingScheme**<br/>string               | Naming scheme used for the K8s resources created to implement this virtual cluster. May be "UID" or "CrNameRole". The former scheme uses randomly generated UIDs, while the latter scheme generates names based on the KubeDirectorCluster CR name and role name (if applicable) that the resource helps to implement. (The name-components in the latter case may be modified and/or shortened to adhere to various resource-naming rules.) Optional: defaults to the scheme specified in KubeDirector's configuration, or if not specified there then to "UID". |

## Status

Information about the virtual cluster that is available after deployment. Status is read-only; an operation that attempts to change the status will be rejected.

### RollupStatus
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **membershipChanging**<br/>boolean                              | This is true if members are in the process of being added to or removed from the cluster. Specifically these are members in the "creating" or "create pending" state that have not previously been successfully brought to a configured state (i.e. are not just restarting), or members in the "deleting" or "delete pending" state. |
| **membersDown**<br/>boolean                                     | This is true if member containers (our "app" container in each pod) are in a terminated or unresponsive state or just plain missing. Members in "deleting" or "create pending" state are not included here. |
| **membersInitializing**<br/>boolean                             | This is true if members are waiting on persistent storage setup. This may take a while if large quantities of data must be initially copied to a PV. |
| **membersWaiting**<br/>boolean                                  | This is true if member containers are waiting for some condition (other than persistent storage setup) before they can start running. Investigate the member status and pod resource status/events for details if this persists. May require admin intervention; e.g. a Docker image pull will resolve itself if the image is indeed available in the repo, but lack of resources might not. |
| **membersRestarting**<br/>boolean                               | This is true if members are in the process of coming back up and possibly getting their app config/setup refreshed. Specifically these are members in the creating or create-pending state that have previously been successfully brought to a configured state. |
| **configErrors**<br/>boolean                                    | This is true if any members are in the "config error" state. |
| | **properties supported by KD v0.9.0+ below** |
| **membersNotScheduled**<br/>boolean                             | This is true if any member is waiting for resources (and therefore has the schedulingErrorMessage attribute set in its [MemberStateDetail](#memberstatedetail)). Note that the membersWaiting flag will be true in a superset of the conditions where this membersNotScheduled flag will be true. |

### NotifyCmd
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **arguments**<br/>string array                                  | A list of the script arguments for performing a notification for node add or delete. |

### MemberStateDetail
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **configErrorDetail**<br/>string                                | A string that is populated if and only if the member is in "config error" state, and then also persisted after restarting from "config error" state until config is attempted again. Describes the error encountered, including exit status of the app setup script if relevant. |
| **lastConfigDataGeneration**<br/>integer                        | Populated when the member has configmeta injected (note that for no-setup-package roles this will not happen). Advertises the KD cluster resource generation number for which configmeta was generated and pushed into the member. Updated each time that configmeta is refreshed for this member. |
| **lastSetupGeneration**<br/>integer                             | Set equal to lastConfigDataGeneration when the member runs a setup script to process that config data. This can be at initial setup time, at reboot time if setup needs to be re-run, or when processing an add/delete notify. |
| **configuringContainer**<br/>string                             | While going through initial configuration, this is the Docker container ID corresponding to the "app" container inside the member's pod. |
| **lastConfiguredContainer**<br/>string                          | Copied from configuringContainer at the time that the member successfully reached configured state. Functionally this value is used to detect whether the container has restarted. |
| **lastKnownContainerState**<br/>string                          | Just FYI for the user/admin. Can be one of:<br/>"running": Container is in the K8s running state, and neither KD nor K8s are having trouble contacting it.<br/>"unresponsive": Container is in the K8s running state. But KD can't execute necessary commands in it, and/or K8s has its Ready condition set false.<br/>"initializing": An init container is running (to set up persistent storage).<br/>"waiting": Container is in the K8s waiting state but an init container is NOT what it is waiting on. The most likely candidate for time spent in this state is a docker image pull.<br/>"terminated": Container is in the K8s terminated state.<br/>"absent": Container does not exist. Not a problem if member state is create pending, but probably bad news otherwise. If this persists while in create pending, it's usually a case of insufficient resources to schedule.<br/>"unknown": Couldn't determine a result based on the rules above. |
| **pendingNotifyCmds**<br/>[NotifyCmd](#notifycmd) array         | A list of objects describing the add or delete notifies to be sent to a member. In normal operation, elements will stay in this list only momentarily until the notification queue is processed. If elements remain in this list it is a sign that the member cannot successfully receive notifications, and future spec changes to the KD cluster will be blocked. |
| | **properties supported by KD v0.5.2+ below** |
| **lastConnectionVersion**<br/>integer                           | Updated when the member has been successfully notified about any change to the cluster connections. |
| | **properties supported by KD v0.9.0+ below** |
| **startScriptStdoutMessage**<br/>string                         | Populated if the app setup script exits with an error; contains the last few lines of stdout from the setup script up to a character limit set by the KubeDirectorApp definition. (The entire stdout output can be seen in the file "/opt/guestconfig/configure.stdout" within the container.) |
| **startScriptStderrMessage**<br/>string                         | Populated if the app setup script exits with an error; contains the last few lines of stderr from the setup script up to a character limit set by the KubeDirectorApp definition. (The entire stderr output can be seen in the file "/opt/guestconfig/configure.stderr" within the container.) |
| **schedulingErrorMessage**<br/>string                           | If the member pod cannot currently be scheduled, the relevant "reason" from the pod status will be reflected here. |
| | **properties supported by KD v0.11.0+ below** |
| **storageInitProgress**<br/>string                              | This field can contain an informative message if the member's lastKnownContainerState is "initializing", either a descriptive status message or a quantitative progress report. Note that this field may only be updated once every 30 seconds, so it is not useful for extremely fine-grained progress reporting.<br/>If/when a quantitative progress report is provided here, it will be in the format of "-info=progress2" output from rsync.<br/>The possible descriptive statuses are:<br/>"the init container is not yet ready": The init container is not accepting commands yet. This could for example be because the image pull is still in progress.<br/>"storage initialization progress reporting has not started yet": Progress reporting will be provided when rsync begins outputting it.<br/>"storage initialization progress reporting is not available": The image does not contain the "rsync" utility, or perhaps rsync does not support the necessary commandline args (--log-file=filename --info=progress2 --relative -ax --no-inc-recursive). In this case quantitative progress reporting will not be provided. |

### MemberStatus
| Field                                                           | Description   |
| --------------------------------------------------------------- | ------------- |
| **state**<br/>string                          | Overall state of this role member. May be "create pending", "creating", "delete pending", "deleting", "config error", or "configured". |
| **stateDetail**<br/>[MemberStateDetail](#memberstatedetail)     | State tracking properties used by reconciliation logic; also useful for other users/clients to help determine the current activities or problems for an individual member.  |
| **nodeID**<br/>integer                       | A number assigned to members created in this cluster, from a monotonically increasing sequence. Unlike pod names, this ID will *not* be re-used if a role shrinks and then later expands. |
| **pod**<br/>string                          | The name of the [Pod](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#pod-v1-core) object that provides the container(s) for this role member. The FQDN for the role member is formed from the pod name and the virtual cluster's DNS subdomain (cf. [KubeDirectorClusterStatus](#kubedirectorclusterstatus)). |
| **service**<br/>string                | The name of the [Service](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#service-v1-core) object that provides access to the service endpoints of this role member. |
| **pvc**<br/>string                | The name of the [PersistentVolumeClaim](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#persistentvolumeclaim-v1-core) object, if any, used for persistent shared storage of some of this role member's filesystem directories. |
| | **properties supported by KD v0.5.0+ below** |
| **authToken**<br/>string          | A UUID generated for this member if any of its service endpoints have hasAuthToken set true in the app definition. To be used as a simple method of authenticating to those endpoints. This token will also be visible within the app container for this member (through configcli) and visible as the value of the kubedirector.hpe.com/kd-auth-token annotation on the member's Service. |
| | **properties supported by KD v0.5.3+ below** |
| **blockDevicePaths**<br/>[]string          | A slice of the full paths where volume devices are mounted. This field is absent if no volume device is to be mounted. The slice looks like: [ `pathPrefix0`, `pathPrefix1`, ..., `pathPrefixn` ]. This slice will also be visible in the app container for this member through configmeta.json.  |

### RoleStatus
| Field                                               | Description   |
| --------------------------------------------------- | ------------- |
| **id**<br/>string                                 | Identifies a role in this cluster that has a nonzero members count specified. |
| **statefulSet**<br/>string                         | The name of the [StatefulSet](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#statefulset-v1-apps) object that provides the pods for this role. |
| **members**<br/>[MemberStatus](#memberstatus) array | Current state of the role members. |

### RestoreProgress
| Field                                | Description   |
| ------------------------------------ | ------------- |
| **awaitingApp**<br/>boolean          | Whether the KubeDirectorApp used by this KubeDirectorCluster is still absent.      |
| **awaitingStatus**<br/>boolean       | Whether the KubeDirectorStatusBackup for this KubeDirectorCluster is still absent. See the [backup-and-restore.md](https://github.com/bluek8s/kubedirector/blob/master/doc/backup-and-restore.md) doc for more details about status backup, which is enabled by setting "backupClusterStatus" to true in the KubeDirectorConfig. |
| **awaitingResources**<br/>boolean    | Whether the component StatefulSet and Service resources for this KubeDirectorCluster are still absent. Resources identified in the [ConnectionsSpec](#connectionsspec) are also covered by this indicator if "allowRestoreWithoutConnections" is false in the KubeDirectorConfig. |
| **error**<br/>string                 | Contains any error message generated if automatic resumption of reconciliation (once all the above flags are false) does not succeed. Empty otherwise. |

### KubeDirectorClusterStatus
| Field                                         | Description   |
| --------------------------------------------- | ------------- |
| **state**<br/>string                          | Overall state of the cluster. May be "creating", "updating", or "configured". |
| **memberStateRollup**<br/>[RollupStatus](#rollupstatus) | Summary of interesting status or current operations for the members. If some of these flags are true, the cluster is in a transitional state and/or may need administrative attention. |
| **generationUID**<br/>string                  | A UID that changes each time the status object changes. Used internally by KubeDirector. |
| **specGenerationToProcess**<br/>integer       | The generation of this resource (from its metadata) that the operator desires to reflect in the app setup. It's quite possible to make changes to the resource, e.g. by just editing labels, that don't affect this number. This information is not useful for most clients but is used by reconciliation logic. |
| **clusterService**<br/>string                 | The name of the [Service](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#service-v1-core) object that provides the "headless service" for the virtual cluster. The DNS subdomain for the virtual cluster will be: \<cluster_service_name>.\<namespace>.svc.cluster.local |
| **lastNodeID**<br/>integer                    | The most recent value from the sequence used to assign nodeID values in each [MemberStatus](#MemberStatus). |
| **roles**<br/>[RoleStatus](#rolestatus) array | Current state of the deployed roles. |
| | **properties supported by KD v0.5.0+ below** |
| **lastConnectionHash**<br/>string             | A hash that changes each time the connections (if any) change. Used internally by KubeDirector. |
| | **properties supported by KD v0.7.0+ below** |
| **restoreProgress**<br/>[RestoreProgress](#restoreprogress) | Present only if this KubeDirectorCluster is being restored from a backup; contains flags that indicate which components are yet to be restored. See the [backup-and-restore.md](https://github.com/bluek8s/kubedirector/blob/master/doc/backup-and-restore.md) doc for more details. Optional. |

## KubeDirectorCluster
| Field                                                                  | Description   |
| ---------------------------------------------------------------------- | ------------- |
| **apiVersion**<br/>string                                              | Must be "kubedirector.hpe.com/v1beta1". |
| **kind**<br/>string                                                    | Must be "KubeDirectorCluster". |
| **metadata**<br/>[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#objectmeta-v1-meta) | |
| **spec**<br/>[KubeDirectorClusterSpec](#kubedirectorclusterspec)       | |
| **status**<br/>[KubeDirectorClusterStatus](#kubedirectorclusterstatus) | Read-only. Do not specify status when creating or updating the resource. Can be read directly as a "status" sub-resource of the KubeDirectorCluster resource. |
