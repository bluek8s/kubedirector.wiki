The end user creates a cluster by providing a custom resource (CR) specification to K8s, for example by using "kubectl create". The CR spec identifies the relevant KubeDirector app type definition (KubeDirectorApp resource), configures the roles, and provides selection values for available choices. KubeDirector will validate CRs to ensure that they are legal for that application type.

A CR spec for an instance of the example Cassandra application is shown below. This example specifies 2 "seed" role members and one "worker" role member. 40Gi of persistent shared storage is also requested for each member in each role.

```yaml
apiVersion: kubedirector.bluedata.io/v1alpha1
kind: KubeDirectorCluster
metadata:
  name: mycluster
spec:
  app: cassandra311
  roles:
  - id: seed
    members: 2
    resources:
      requests:
        memory: "4Gi"
        cpu: "2"
      limits:
        memory: "4Gi"
        cpu: "2"
    storage:
      size: "40Gi"
  - id: worker
    members: 1
    resources:
      requests:
        memory: "4Gi"
        cpu: "2"
      limits:
        memory: "4Gi"
        cpu: "2"
    storage:
      size: "40Gi"
```

For more details, see the [[complete spec for KubeDirectorCluster|Type-Definitions-for-KubeDirectorCluster]].

After the CR has been created, a user can read it (for example by using "kubectl get") to find information about the various resources that make up the application cluster and any changes that the cluster is undergoing. An example of the CR is shown below, at a point where it has finished initial setup and is ready for use.

```yaml
apiVersion: kubedirector.bluedata.io/v1alpha1
kind: KubeDirectorCluster
metadata:
  creationTimestamp: 2018-09-24T05:10:19Z
  finalizers:
  - kubedirector.bluedata.io/cleanup
  generation: 2
  name: mycluster
  namespace: default
  resourceVersion: "383082"
  selfLink: /apis/kubedirector.bluedata.io/v1alpha1/namespaces/default/kubedirectorclusters/mycluster
  uid: 2180ea87-bfb8-11e8-a0ad-42010a8a014d
spec:
  app: cassandra311
  roles:
  - id: seed
    members: 2
    resources:
      limits:
        cpu: "2"
        memory: 4Gi
      requests:
        cpu: "2"
        memory: 4Gi
    storage:
      size: 40Gi
      storageClassName: standard
  - id: worker
    members: 1
    resources:
      limits:
        cpu: "2"
        memory: 4Gi
      requests:
        cpu: "2"
        memory: 4Gi
    storage:
      size: 40Gi
      storageClassName: standard
  serviceType: LoadBalancer
status:
  cluster_service: svc-2lrfk
  generation_uid: 58c90295-c29a-498d-a7f4-2ec14c3ac0d3
  lastNodeID: 4
  roles:
  - id: seed
    members:
    - nodeID: 1
      pod: kd-fx874-0
      pvc: pvc-kd-fx874-0
      service: svc-kd-fx874-0
      state: create_pending
    - nodeID: 2
      pod: kd-fx874-1
      pvc: pvc-kd-fx874-1
      service: svc-kd-fx874-1
      state: create_pending
    statefulSet: kd-fx874
  - id: worker
    members:
    - nodeID: 3
      pod: kd-7jln8-0
      pvc: pvc-kd-7jln8-0
      service: svc-kd-7jln8-0
      state: create_pending
    statefulSet: kd-7jln8
  state: ready
```

A user can later reconfigure the cluster -- e.g. to add or remove role members -- by changing the CR and re-applying it.
