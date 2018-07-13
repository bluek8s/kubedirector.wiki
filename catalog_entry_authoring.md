# Catalog Entry Authoring for KubeDirector

The expert preparing an application for KubeDirector deployment is responsible for providing three components: application metadata, a container image (or multiple images), and a setup package. Together these components form an entry in the KubeDirector application catalog.

## Metadata

The metadata for an application describes the services the cluster will provide, the "roles" that members (virtual hosts) can take on within the application cluster, the location of the runtime setup package, and the choices available to the user that deploys instances of this application.

Each role will be associated with some container image and a set of services, with the services possibly determined by the deploying user's choices. A role can also have other characteristics such as an allowed number of role members, minimum memory size per member, or which directories to place on persistent storage.

A sample metadata document for a Spark cluster is provided below. Keep in mind that this document is *not* interpreted by any k8s service, but is instead used by KubeDirector.

The example below describes an arrangement that has one master role member, a variable number of worker role members, and a variable number of "gateway" role members. (A gateway in this example would be a designated cluster entrypoint and working sandbox used to limit direct access to the Spark installation.)

For simple illustration purposes this example also defines one user choice that controls whether sshd is run on the members of non-gateway roles. Note that it might instead be desirable to tie that configuration decision more directly to the presence/absence of gateways, which is a behavior that would also be expressible in the metadata.

```yaml
catalog_id: mycompany/spark2
version: '4.6'
label:
  name: Spark 2.1.1
  description: Spark 2.1.1 with gateway nodes
setup_package:
  url: http://my.app.artifacts.server/mycompany/spark211/appconfig.tgz
  checksum: a7342b0a4592d25d789d7b9002f3e7d5
node_roles:
- id: controller
  image: quay.io/mycompany/spark211:4.6
  cardinality: '1'
- id: worker
  image: quay.io/mycompany/spark211:4.6
  cardinality: '0+'
- id: gateway
  image: quay.io/mycompany/edgenode:1.1
  cardinality: '0+'
services:
- id: spark
  label:
    name: Spark master
  endpoint:
    port: '7077'
    is_dashboard: false
- id: spark_master_ui
  label:
    name: Spark master (web UI)
  endpoint:
    port: '8080'
    is_dashboard: true
    url_scheme: http
    path: '/'
- id: spark_worker_ui
  label:
    name: Spark worker (web UI)
  endpoint:
    port: '8081'
    is_dashboard: true
    url_scheme: http
    path: '/'
- id: sshd
  label:
    name: SSH
  endpoint:
    port: '22'
    is_dashboard: false
config:
  node_services:
  - role_id: controller
    service_ids:
    - spark
    - spark_master_ui
  - role_id: worker
    service_ids:
    - spark_worker_ui
  - role_id: gateway
    service_ids:
    - sshd
  config_choices:
  - id: core_ssh
    label:
      name: Enable SSH access to non-gateway nodes
    type: boolean
    selections:
    - id: false
    - id: true
      config:
        node_services:
        - role_id: controller
          service_ids:
          - sshd
        - role_id: worker
          service_ids:
          - sshd

```

## Container Images

A container image for a role contains the application software already installed and ready to start after some final runtime configuration. Images can be shared among roles, but if the roles provide widely divergent services then it is better to use unique per-role images to minimize image size.

Note that each container in the cluster will be an independent network entity, likely running multiple services on the usual ports. Preparing the image will be very similar to installing the application on a bare-metal host.

The images must be hosted on a container image repository, such as Docker Hub or quay.io, that will be accessible to the k8s nodes.

## Setup Package

At runtime, the application will need to be configured with information about the identities of the cluster members and any choices made by the deploying user. KubeDirector will automatically do this via the following steps inside each container:
* Create a KubeDirector config file tailored for that container's role and specific identity, derived from the application metadata, the runtime state of the cluster, and user choices.
* Fetch the application setup package designated by the metadata, and unpack it.
* Run the startscript from the setup package, with arguments that specify an initial configuration. (This script will also be used later to notify when other members are added to or removed from the cluster.)

Therefore the author of the catalog entry must provide that setup package for KubeDirector to use during cluster deployment. The setup package must be hosted at a webserver accessible by the k8s nodes. In the future, other methods of package hosting may be possible.

An edited example of a startscript for the Spark application is provided below. Note that the setup package does not only contain this script; it will also contain some standard shell macro/utility definitions for reading the KubeDirector config file, and any application config file templates or other artifacts that the startscript will make use of.

```bash
#!/bin/bash

# The script flow will initially diverge depending on whether arguments
# indicate that it was invoked for initial configuration, or as a notification
# of other members entering/leaving the cluster. We'll assume initial
# configuration in this example.

source macros.sh # utilities common for all app setups

# Put in place various config files that are more convenient to manage in
# the app setup package rather than in the container image.
mkdir -p /usr/lib/spark/spark-2.1.1-bin-hadoop2.7/conf
cp -f spark-defaults.conf /usr/lib/spark/spark-2.1.1-bin-hadoop2.7/conf/spark-defaults.conf

# etc. ...

# Edit various app config file templates. Note the use of macros
# GET_SERVICE_URL and GET_FQDN_LIST which provide info from this container's
# KubeDirector-provided configuration.

REPLACE_PATTERN @@@@SPARK_MASTER@@@@ /usr/lib/spark/spark-2.1.1-bin-hadoop2.7/conf/spark-defaults.conf GET_SERVICE_URL spark_master controller

REPLACE_PATTERN @@@@MASTER_HOST@@@@ /usr/lib/spark/spark-2.1.1-bin-hadoop2.7/conf/spark-env.sh GET_FQDN_LIST controller

# etc. ...

# Start services appropriate to this node's role and the deployment choices.
# Uses additional macros such as CLUSTER_CONFIG_CHOICE, ROLE, and START_SERVICE.
# This example takes a simple approach of launching services based on
# hardcoded knowledge of role responsibility and the meaning of user choices;
# alternately it could query the KubeDirector-provided configuration to find
# services to launch.

CORE_SSH_ENABLED="$(CLUSTER_CONFIG_CHOICE core_ssh)"

if [[ "${ROLE}" == "controller" ]]; then 
    START_SERVICE spark-master
fi

if [[ "${ROLE}" == "worker" ]]; then 
    START_SERVICE spark-slave
fi

if [[ "${ROLE}" == "gateway" ]] || [[ "${CORE_SSH_ENABLED}" == "true" ]]; then 
    START_SERVICE sshd
fi
```