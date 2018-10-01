The end user creates a cluster by providing a custom resource (CR) specification to K8s, for example by using "kubectl create". The CR spec identifies the relevant KubeDirector app type definition (KubeDirectorApp resource), configures the roles, and provides selection values for available choices. KubeDirector will validate CRs to ensure that they are legal for that application type.

A CR spec for an instance of the example Cassandra application is shown below. This example specifies 2 "seed" role members and one "worker" role member. As this application is being placed on GKE, the LoadBalancer service type is declared. Persistent shared storage is also requested.

```yaml
apiVersion: kubedirector.bluedata.io/v1alpha1
kind: KubeDirectorCluster
metadata:
  name: mycluster
spec:
  app: cassandra311
  serviceType: LoadBalancer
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
      storageClassName: standard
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
      storageClassName: standard
```

For more details, see the [[complete spec for KubeDirectorCluster|Type-Definitions-for-KubeDirectorCluster]].

After the CR has been created, a user can read it (for example by using "kubectl get") to find information about the various resources that make up the application cluster and any changes that the cluster is undergoing. An example of the CR is shown below, at a point where it has finished initial setup and is ready for use.

```yaml
apiVersion: kubedirector.bluedata.io/v1alpha1
kind: KubeDirectorCluster
metadata:
  clusterName: ""
  creationTimestamp: 2018-09-24T05:10:19Z
  finalizers:
  - kubedirector.bluedata.io/cleanup
  generation: 0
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
  cluster_service: svc-cassandra311-qnwdm
  generation_uid: 58c90295-c29a-498d-a7f4-2ec14c3ac0d3
  roles:
  - id: seed
    members:
    - pod: cassandra311-seed-fvkwp-0
      pvc: pvc-cassandra311-seed-fvkwp-0
      service: svc-cassandra311-seed-fvkwp-0
      state: ready
    - pod: cassandra311-seed-fvkwp-1
      pvc: pvc-cassandra311-seed-fvkwp-1
      service: svc-cassandra311-seed-fvkwp-1
      state: ready
    stateful_set: cassandra311-seed-fvkwp
  - id: worker
    members:
    - pod: cassandra311-worker-zqx95-0
      pvc: pvc-cassandra311-worker-zqx95-0
      service: svc-cassandra311-worker-zqx95-0
      state: ready
    stateful_set: cassandra311-worker-zqx95
  state: ready
```

A user can later reconfigure the cluster -- e.g. to add or remove role members -- by changing the CR and re-applying it.
