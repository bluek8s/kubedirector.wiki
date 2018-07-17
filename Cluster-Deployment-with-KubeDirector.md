The end user creates a cluster by providing a custom resource (CR) specification to K8s, for example by using "kubectl create". The CR spec identifies the relevant KubeDirector catalog entry, configures the roles, and provides selection values for available choices.

A CR spec for an instance of the example Spark application is shown below. This example specifies 3 worker role members; it also chooses to omit the gateway role and to run sshd on the controller/worker role members. A user can later reconfigure the cluster by changing the CR and re-applying it. KubeDirector will validate CRs to ensure that they are legal according to the catalog entry's metadata.

```yaml
apiVersion: kubedirector.bluedata.com/v1alpha1
kind: KubeDirectorCluster
metadata:
  name: spark_example
spec:
  catalog_id: mycompany/spark2
  config_choices:
    core_ssh: true
  roles:
  - name: controller
    members: 1
    resources:
      limits:
        memory: "4Gi"
        cpu: "2"
  - name: worker
    members: 3
    resources:
      limits:
        memory: "8Gi"
        cpu: "4"
```

After the CR has been created, a user can read it (for example by using "kubectl get") to find information about the various resources that make up the application cluster and any changes that the cluster is undergoing. An example of the CR soon after creation is shown below. Once the cluster finishes its initial setup and is ready for use, the current_change_gen would match the target_change_gen, and all pods would be in ready state.

```yaml
apiVersion: kubedirector.bluedata.com/v1alpha1
kind: KubeDirectorCluster
metadata:
  creationTimestamp: 2018-07-12T21:50:00Z
  generation: 1
  name: spark_example
  namespace: default
  resourceVersion: "2764"
  selfLink: /apis/kubedirector.bluedata.com/v1alpha1/namespaces/default/kubedirectorclusters/spark_example
  uid: 864ff928-861d-11e8-bc92-0025901ad978
spec:
  catalog_id: mycompany/spark2
  config_choices:
    core_ssh: true
  roles:
  - name: controller
    members: 1
    resources:
      limits:
        memory: "4Gi"
        cpu: "2"
  - name: worker
    members: 3
    resources:
      limits:
        memory: "8Gi"
        cpu: "4"
status:
  current_change_gen: 0
  target_change_gen: 1
  cluster_service: svc-spark_example-s89ug
  roles:
  - name: controller
    stateful_set: spark_example-controller-4xwnv
    members:
    - pod: spark_example-controller-4xwnv-0
      node_service: svc-spark_example-controller-4xwnv-0
      state: creating
  - name: worker
    stateful_set: example-worker-tnsw7
    members:
    - pod: example-worker-tnsw7-0
      node_service: svc-example-worker-tnsw7-0
      state: creating
    - pod: example-worker-tnsw7-1
      node_service: svc-example-worker-tnsw7-0
      state: creating
    - pod: example-worker-tnsw7-2
      node_service: svc-example-worker-tnsw7-0
      state: creating
```