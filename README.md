# ONLYOFFICE Docs for Kubernetes

This repository contains a set of files to deploy ONLYOFFICE Docs into a Kubernetes cluster or OpenShift cluster.

## Contents
- [Requirements](#requirements)
- [Introduction](#introduction)
- [Recommended system requirements](#recommended-system-requirements)
- [Deploy prerequisites](#deploy-prerequisites)
  * [1. Add Helm repositories](#1-add-helm-repositories)
  * [2. Install Persistent Storage](#2-install-persistent-storage)
  * [3. Deploy Message Broker](#3-deploy-message-broker)
  * [4. Deploy Key-Value datastore](#4-deploy-key-value-datastore)
  * [5. Deploy Database](#5-deploy-database)
  * [6. Deploy StatsD exporter](#6-deploy-statsd-exporter)
    + [6.1 Add Helm repositories](#61-add-helm-repositories)
    + [6.2 Installing Prometheus](#62-installing-prometheus)
    + [6.3 Installing StatsD exporter](#63-installing-statsd-exporter)
  * [7. Make changes to Node-config configuration files](#7-make-changes-to-Node-config-configuration-files)
    + [7.1 Create a ConfigMap containing a json file](#71-create-a-configmap-containing-a-json-file)
    + [7.2 Specify parameters when installing ONLYOFFICE Docs](#72-specify-parameters-when-installing-onlyoffice-docs)
  * [8. Add custom Fonts](#8-add-custom-fonts)
  * [9. Add Plugins](#9-add-plugins)
  * [10. Add custom dictionaries](#10-add-custom-dictionaries)
  * [11. Change interface themes](#11-change-interface-themes)
    + [11.1 Create a ConfigMap containing a json file](#111-create-a-configmap-containing-a-json-file)
    + [11.2 Specify parameters when installing ONLYOFFICE Docs](#112-specify-parameters-when-installing-onlyoffice-docs)
  * [12. Connecting Amazon S3 bucket as a cache to ONLYOFFICE Helm Docs](#12-connecting-amazon-s3-bucket-as-a-cache-to-onlyoffice-helm-docs)
- [Deploy ONLYOFFICE Docs](#deploy-onlyoffice-docs)
  * [1. Deploy the ONLYOFFICE Docs license](#1-deploy-the-onlyoffice-docs-license)
    + [1.1 Create secret](#11-create-secret)
    + [1.2 Specify parameters when installing ONLYOFFICE Docs](#12-specify-parameters-when-installing-onlyoffice-docs)
  * [2. Deploy ONLYOFFICE Docs](#2-deploy-onlyoffice-docs)
  * [3. Uninstall ONLYOFFICE Docs](#3-uninstall-onlyoffice-docs)
  * [4. Parameters](#4-parameters)
  * [5. Configuration and installation details](#5-configuration-and-installation-details)
  * [5.1 Example deployment (optional)](#51-example-deployment-optional)
  * [5.2 Metrics deployment (optional)](#52-metrics-deployment-optional)
  * [5.3 Expose ONLYOFFICE Docs](#53-expose-onlyoffice-docs)
    + [5.3.1 Expose ONLYOFFICE Docs via Service (HTTP Only)](#531-expose-onlyoffice-docs-via-service-http-only)
    + [5.3.2 Expose ONLYOFFICE Docs via Ingress](#532-expose-onlyoffice-docs-via-ingress)
    + [5.3.2.1 Installing F5 NGINX Ingress Controller](#5321-installing-f5-nginx-ingress-controller)
    + [5.3.2.2 Expose ONLYOFFICE Docs via HTTP](#5322-expose-onlyoffice-docs-via-http)
    + [5.3.2.3 Expose ONLYOFFICE Docs via HTTPS](#5323-expose-onlyoffice-docs-via-https)
    + [5.3.2.4 Expose ONLYOFFICE Docs via HTTPS using the Let's Encrypt certificate](#5324-expose-onlyoffice-docs-via-https-using-the-lets-encrypt-certificate)
    + [5.3.2.5 Expose ONLYOFFICE Docs on a virtual path](#5325-expose-onlyoffice-docs-on-a-virtual-path)
    + [5.3.3 Expose ONLYOFFICE Docs via Gateway API](#533-expose-onlyoffice-docs-via-gateway-api)
    + [5.3.3.1 Installing Gateway API CRDs and NGINX Gateway Fabric](#5331-installing-gateway-api-crds-and-nginx-gateway-fabric)
    + [5.3.3.2 Exposing ONLYOFFICE Docs via Gateway API (HTTP)](#5332-exposing-onlyoffice-docs-via-gateway-api-http)
    + [5.3.3.3 Exposing ONLYOFFICE Docs via Gateway API (HTTPS)](#5333-exposing-onlyoffice-docs-via-gateway-api-https)
    + [5.3.3.4 Expose ONLYOFFICE Docs via HTTPS using the Let's Encrypt certificate](#5334-expose-onlyoffice-docs-via-https-using-the-lets-encrypt-certificate)
    + [5.3.3.5 Expose ONLYOFFICE Docs on a virtual path](#5335-expose-onlyoffice-docs-on-a-virtual-path)
    + [5.3.4 Expose ONLYOFFICE Docs via route in OpenShift](#534-expose-onlyoffice-docs-via-route-in-openshift)
  * [5.4 Admin Panel deployment (optional)](#54-admin-panel-deployment-optional)
  * [6. Scale ONLYOFFICE Docs (optional)](#6-scale-onlyoffice-docs-optional) 
      + [6.1 Horizontal Pod Autoscaling](#61-horizontal-pod-autoscaling)
      + [6.2 Manual scaling](#62-manual-scaling) 
  * [7. Update ONLYOFFICE Docs](#7-update-onlyoffice-docs)
  * [8. Shutdown ONLYOFFICE Docs (optional)](#8-shutdown-onlyoffice-docs-optional)
  * [9. Update ONLYOFFICE Docs license (optional)](#9-update-onlyoffice-docs-license-optional)
  * [10. ONLYOFFICE Docs installation test (optional)](#10-onlyoffice-docs-installation-test-optional)
  * [11. Run Jobs in a private k8s cluster (optional)](#11-run-jobs-in-a-private-k8s-cluster-optional)
  * [12. Access to the info page (optional)](#12-access-to-the-info-page-optional)
- [Using Grafana to visualize metrics (optional)](#using-grafana-to-visualize-metrics-optional)
  * [1. Deploy Grafana](#1-deploy-grafana)
    + [1.1 Deploy Grafana without installing ready-made dashboards](#11-deploy-grafana-without-installing-ready-made-dashboards)
    + [1.2 Deploy Grafana with the installation of ready-made dashboards](#12-deploy-grafana-with-the-installation-of-ready-made-dashboards)
  * [2. Access to Grafana via Gateway or Ingress](#2-access-to-grafana-via-gateway-or-ingress)
  * [3. View gathered metrics in Grafana](#3-view-gathered-metrics-in-grafana)

## Requirements

- Kubernetes version no lower than 1.19+ or OpenShift version no lower than 3.11+
- A minimum of two worker nodes is required for the Kubernetes cluster
- Resources for the cluster hosts: 4 CPU \ 8 GB RAM min
- Kubectl is installed on the cluster management host
- Helm v3.15+ is installed on the cluster management host

## Introduction

- You must have a Kubernetes or OpenShift cluster installed. Please, checkout [the reference](https://kubernetes.io/docs/setup/) to set up Kubernetes. Please, checkout [the reference](https://docs.openshift.com/container-platform/4.7/installing/index.html) to setup OpenShift.
- Although installation is possible using the Kubernetes cluster version 1.19+, we recommend [using at least one of three latest minor release versions](https://kubernetes.io/releases/).
- You should also have a local configured copy of `kubectl`. See [this](https://kubernetes.io/docs/tasks/tools/install-kubectl/) guide how to install and configure `kubectl`.
- You should install Helm v3.15+. Please follow the instruction [here](https://helm.sh/docs/intro/install/) to install it.
- If you use OpenShift, you can use both `oc` and `kubectl` to manage deploy.
- If the installation of components external to ‘Docs’ is performed from Helm Chart in an OpenShift cluster, then it is recommended to install them from a user who has the `cluster-admin` role, in order to avoid possible problems with access rights. See [this](https://docs.openshift.com/container-platform/4.7/authentication/using-rbac.html) guide to add the necessary roles to the user.
- To install Docs into an OpenShift cluster, it may be necessary to grant a specific SecurityContextConstraints policy. This policy provides permission to run containers using a user with ID = 101 and ID = 1001. For more information, see [OPENSHIFT.md](./docs/OPENSHIFT.md) file.

## Recommended system requirements

The table below provides recommended system requirements depending on the number of simultaneous connections. These values are based on load testing results. Each worker node is expected to have **4 CPU** and **8 GiB RAM**.

The following resource requests and limits were used during testing:

**Proxy:**
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "4Gi"
    cpu: "4000m"
```

**Docservice:**
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "4Gi"
    cpu: "4000m"
```

**Converter:**
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "6Gi"
    cpu: "4000m"
```

| Connections | Cluster worker nodes | DS nodes | Docservice replicas | Converter replicas | Persistent Storage |
|:-----------:|:--------------------:|:--------:|:-------------------:|:------------------:|:------------------:|
| 500         | 2                    | 2        | 2                   | 2                  | 50Gi               |
| 1000        | 2                    | 2        | 3                   | 3                  | 100Gi              |
| 2000        | 3                    | 2        | 6                   | 6                  | 200Gi              |
| 5000        | 6                    | 5        | 15                  | 15                 | 500Gi              |
| 10000       | 11                   | 10       | 30                  | 30                 | 1000Gi             |

Note: For 2000 connections and above, dependencies (NFS, RabbitMQ, Redis, PostgreSQL) are deployed on a separate dedicated node. For fewer than 2000 connections, dependencies are co-located on the same nodes as ONLYOFFICE Docs.

## Deploy prerequisites

### 1. Add Helm repositories

```bash
$ helm repo add nfs-server-provisioner https://kubernetes-sigs.github.io/nfs-ganesha-server-and-external-provisioner
$ helm repo add onlyoffice https://download.onlyoffice.com/charts/stable
$ helm repo update
```

### 2. Install Persistent Storage

*If you want to use [Amazon S3 as a cache](#12-connecting-amazon-s3-bucket-as-a-cache-to-onlyoffice-helm-docs), please skip this step.*

Install NFS Server Provisioner

Note: When installing NFS Server Provisioner, Storage Classes - `NFS` is created. When installing into an OpenShift cluster, the user must have a role that allows you to create Storage Classes in the cluster. Read more [here](https://docs.openshift.com/container-platform/4.7/storage/dynamic-provisioning.html).

```bash
$ helm install nfs-server nfs-server-provisioner/nfs-server-provisioner \
  --set persistence.enabled=true \
  --set persistence.storageClass=PERSISTENT_STORAGE_CLASS \
  --set persistence.size=PERSISTENT_SIZE
```

- `PERSISTENT_STORAGE_CLASS` is a Persistent Storage Class available in your Kubernetes cluster.

  Persistent Storage Classes for different providers:
  - Amazon EKS: `gp2`
  - Digital Ocean: `do-block-storage`
  - IBM Cloud: Default `ibmc-file-bronze`. [More storage classes](https://cloud.ibm.com/docs/containers?topic=containers-file_storage)
  - Yandex Cloud: `yc-network-hdd` or `yc-network-ssd`. [More details](https://cloud.yandex.ru/docs/managed-kubernetes/operations/volumes/manage-storage-class)
  - minikube: `standard`

- `PERSISTENT_SIZE` is the total size of all Persistent Storages for the nfs Persistent Storage Class. You can express the size as a plain integer with one of these suffixes: `T`, `G`, `M`, `Ti`, `Gi`, `Mi`. For example: `9Gi`.

See more details about installing NFS Server Provisioner via Helm [here](https://github.com/kubernetes-sigs/nfs-ganesha-server-and-external-provisioner/tree/master/charts/nfs-server-provisioner).

Configure a Persistent Volume Claim

Note: The default `nfs` Persistent Volume Claim is 8Gi. You can change it in the [values.yaml](values.yaml) file in the `persistence.storageClass` and `persistence.size` section. It should be less than `PERSISTENT_SIZE` at least by about 5%. It's recommended to use 8Gi or more for persistent storage for every 100 active users of ONLYOFFICE Docs.

*The PersistentVolume type to be used for PVC placement must support Access Mode [ReadWriteMany](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes).*
*Also, PersistentVolume must have as the owner the user from whom the ONLYOFFICE Docs will be started. By default it is `ds` (101:101).*

Note: If you want to enable `WOPI`, please set the parameter `wopi.enabled=true`. In this case Persistent Storage must be connected to the cluster nodes with the disabled caching attributes for the mounted directory for the clients. For NFS Server Provisioner it can be achieved by adding `noac` (Also add `vers=4.1`, `retrans=2`, `timeo=30`) option to the parameter `storageClass.mountOptions`. Please find more information [here](https://github.com/kubernetes-sigs/nfs-ganesha-server-and-external-provisioner/blob/master/charts/nfs-server-provisioner/values.yaml#L83).

### 3. Deploy Message Broker

As a message broker, you can use RabbitMQ or ActiveMQ.

To install RabbitMQ to your cluster, you can use [this](./docs/DEPENDENCIES.md#deploy-rabbitmq) step.

### 4. Deploy Key-Value Datastore

As a key-value datastore, you can use Redis or Valkey.

To install Valkey to your cluster, you can use [this](./docs/DEPENDENCIES.md#deploy-valkey) step.

### 5. Deploy Database

As a database server, you can use PostgreSQL, MySQL, MariaDB, Oracle Database, Microsoft SQL Server or Dameng Database.

To install PostgreSQL to your cluster, you can use [this](./docs/DEPENDENCIES.md#deploy-postgresql-database) step.

### 6. Deploy StatsD exporter

*This step is optional. You can skip step [#6](#6-deploy-statsd-exporter) entirely if you don't want to run StatsD exporter*

#### 6.1 Add Helm repositories

```bash
$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
$ helm repo add kube-state-metrics https://kubernetes.github.io/kube-state-metrics
$ helm repo update
```

#### 6.2 Installing Prometheus

To install Prometheus to your cluster, run the following command:

```bash
$ helm install prometheus -f https://raw.githubusercontent.com/ONLYOFFICE/Kubernetes-Docs/master/sources/metrics/extraScrapeConfigs.yaml --version 29.36.1 prometheus-community/prometheus \
  --set server.global.scrape_interval=1m
```

Note: If you also want to add a scrape config to collect metrics from the dependencies installed according to the manual [DEPENDENCIES.md](./docs/DEPENDENCIES.md) then change the path to `https://raw.githubusercontent.com/ONLYOFFICE/Kubernetes-Docs/master/sources/metrics/extraScrapeConfigsWithDep.yaml`.

To change the scrape interval, specify the `server.global.scrape_interval` parameter.

See more details about installing Prometheus via Helm [here](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus).

#### 6.3 Installing StatsD exporter

To install StatsD exporter to your cluster, run the following command:

```bash
$ helm install statsd-exporter -f https://raw.githubusercontent.com/ONLYOFFICE/Kubernetes-Docs/master/sources/metrics/statsd-mapping.yaml --version 1.0.0 prometheus-community/prometheus-statsd-exporter \
  --set statsd.udpPort=8125 \
  --set statsd.tcpPort=8126 \
  --set statsd.eventFlushInterval=30000ms
```

The statsd-mapping.yaml file configures a ttl for the ds_coauth_connections metric. This metric is a per-pod gauge (labeled by replica), and without a ttl a series for a pod that no longer exists (e.g. after a rolling update) is never removed and keeps showing up in Grafana/Prometheus indefinitely. With the ttl set, the exporter drops a label combination once it hasn't received a fresh sample for that long. Adjust the ttl value in the file if you want stale replicas to expire faster or slower.
See more details about installing Prometheus StatsD exporter via Helm [here](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-statsd-exporter).

To allow the StatsD metrics in ONLYOFFICE Docs, follow step [5.2](#52-metrics-deployment-optional)

### 7. Make changes to Node-config configuration files

*This step is optional. You can skip step [#7](#7-make-changes-to-node-config-configuration-files) entirely if you don't need to make changes to the configuration files*

#### 7.1 Create a ConfigMap containing a json file

In order to create a ConfigMap from a file that contains the `local.json` structure, you need to run the following command:

```bash
$ kubectl create configmap local-config \
  --from-file=./local.json
```

Note: Any name can be used instead of `local-config`.

#### 7.2 Specify parameters when installing ONLYOFFICE Docs

When installing ONLYOFFICE Docs, specify the `extraConf.configMap=local-config` and `extraConf.filename=local.json` parameters

Note: If you need to add a configuration file after the ONLYOFFICE Docs is already installed, you need to execute step [7.1](#71-create-a-configmap-containing-a-json-file) 
and then run the `helm upgrade documentserver onlyoffice/docs --set extraConf.configMap=local-config --set extraConf.filename=local.json --no-hooks` command or 
`helm upgrade documentserver -f ./values.yaml onlyoffice/docs --no-hooks` if the parameters are specified in the `values.yaml` file.

### 8. Add custom Fonts

*This step is optional. You can skip step [#8](#8-add-custom-fonts) entirely if you don't need to add your fonts*

In order to add fonts to ONLYOFFICE Docs, you need to follow a number of steps. See more details [here](./docs/CUSTOM_RESOURCES.md#adding-custom-fonts).

### 9. Add Plugins

*This step is optional. You can skip step [#9](#9-add-plugins) entirely if you don't need to add plugins*

In order to add plugins to ONLYOFFICE Docs, you need to follow a number of steps. See more details [here](./docs/CUSTOM_RESOURCES.md#adding-custom-plugins).

You can also configure the [list of default plugins](./docs/CUSTOM_RESOURCES.md#disabling-default-plugins) displayed or remove them [completely](./docs/CUSTOM_RESOURCES.md#completely-disable-plugins-directory).

### 10. Add custom dictionaries

*This step is optional. You can skip step [#10](#10-add-custom-dictionaries) entirely if you don't need to add your dictionaries*

In order to add your custom dictionaries to ONLYOFFICE Docs, you need to follow a number of steps. See more details [here](./docs/CUSTOM_RESOURCES.md#adding-custom-dictionaries).

### 11. Change interface themes

*This step is optional. You can skip step [#11](#11-change-interface-themes) entirely if you don't need to change the interface themes*

#### 11.1 Create a ConfigMap containing a json file

To create a ConfigMap with a json file that contains the interface themes, you need to run the following command:

```bash
$ kubectl create configmap custom-themes \
  --from-file=./custom-themes.json
```

Note: Instead of `custom-themes` and `custom-themes.json` you can use any other names.

#### 11.2 Specify parameters when installing ONLYOFFICE Docs

When installing ONLYOFFICE Docs, specify the `extraThemes.configMap=custom-themes` and `extraThemes.filename=custom-themes.json` parameters.

Note: If you need to add interface themes after the ONLYOFFICE Docs is already installed, you need to execute step [11.1](#111-create-a-configmap-containing-a-json-file)
and then run the `helm upgrade documentserver onlyoffice/docs --set extraThemes.configMap=custom-themes --set extraThemes.filename=custom-themes.json --no-hooks` command or
`helm upgrade documentserver -f ./values.yaml onlyoffice/docs --no-hooks` if the parameters are specified in the `values.yaml` file.

### 12. Connecting Amazon S3 bucket as a cache to ONLYOFFICE Helm Docs
In order to connect Amazon S3 bucket as a cache, you need to [create](#7-make-changes-to-node-config-configuration-files) a configuration file or edit the existing one in accordance with [this guide](https://helpcenter.onlyoffice.com/ru/installation/docs-connect-amazon.aspx) and change the value of the parameter `persistence.storageS3` to `true`. 

## Deploy ONLYOFFICE Docs

### 1. Deploy the ONLYOFFICE Docs license

#### 1.1. Create secret

If you have a valid ONLYOFFICE Docs license, create a secret `license` from the file:

```
$ kubectl create secret generic [SECRET_LICENSE_NAME] --from-file=path/to/license.lic
```

- Where `SECRET_LICENSE_NAME` is the name of a future secret with a license

Note: The source license file name should be 'license.lic' because this name would be used as a field in the created secret.

Note: If the installation is performed without creating a secret with the existing license file, an empty secret `license` will be automatically created. For information on how to update an existing secret with a license, see [here](#9-update-onlyoffice-docs-license-optional).

#### 1.2. Specify parameters when installing ONLYOFFICE Docs

When installing ONLYOFFICE Docs, specify the `license.existingSecret=[SECRET_LICENSE_NAME]` parameter.

```
$ helm install documentserver onlyoffice/docs --set license.existingSecret=[SECRET_LICENSE_NAME]
```

Note: If you need to add license after the ONLYOFFICE Docs is already installed, you need to execute step [1.1](#11-create-secret) and then run the `helm upgrade documentserver onlyoffice/docs --set license.existingSecret=[SECRET_LICENSE_NAME] --no-hooks` command or `helm upgrade documentserver -f ./values.yaml onlyoffice/docs --no-hooks` if the parameters are specified in the `values.yaml` file.

### 2. Deploy ONLYOFFICE Docs

To deploy ONLYOFFICE Docs with the release name `documentserver`:

```bash
$ helm install documentserver onlyoffice/docs
```

The command deploys ONLYOFFICE Docs on the Kubernetes cluster in the default configuration. The [Parameters](#4-parameters) section lists the parameters that can be configured during installation.

Note: When installing ONLYOFFICE Docs in a private k8s cluster behind a Web proxy or with no internet access, see the [notes](#11-run-jobs-in-a-private-k8s-cluster-optional) below.

### 3. Uninstall ONLYOFFICE Docs

To uninstall/delete the `documentserver` deployment:

```bash
$ helm delete documentserver
```

Executing the `helm delete` command launches hooks, which perform some preparatory actions before completely deleting the ONLYOFFICE Docs, which include stopping the server, cleaning up the used PVC and database tables.
The default hook execution time is 300s. The execution time can be changed using `--timeout [time]`, for example:

```bash
$ helm delete documentserver --timeout 25m
```

Note: When deleting ONLYOFFICE Docs in a private k8s cluster behind a Web proxy or with no internet access, see the [notes](#11-run-jobs-in-a-private-k8s-cluster-optional) below.

If you want to delete the ONLYOFFICE Docs without any preparatory actions, run the following command:

```bash
$ helm delete documentserver --no-hooks
```

The `helm delete` command removes all the Kubernetes components associated with the chart and deletes the release.

### 4. Parameters

| Parameter                                                   | Description                                                                                                                                                                    | Default                                                                                   |
|-------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| `connections.dbType`                                        | The database type. Possible values are `postgres`, `mariadb`, `mysql`, `oracle`, `mssql` or `dameng`                                                                           | `postgres`                                                                                |
| `connections.dbHost`                                        | The IP address or the name of the Database host                                                                                                                                | `postgresql`                                                                              |
| `connections.dbUser`                                        | Database user                                                                                                                                                                  | `postgres`                                                                                |
| `connections.dbPort`                                        | Database server port number                                                                                                                                                    | `5432`                                                                                    |
| `connections.dbName`                                        | Name of the Database database the application will be connected with. The database must already exist                                                           | `postgres`                                                                                |
| `connections.dbSchema`                                      | Database schema in which the Docs tables are created. Used only if `connections.dbType` is `postgres`. Use a lowercase name without special characters. The database schema must already exist | `public`                                                                                |
| `connections.dbPassword`                                    | Database user password. If set to, it takes priority over the `connections.dbExistingSecret`                                                                                   | `""`                                                                                      |
| `connections.dbSecretKeyName`                               | The name of the key that contains the Database user password                                                                                                                   | `postgres-password`                                                                       |
| `connections.dbExistingSecret`                              | Name of existing secret to use for Database passwords. Must contain the key specified in `connections.dbSecretKeyName`                                                         | `postgresql`                                                                              |
| `connections.redisConnectorName`                            | Defines which connector to use to connect to Redis. If you need to connect to Redis Sentinel, set the value `ioredis`                                                          | `redis`                                                                                   |
| `connections.redistHost`                                    | The IP address or the name of the Redis host. Not used if the values are set in `connections.redisClusterNodes` and `connections.redisSentinelNodes`                           | `redis-master`                                                                            |
| `connections.redisPort`                                     | The Redis server port number. Not used if the values are set in `connections.redisClusterNodes` and `connections.redisSentinelNodes`                                           | `6379`                                                                                    |
| `connections.redisUser`                                     | The Redis [user](https://redis.io/docs/management/security/acl/) name. The value in this parameter overrides the value set in the `options` object in `local.json` if you add custom configuration file | `default`                                                        |
| `connections.redisDBNum`                                    | Number of the redis logical database to be [selected](https://redis.io/commands/select/). The value in this parameter overrides the value set in the `options` object in `local.json` if you add custom configuration file | `0`                                           |
| `connections.redisTLSEnabled`                               | Enables TLS for the connection to Redis Standalone. Not used if values are set in `connections.redisClusterNodes` or `connections.redisConnectorName` is set to `ioredis` | `false` |
| `connections.redisClusterNodes`                             | List of nodes in the Redis cluster. There is no need to specify every node in the cluster, 3 should be enough. You can specify multiple values. It must be specified in the `host:port` format | `[]`                                                                  |
| `connections.redisClusterTLSEnabled`                        | Enables TLS for the connection to the Redis cluster (`rediss://` scheme for root nodes and `socket.tls` for all cluster nodes). Used if `connections.redisClusterNodes` is set | `false`                                                                      |
| `connections.redisTLSVerify` | Defines whether the Redis server TLS certificate is verified. Used if `connections.redisTLSEnabled`, `connections.redisClusterTLSEnabled` or `connections.redisSentinelTLSEnabled` is set to `true` | `true` |
| `connections.redisPassword`                                 | The password set for the Redis account. If set to, it takes priority over the `connections.redisExistingSecret`. The value in this parameter overrides the value set in the `options` object in `local.json` if you add custom configuration file | `""`                   |
| `connections.redisSecretKeyName`                            | The name of the key that contains the Redis user password                                                                                                                      | `redis-password`                                                                          |
| `connections.redisExistingSecret`                           | Name of existing secret to use for Redis passwords. Must contain the key specified in `connections.redisSecretKeyName`. The password from this secret overrides password set in the `options` object in `local.json` | `redis`                                             |
| `connections.redisNoPass`                                   | Defines whether to use a Redis auth without a password. If the connection to Redis server does not require a password, set the value to `true`                                 | `false`                                                                                   |
| `connections.redisSentinelNodes`                            | List of Redis Sentinel Nodes. There is no need to specify every node, 3 should be enough. You can specify multiple values. It must be specified in the `host:port` format. Used if `connections.redisConnectorName` is set to `ioredis` | `[]`                             |
| `connections.redisSentinelGroupName`                        | Name of a group of Redis instances composed of a master and one or more slaves. Used if `connections.redisConnectorName` is set to `ioredis`                                   | `mymaster`                                                                                |
| `connections.redisSentinelTLSEnabled`                       | Enables TLS for the connection to Redis Sentinel nodes and to the master/replicas discovered via Sentinel. Used if `connections.redisConnectorName` is set to `ioredis` | `false` |
| `connections.redisSentinelExistingSecret`                   | Name of existing secret to use for Redis Sentinel password. Must contain the key specified in `connections.redisSentinelSecretKeyName`. The password from this secret overrides the value for the password set in the `iooptions` object in `local.json` | ""              |
| `connections.redisSentinelSecretKeyName`                    | The name of the key that contains the Redis Sentinel user password. If you set a password in `redisSentinelPassword`, a secret will be automatically created, the key name of which will be the value set here | `sentinel-password`                                       |
| `connections.redisSentinelUser` | The Redis Sentinel [user](https://redis.io/docs/management/security/acl/) name. Used if `connections.redisConnectorName` is set to `ioredis`. If not set, the connection to Redis Sentinel nodes is made without a user name | `""` |
| `connections.redisSentinelPassword`                         | The password set for the Redis Sentinel account. If set to, it takes priority over the `connections.redisSentinelExistingSecret`. The value in this parameter overrides the value set in the `iooptions` object in `local.json` | `""`                                     |
| `connections.redisSentinelNoPass`                           | Defines whether to use a Redis Sentinel auth without a password. If the connection to Redis Sentinel does not require a password, set the value to `true`                      | `true`                                                                                    |
| `connections.amqpType`                                      | Defines the AMQP server type. Possible values are `rabbitmq` or `activemq`                                                                                                     | `rabbitmq`                                                                                |
| `connections.amqpHost`                                      | The IP address or the name of the AMQP server                                                                                                                                  | `rabbitmq`                                                                                |
| `connections.amqpPort`                                      | The port for the connection to AMQP server                                                                                                                                     | `5672`                                                                                    |
| `connections.amqpVhost`                                     | The virtual host for the connection to AMQP server                                                                                                                             | `/`                                                                                       |
| `connections.amqpUser`                                      | The username for the AMQP server account                                                                                                                                       | `user`                                                                                    |
| `connections.amqpProto`                                     | The protocol for the connection to AMQP server                                                                                                                                 | `amqp`                                                                                    |
| `connections.amqpQueueType`                                 | The type of RabbitMQ queues used by Docs. Possible values are `classic` or `quorum`. `quorum` requires a RabbitMQ cluster and replicates queues across its nodes. Not used if `connections.amqpType` is `activemq` | `classic`                                                                                 |
| `connections.amqpPassword`                                  | AMQP server user password. If set to, it takes priority over the `connections.amqpExistingSecret`                                                                              | `""`                                                                                      |
| `connections.amqpSecretKeyName`                             | The name of the key that contains the AMQP server user password                                                                                                                | `rabbitmq-password`                                                                       |
| `connections.amqpExistingSecret`                            | The name of existing secret to use for AMQP server passwords. Must contain the key specified in `connections.amqpSecretKeyName`                                                | `rabbitmq`                                                                                |
| `persistence.existingClaim`                                 | Name of an existing PVC to use. If not specified, a PVC named "ds-files" will be created                                                                                       | `""`                                                                                      |
| `persistence.annotations`                                   | Defines annotations that will be additionally added to "ds-files" PVC. If set to, it takes priority over the `commonAnnotations`                                               | `{}`                                                                                      |
| `persistence.storageClass`                                  | PVC Storage Class for Onlyoffice Docs data and runtime config volumes                                                                                                          | `nfs`                                                                                     |
| `persistence.size`                                          | PVC Storage Request for ONLYOFFICE Docs volume                                                                                                                                 | `8Gi`                                                                                     |
| `persistence.storageS3`                                     | Defines whether S3 will be used as cache storage. Set to `true` if you will use S3 as cache storage                                                                            | `false`                                                                                   |
| `persistence.runtimeConfig.enabled`                         | Defines whether to use PVC and whether to mount it in containers                                                                                                               | `true`                                                                                    |
| `persistence.runtimeConfig.existingClaim`                   | The name of the existing PVC used to store the runtime config. If not specified, a PVC named "ds-runtime-config" will be created                                               | `""`                                                                                      |
| `persistence.runtimeConfig.annotations`                     | Defines annotations that will be additionally added to "ds-runtime-config" PVC. If set to, it takes priority over the `commonAnnotations`                                      | `{}`                                                                                      |
| `persistence.runtimeConfig.size`                            | PVC Storage Request for runtime config volume                                                                                                                                  | `1Gi`                                                                                     |
| `persistence.customResources.enabled`                       | Defines whether to use PVC and whether to mount it in a container in the Job `custom-resources`. The [use of this PVC](./docs/CUSTOM_RESOURCES.md) can be disabled if you only use `customPlugins.marketplace.enabled=false` or `customPlugins.defaultPlugins.list` or `customPlugins.defaultPlugins.enabled=false` | `true` |
| `persistence.customResources.existingClaim`                 | The name of the existing PVC used to store the custom resources. It is used if `customFonts.build` or `customDictionaries.build` or `customPlugins.build` is set to `true`     | `docs-custom-resources`                                                                   |
| `persistence.buffer.existingClaim`                          | The name of the existing PVC used to share generated files. If not specified, a PVC named "ds-buffer" will be created only during installation (`"helm.sh/hook": pre-install`). It is created and used if `customFonts.build` or `customDictionaries.build` or `customPlugins.build` is set to `true` | `""` |
| `persistence.buffer.annotations`                            | Defines annotations that will be additionally added to "ds-buffer" PVC. If set to, it takes priority over the `commonAnnotations`                                              | `{}`                                                                                      |
| `persistence.buffer.size`                                   | PVC Storage Request for generated files volume                                                                                                                                 | `5Gi`                                                                                     |
| `commonNameSuffix`                                          | The name that will be added to the name of all created resources as a suffix                                                                                                   | `""`                                                                                      |
| `namespaceOverride`                                         | The name of the namespace in which Onlyoffice Docs will be deployed. If not set, the name will be taken from `.Release.Namespace`                                              | `""`                                                                                      |
| `commonLabels`                                              | Defines labels that will be additionally added to all the deployed resources. You can also use `tpl` as the value for the key                                                  | `{}`                                                                                      |
| `commonMatchLabels`                                         | Defines stable labels that will be used in selector.matchLabels for all the deployed resources. Please use only immutable labels in this field                                 | `{}`                                                                                      |
| `commonAnnotations`                                         | Defines annotations that will be additionally added to all the deployed resources. You can also use `tpl` as the value for the key. Some resources may override the values specified here with their own | `{}`                                                            |
| `serviceAccount.create`                                     | Enable ServiceAccount creation                                                                                                                                                 | `false`                                                                                   |
| `serviceAccount.name`                                       | Name of the ServiceAccount to be used. If not set and `serviceAccount.create` is `true` the name will be taken from `.Release.Name` or `serviceAccount.create` is `false` the name will be "default" | `""`                                                                |
| `serviceAccount.annotations`                                | Map of annotations to add to the ServiceAccount. If set to, it takes priority over the `commonAnnotations`                                                                     | `{}`                                                                                      |
| `serviceAccount.automountServiceAccountToken`               | Enable auto mount of ServiceAccountToken on the serviceAccount created. Used only if `serviceAccount.create` is `true`                                                         | `true`                                                                                    |
| `license.existingSecret`                                    | Name of the existing secret that contains the license. Must contain the key `license.lic`                                                                                      | `""`                                                                                      |
| `license.existingClaim`                                     | Name of the existing PVC in which the license is stored. Must contain the file `license.lic`                                                                                   | `""`                                                                                      |
| `log.level`                                                 | Defines the type and severity of a logged event. Possible values are `ALL`, `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`, `MARK`, `OFF`                                  | `WARN`                                                                                    |
| `log.type`                                                  | Defines the format of a logged event. Possible values are `pattern`, `json`, `basic`, `coloured`, `messagePassThrough`, `dummy`                                                | `pattern`                                                                                 |
| `log.pattern`                                               | Defines the log [pattern](https://github.com/log4js-node/log4js-node/blob/master/docs/layouts.md#pattern-format) if `log.type=pattern`                                         | `[%d] [%p] %c - %.10000m`                                                                 |
| `wopi.enabled`                                              | Defines if `WOPI` is enabled. If the parameter is enabled, then caching attributes for the mounted directory (`PVC`) should be disabled for the client                         | `false`                                                                                   |
| `wopi.keys.generation`                                      | Defines whether to generate API keys                                                                                                                                           | `true`                                                                                    |
| `wopi.keys.newKeysExistingSecret`                           | Name of existing secret containing the WOPI keys. Must contain the keys `WOPI_PRIVATE_KEY`, `WOPI_PUBLIC_KEY`, `WOPI_MODULUS_KEY` and `WOPI_EXPONENT_KEY`. If not set, new keys will be generated and a secret will be created from them | `""`                            |
| `wopi.keys.oldKeysExistingSecret`                           | Name of existing secret containing the old WOPI keys. Must contain the keys `WOPI_PRIVATE_KEY_OLD`, `WOPI_PUBLIC_KEY_OLD`, `WOPI_MODULUS_KEY_OLD` and `WOPI_EXPONENT_KEY_OLD`. If not set, new keys will be generated and a secret will be created from them | `""`        |
| `metrics.enabled`                                           | Specifies the enabling StatsD for ONLYOFFICE Docs                                                                                                                              | `false`                                                                                   |
| `metrics.host`                                              | Defines StatsD listening host                                                                                                                                                  | `statsd-exporter-prometheus-statsd-exporter`                                              |
| `metrics.port`                                              | Defines StatsD listening port                                                                                                                                                  | `8125`                                                                                    |
| `metrics.prefix`                                            | Defines StatsD metrics prefix for backend services                                                                                                                             | `ds.`                                                                                     |
| `extraConf.configMap`                                       | The name of the ConfigMap containing the json file that override the default values                                                                                            | `""`                                                                                      |
| `extraConf.filename`                                        | The name of the json file that contains custom values. Must be the same as the `key` name in `extraConf.ConfigMap`                                                             | `local.json`                                                                              |
| `extraThemes.configMap`                                     | The name of the ConfigMap containing the json file that contains the interface themes                                                                                          | `""`                                                                                      |
| `extraThemes.filename`                                      | The name of the json file that contains custom interface themes. Must be the same as the `key` name in `extraThemes.configMap`                                                 | `custom-themes.json`                                                                      |
| `podAntiAffinity.type`                                      | Types of Pod antiaffinity. Allowed values: `soft` or `hard`                                                                                                                    | `soft`                                                                                    |
| `podAntiAffinity.topologyKey`                               | Node label key to match                                                                                                                                                        | `kubernetes.io/hostname`                                                                  |
| `podAntiAffinity.weight`                                    | Priority when selecting node. It is in the range from 1 to 100                                                                                                                 | `100`                                                                                     |
| `nodeSelector`                                              | Node labels for pods assignment. Each ONLYOFFICE Docs services can override the values specified here with its own                                                             | `{}`                                                                                      |
| `tolerations`                                               | Tolerations for pods assignment. Each ONLYOFFICE Docs services can override the values specified here with its own                                                             | `[]`                                                                                      |
| `imagePullSecrets`                                          | Container image registry secret name                                                                                                                                           | `""`                                                                                      |
| `requestFilteringAgent.allowPrivateIPAddress`               | Defines if it is allowed to connect private IP address or not. `requestFilteringAgent` parameters are used if JWT is disabled: `jwt.enabled=false`                             | `false`                                                                                   |
| `requestFilteringAgent.allowMetaIPAddress`                  | Defines if it is allowed to connect meta address or not                                                                                                                        | `false`                                                                                   |
| `requestFilteringAgent.allowIPAddressList`                  | Defines the list of IP addresses allowed to connect. This values are preferred than `requestFilteringAgent.denyIPAddressList`                                                  | `[]`                                                                                      |
| `requestFilteringAgent.denyIPAddressList`                   | Defines the list of IP addresses that are denied access                                                                                                                        | `[]`                                                                                      |
| `ipFilterRules`                                             | Defines the IP filter rules for ONLYOFFICE Docs (`services.CoAuthoring.ipfilter.rules`). Each rule has the format `allowed <address>` or `deny <address>`, where `<address>` is an IP address, a domain name or `*`. Example: `["allowed my.example.com", "allowed 192.168.1.1", "deny *"]`. If empty, the default rule `allowed *` is used | `[]`                                                                                      |
| `customFonts.build`                                         | Enables the addition of [custom Fonts](./docs/CUSTOM_RESOURCES.md#adding-custom-fonts). Fonts should be added to the "custom-k8s" subdirectory of the `persistence.customResources` PVC root | `false`                                                                          |
| `customDictionaries.build`                                  | Enables the addition of [custom Dictionaries](./docs/CUSTOM_RESOURCES.md#adding-custom-dictionaries)                                                                                | `false`                                                                                   |
| `customDictionaries.dictionarieNames`                       | Defines a list of subdirectories with the names of additional dictionaries. The names must match the names of the directories added to the root of the `persistence.customResources` PVC. It is executed if the `customDictionaries.build` is set to `true` | `[]`         |
| `customPlugins.build`                                       | Enables the addition of [custom Plugins](./docs/CUSTOM_RESOURCES.md#adding-custom-plugins)                                                                                          | `false`                                                                                   |
| `customPlugins.pluginNames`                                 | Defines a list of subdirectories with the names of additional plugins. The names must match the names of the directories added to the root of the `persistence.customResources` PVC. It is executed if the `customPlugins.build` is set to `true` | `[]`                   |
| `customPlugins.marketplace.enabled`                         | Defines whether the [Plugin Manager](./docs/CUSTOM_RESOURCES.md#disable-plugin-manager) will be added to the server and to the `Plugins` menu. It is executed if the `customPlugins.build` is set to `true`                       | `true`                                      |
| `customPlugins.defaultPlugins.enabled`                      | Defines whether [plugins](./docs/CUSTOM_RESOURCES.md#disable-all-default-plugins) will be installed on the server and in the `Plugins` menu. It is executed if the `customPlugins.build` is set to `true`                              | `true`                                 |
| `customPlugins.defaultPlugins.list`                         | Defines [which plugins](./docs/CUSTOM_RESOURCES.md#install-selected-default-plugins-only) from the default list will be installed on the server and in the `Plugins` menu. It is executed if the `customPlugins.build` is set to `true`          | `[]`                         |
| `customPlugins.emptyPluginsDir`                             | Defines whether a directory with plugins in containers will [contain files](./docs/CUSTOM_RESOURCES.md#completely-disable-plugins-directory), including service files. If set to `true`, an empty volume with the `emptyDir` type will be mapped  | `false`                     |
| `images.tag`                                                | Global image tag for all Onlyoffice Docs services and jobs                                                                                                                     | `10.0.5-1`                                                                                 |
| `images.registry`                                           | Global image registry for all Onlyoffice Docs services and jobs.                                                                                                               |  `""`                                                                                     |
| `docservice.annotations`                                    | Defines annotations that will be additionally added to Docservice Deployment. If set to, it takes priority over the `commonAnnotations`                                        | `{}`                                                                                      |
| `docservice.podAnnotations`                                 | Map of annotations to add to the Docservice deployment pods                                                                                                                    | `rollme: "{{ randAlphaNum 5 \| quote }}"`                                                 |
| `docservice.replicas`                                       | Docservice replicas quantity. If the `docservice.autoscaling.enabled` parameter is enabled, it is ignored. If the value is greater than `1` and the editors use HTTP long-polling instead of WebSocket, session persistence must be configured, see [here](./docs/SESSION_PERSISTENCE.md) | `2`                                                                                       |
| `docservice.updateStrategy.type`                            | Docservice deployment update strategy type                                                                                                                                     | `Recreate`                                                                                |
| `docservice.topologySpreadConstraints`                      | Pod [Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) for Docservice Pods. The value is evaluated as a template | `[]`                                                                                      |
| `docservice.customPodAntiAffinity`                          | Prohibiting the scheduling of Docservice Pods relative to other Pods containing the specified labels on the same node                                                          | `{}`                                                                                      |
| `docservice.podAffinity`                                    | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Docservice Pods scheduling by nodes relative to other Pods | `{}`                                                          |
| `docservice.nodeAffinity`                                   | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Docservice Pods scheduling by nodes                  | `{}`                                                                                      |
| `docservice.nodeSelector`                                   | Node labels for Docservice Pods assignment. If set to, it takes priority over the `nodeSelector`                                                                               | `{}`                                                                                      |
| `docservice.tolerations`                                    | Tolerations for Docservice Pods assignment. If set to, it takes priority over the `tolerations`                                                                                | `[]`                                                                                      |
| `docservice.terminationGracePeriodSeconds`                  | The time to terminate gracefully during which the Docservice Pod will have the `Terminating` status                                                                            | `30`                                                                                      |
| `docservice.hostAliases`                                    | Adds [additional entries](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) to the hosts file in the Docservice and Proxy containers                    | `[]`                                                                                      |
| `docservice.initContainers`                                 | Defines containers that run before docservice and proxy containers in the Docservice deployment pod. For example, a container that changes the owner of the PersistentVolume   | `[]`                                                                                      |
| `docservice.image.registry`                                 | Docservice container image registry. Takes priority over `images.registry`                                                                                                     | `""`                                                                                      |
| `docservice.image.repository`                               | Docservice container image repository. The repository has been consolidated to the common `onlyoffice/docs-cluster-de` image. The build of `onlyoffice/docs-docservice-de` is still ongoing to ensure compatibility.*                             | `onlyoffice/docs-cluster-de`                                                           |
| `docservice.image.tag`                                      | Docservice container image tag. If set to, it takes priority over the `images.tag`                                                                                             | `""`                                                                                      |
| `docservice.image.pullPolicy`                               | Docservice container image pull policy                                                                                                                                         | `IfNotPresent`                                                                            |
| `docservice.containerSecurityContext.enabled`               | Enable security context for the Docservice container                                                                                                                           | `false`                                                                                   |
| `docservice.lifecycleHooks`                                 | Defines the Docservice [container lifecycle hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks). It is used to trigger events to run at certain points in a container's lifecycle | `{}`                                                      |
| `docservice.resources.requests`                             | The requested resources for the Docservice container                                                                                                                           | `memory: "256Mi", cpu: "200m"`                                                                                      |
| `docservice.resources.limits`                               | The resources limits for the Docservice container                                                                                                                              | `memory: "6Gi", cpu: "4000m"`                                                                                      |
| `docservice.extraEnvVars`                                   | An array with extra env variables for the Docservice container                                                                                                                 | `[]`                                                                                      |
| `docservice.extraVolumes`                                   | An array with extra volumes for the Docservice Pod                                                                                                                             | `[]`                                                                                      |
| `docservice.extraVolumeMounts`                              | An array with extra volume mounts for the Docservice container                                                                                                                 | `[]`                                                                                      |
| `docservice.readinessProbe.enabled`                         | Enable readinessProbe for Docservice container                                                                                                                                 | `true`                                                                                    |
| `docservice.livenessProbe.enabled`                          | Enable livenessProbe for Docservice container                                                                                                                                  | `true`                                                                                    |
| `docservice.startupProbe.enabled`                           | Enable startupProbe for Docservice container                                                                                                                                   | `true`                                                                                    |
| `docservice.autoscaling.enabled`                            | Enable Docservice deployment autoscaling. If the editors use HTTP long-polling instead of WebSocket, session persistence must be configured, see [here](./docs/SESSION_PERSISTENCE.md) | `false`                                                                                   |
| `docservice.autoscaling.annotations`                        | Defines annotations that will be additionally added to Docservice deployment HPA. If set to, it takes priority over the `commonAnnotations`                                    | `{}`                                                                                      |
| `docservice.autoscaling.minReplicas`                        | Docservice deployment autoscaling minimum number of replicas                                                                                                                   | `2`                                                                                       |
| `docservice.autoscaling.maxReplicas`                        | Docservice deployment autoscaling maximum number of replicas                                                                                                                   | `4`                                                                                       |
| `docservice.autoscaling.targetCPU.enabled`                  | Enable autoscaling of Docservice deployment by CPU usage percentage                                                                                                            | `true`                                                                                    |
| `docservice.autoscaling.targetCPU.utilizationPercentage`    | Docservice deployment autoscaling target CPU percentage                                                                                                                        | `70`                                                                                      |
| `docservice.autoscaling.targetMemory.enabled`               | Enable autoscaling of Docservice deployment by memory usage percentage                                                                                                         | `false`                                                                                   |
| `docservice.autoscaling.targetMemory.utilizationPercentage` | Docservice deployment autoscaling target memory percentage                                                                                                                     | `70`                                                                                      |
| `docservice.autoscaling.customMetricsType`                  | Custom, additional or external autoscaling metrics for the Docservice deployment                                                                                               | `[]`                                                                                      |
| `docservice.autoscaling.behavior`                           | Configuring Docservice deployment scaling behavior policies for the `scaleDown` and `scaleUp` fields                                                                           | `{}`                                                                                      |
| `proxy.accessLog`                                           | Defines the nginx config [access_log](https://nginx.org/en/docs/http/ngx_http_log_module.html#access_log) format directive                                                     | `off`                                                                                     |
| `proxy.logFormat`                                           | Defines the [format](https://nginx.org/en/docs/http/ngx_http_log_module.html#log_format) of log entries using text and various variables                                       | `'$remote_addr - $remote_user [$time_local] "$request" ' '$status $body_bytes_sent "$http_referer" ' '"$http_user_agent" "$http_x_forwarded_for"'` |
| `proxy.gzipProxied`                                         | Defines the nginx config [gzip_proxied](https://nginx.org/en/docs/http/ngx_http_gzip_module.html#gzip_proxied) directive                                                       | `any`                                                                                     |
| `proxy.clientMaxBodySize`                                   | Defines the nginx config [client_max_body_size](https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size) directive                                       | `100m`                                                                                    |
| `proxy.workerConnections`                                   | Defines the nginx config [worker_connections](https://nginx.org/en/docs/ngx_core_module.html#worker_connections) directive                                                     | `4096`                                                                                    |
| `proxy.secureLinkSecret`                                    | Defines secret for the nginx config directive [secure_link_md5](https://nginx.org/en/docs/http/ngx_http_secure_link_module.html#secure_link_md5). If the value is empty, a random one will be generated, which will be used later in the upgrade. If a value is set, it will be used | `""` |
| `proxy.secureLinkExistingSecret`                            | Name of existing secret to use for secure_link. If set to, it takes priority over the `proxy.secureLinkSecret`                                                                 | `""`                                                                                      |
| `proxy.infoAllowedIP`                                       | Defines ip addresses for accessing the info page                                                                                                                               | `[]`                                                                                      |
| `proxy.infoAllowedUser`                                     | Defines user name for accessing the info page. If not set to, Nginx [Basic Authentication](https://nginx.org/en/docs/http/ngx_http_auth_basic_module.html) will not be applied to access the info page. For more details, see [here](#12-access-to-the-info-page-optional) | `""` |
| `proxy.infoAllowedPassword`                                 | Defines user password for accessing the info page. Used if `proxy.infoAllowedUser` is set. If the value is empty, a random one will be generated, which will be used later in the upgrade. If a value is set, it will be used | `""`                                       |
| `proxy.infoAllowedSecretKeyName`                            | The name of the key that contains the info auth user password. Used if `proxy.infoAllowedUser` is set                                                                          | `info-auth-password`                                                                      |
| `proxy.infoAllowedExistingSecret`                           | Name of existing secret to use for info auth password. Used if `proxy.infoAllowedUser` is set. Must contain the key specified in `proxy.infoAllowedSecretKeyName`. If set to, it takes priority over the `proxy.infoAllowedPassword` | `""`                                |
| `proxy.trustedProxies`                                      | Defines additional rules for the peers whose `X-Forwarded-*` headers are trusted by the Proxy container. Each rule has the format `<address> [1\|0]`, where `<address>` is an exact IP address or a regular expression starting with `~`, `1` trusts the peer (default) and `0` distrusts it. Example: `["~^203\.0\.113\. 1", "~^10\.0\. 0"]`. The rules take precedence over the default trusted ranges (loopback, private, CGNAT and IPv6 unique local addresses). See [Trusted proxies](https://github.com/ONLYOFFICE/Docker-Docs#trusted-proxies) | `[]` |
| `proxy.welcomePage.enabled`                                 | Defines whether the welcome page will be displayed                                                                                                                             | `true`                                                                                    |
| `proxy.image.registry`                                      | Docservice Proxy container image registry. Takes priority over `images.registry`                                                                                               |  `""`                                                                                     |
| `proxy.image.repository`                                    | Docservice Proxy container image repository. The repository has been consolidated to the common `onlyoffice/docs-cluster-de` image. The build of `onlyoffice/docs-proxy-de` is still ongoing to ensure compatibility.*                       | `onlyoffice/docs-cluster-de`                                                                |
| `proxy.image.tag`                                           | Docservice Proxy container image tag. If set to, it takes priority over the `images.tag`                                                                                       | `""`                                                                                      |
| `proxy.image.pullPolicy`                                    | Docservice Proxy container image pull policy                                                                                                                                   | `IfNotPresent`                                                                            |
| `proxy.containerSecurityContext.enabled`                    | Enable security context for the Proxy container                                                                                                                                | `false`                                                                                   |
| `proxy.lifecycleHooks`                                      | Defines the Proxy [container lifecycle hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks). It is used to trigger events to run at certain points in a container's lifecycle | `{}`                                                           |
| `proxy.resources.requests`                                  | The requested resources for the Proxy container                                                                                                                                | `memory: "256Mi", cpu: "100m"`                                                                                      |
| `proxy.resources.limits`                                    | The resources limits for the Proxy container                                                                                                                                   | `memory: "4Gi", cpu: "4000m"`                                                                                      |
| `proxy.extraEnvVars`                                        | An array with extra env variables for the Proxy container                                                                                                                      | `[]`                                                                                      |
| `proxy.extraVolumeMounts`                                   | An array with extra volume mounts for the Proxy container                                                                                                                      | `[]`                                                                                      |
| `proxy.readinessProbe.enabled`                              | Enable readinessProbe for  Proxy container                                                                                                                                     | `true`                                                                                    |
| `proxy.livenessProbe.enabled`                               | Enable livenessProbe for Proxy container                                                                                                                                       | `true`                                                                                    |
| `proxy.startupProbe.enabled`                                | Enable startupProbe for Proxy container                                                                                                                                        | `true`                                                                                    |
| `converter.annotations`                                     | Defines annotations that will be additionally added to Converter Deployment. If set to, it takes priority over the `commonAnnotations`                                         | `{}`                                                                                      |
| `converter.podAnnotations`                                  | Map of annotations to add to the Converter deployment pods                                                                                                                     | `rollme: "{{ randAlphaNum 5 \| quote }}"`                                                 |
| `converter.replicas`                                        | Converter replicas quantity. If the `converter.autoscaling.enabled` parameter is enabled, it is ignored                                                                        | `2`                                                                                       |
| `converter.updateStrategy.type`                             | Converter deployment update strategy type                                                                                                                                      | `Recreate`                                                                                |
| `converter.topologySpreadConstraints`                       | Pod [Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) for Converter Pods. The value is evaluated as a template | `[]`                                                                                      |
| `converter.customPodAntiAffinity`                           | Prohibiting the scheduling of Converter Pods relative to other Pods containing the specified labels on the same node                                                           | `{}`                                                                                      |
| `converter.podAffinity`                                     | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Converter Pods scheduling by nodes relative to other Pods | `{}`                                                           |
| `converter.nodeAffinity`                                    | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Converter Pods scheduling by nodes                   | `{}`                                                                                      |
| `converter.nodeSelector`                                    | Node labels for Converter Pods assignment. If set to, it takes priority over the `nodeSelector`                                                                                | `{}`                                                                                      |
| `converter.tolerations`                                     | Tolerations for Converter Pods assignment. If set to, it takes priority over the `tolerations`                                                                                 | `[]`                                                                                      |
| `converter.terminationGracePeriodSeconds`                   | The time to terminate gracefully during which the Converter Pod will have the `Terminating` status                                                                             | `30`                                                                                      |
| `converter.hostAliases`                                     | Adds [additional entries](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) to the hosts file in the Converter container                                | `[]`                                                                                      |
| `converter.initContainers`                                  | Defines containers that run before Converter container in the Converter deployment pod. For example, a container that changes the owner of the PersistentVolume                | `[]`                                                                                      |
| `converter.image.registry`                                  | Converter container image registry. Takes priority over `images.registry`                                                                                                      |  `""`                                                                                     |
| `converter.image.repository`                                | Converter container image repository. The repository has been consolidated to the common `onlyoffice/docs-cluster-de` image. The build of `onlyoffice/docs-converter-de` is still ongoing to ensure compatibility.*                              | `onlyoffice/docs-cluster-de`                                                            |
| `converter.image.tag`                                       | Converter container image tag. If set to, it takes priority over the `images.tag`                                                                                              | `""`                                                                                      |
| `converter.image.pullPolicy`                                | Converter container image pull policy                                                                                                                                          | `IfNotPresent`                                                                            |
| `converter.containerSecurityContext.enabled`                | Enable security context for the Converter container                                                                                                                            | `false`                                                                                   |
| `converter.lifecycleHooks`                                  | Defines the Converter [container lifecycle hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks). It is used to trigger events to run at certain points in a container's lifecycle | `{}`                                                       |
| `converter.resources.requests`                              | The requested resources for the Converter container                                                                                                                            | `memory: "256Mi", cpu: "200m"`                                                                                      |
| `converter.resources.limits`                                | The resources limits for the Converter container                                                                                                                               | `memory: "6Gi", cpu: "4000m"`                                                                                      |
| `converter.extraEnvVars`                                    | An array with extra env variables for the Converter container                                                                                                                  | `[]`                                                                                      |
| `converter.extraVolumes`                                    | An array with extra volumes for the Converter Pod                                                                                                                              | `[]`                                                                                      |
| `converter.extraVolumeMounts`                               | An array with extra volume mounts for the Converter container                                                                                                                  | `[]`                                                                                      |
| `converter.autoscaling.enabled`                             | Enable Converter deployment autoscaling                                                                                                                                        | `false`                                                                                   |
| `converter.autoscaling.annotations`                         | Defines annotations that will be additionally added to Converter deployment HPA. If set to, it takes priority over the `commonAnnotations`                                     | `{}`                                                                                      |
| `converter.autoscaling.minReplicas`                         | Converter deployment autoscaling minimum number of replicas                                                                                                                    | `2`                                                                                       |
| `converter.autoscaling.maxReplicas`                         | Converter deployment autoscaling maximum number of replicas                                                                                                                    | `16`                                                                                      |
| `converter.autoscaling.targetCPU.enabled`                   | Enable autoscaling of converter deployment by CPU usage percentage                                                                                                             | `true`                                                                                    |
| `converter.autoscaling.targetCPU.utilizationPercentage`     | Converter deployment autoscaling target CPU percentage                                                                                                                         | `70`                                                                                      |
| `converter.autoscaling.targetMemory.enabled`                | Enable autoscaling of Converter deployment by memory usage percentage                                                                                                          | `false`                                                                                   |
| `converter.autoscaling.targetMemory.utilizationPercentage`  | Converter deployment autoscaling target memory percentage                                                                                                                      | `70`                                                                                      |
| `converter.autoscaling.customMetricsType`                   | Custom, additional or external autoscaling metrics for the Converter deployment                                                                                                | `[]`                                                                                      |
| `converter.autoscaling.behavior`                            | Configuring Converter deployment scaling behavior policies for the `scaleDown` and `scaleUp` fields                                                                            | `{}`                                                                                      |
| `adminpanel.enabled`                                        | Enables Admin panel installation                                                                                                                                                 | `false`                                                                                 |
| `adminpanel.annotations`                                    | Defines annotations that will be additionally added to Admin panel Deployment. If set to, it takes priority over the `commonAnnotations`                                         | `{}`                                                                                    |
| `adminpanel.podAnnotations`                                 | Map of annotations to add to the Admin panel deployment pods                                                                                                                     | `rollme: "{{ randAlphaNum 5 \| quote }}"`                                               |
| `adminpanel.updateStrategy.type`                            | Admin panel StatefulSet update strategy type                                                                                                                                     | `RollingUpdate`                                                                         |
| `adminpanel.topologySpreadConstraints`                       | Pod [Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) for Adminpanel Pod. The value is evaluated as a template | `[]`                                                                                      |
| `adminpanel.customPodAntiAffinity`                          | Prohibiting the scheduling of Admin panel Pods relative to other Pods containing the specified labels on the same node                                                           | `{}`                                                                                    |
| `adminpanel.podAffinity`                                    | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Admin panel Pods scheduling by nodes relative to other Pods | `{}`                                                         |
| `adminpanel.nodeAffinity`                                   | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Admin panel Pods scheduling by nodes                   | `{}`                                                                                    |
| `adminpanel.nodeSelector`                                   | Node labels for Admin panel Pods assignment. If set to, it takes priority over the `nodeSelector`                                                                                | `{}`                                                                                    |
| `adminpanel.tolerations`                                    | Tolerations for Admin panel Pods assignment. If set to, it takes priority over the `tolerations`                                                                                 | `[]`                                                                                    |
| `adminpanel.terminationGracePeriodSeconds`                  | The time to terminate gracefully during which the Admin panel Pod will have the `Terminating` status                                                                             | `30`                                                                                    |
| `adminpanel.hostAliases`                                    | Adds [additional entries](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) to the hosts file in the Admin panel container                                | `[]`                                                                                    |
| `adminpanel.initContainers`                                 | Defines containers that run before Admin panel container in the Admin panel deployment pod. For example, a container that changes the owner of the PersistentVolume              | `[]`                                                                                    |
| `adminpanel.image.registry`                                 | Admin panel container image registry. Takes priority over `images.registry`                                                                                                      |  `""`                                                                                   |
| `adminpanel.image.repository`                               | Admin panel container image repository. The repository has been consolidated to the common `onlyoffice/docs-cluster-de` image. The build of `onlyoffice/docs-adminpanel-de` is still ongoing to ensure compatibility.*                              | `onlyoffice/docs-cluster-de`                                                         |
| `adminpanel.image.tag`                                      | Admin panel container image tag. If set to, it takes priority over the `images.tag`                                                                                              | `""`                                                                                    |
| `adminpanel.image.pullPolicy`                               | Admin panel container image pull policy                                                                                                                                          | `IfNotPresent`                                                                          |
| `adminpanel.containerSecurityContext.enabled`               | Enable security context for the Admin panel container                                                                                                                            | `false`                                                                                 |
| `adminpanel.lifecycleHooks`                                 | Defines the Admin panel [container lifecycle hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks). It is used to trigger events to run at certain points in a container's lifecycle | `{}`                                                     |
| `adminpanel.resources.requests`                             | The requested resources for the Admin panel container                                                                                                                            | `memory: "256Mi", cpu: "200m"`                                                                                    |
| `adminpanel.resources.limits`                               | The resources limits for the Admin panel container                                                                                                                               | `memory: "4Gi", cpu: "4000m"`                                                                                    |
| `adminpanel.extraEnvVars`                                   | An array with extra env variables for the Admin panel container                                                                                                                  | `[]`                                                                                    |
| `adminpanel.extraVolumes`                                   | An array with extra volumes for the Admin panel Pod                                                                                                                              | `[]`                                                                                    |
| `adminpanel.extraVolumeMounts`                              | An array with extra volume mounts for the Admin panel container                                                                                                                  | `[]`                                                                                    |
| `example.enabled`                                           | Enables the installation of Example                                                                                                                                            | `false`                                                                                   |
| `example.annotations`                                       | Defines annotations that will be additionally added to Example StatefulSet. If set to, it takes priority over the `commonAnnotations`                                          | `{}`                                                                                      |
| `example.podAnnotations`                                    | Map of annotations to add to the example pod                                                                                                                                   | `rollme: "{{ randAlphaNum 5 \| quote }}"`                                                 |
| `example.updateStrategy.type`                               | Example StatefulSet update strategy type                                                                                                                                       | `RollingUpdate`                                                                           |
| `example.topologySpreadConstraints`                       | Pod [Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) for Example Pod. The value is evaluated as a template | `[]`                                                                                      |
| `example.customPodAntiAffinity`                             | Prohibiting the scheduling of Example Pod relative to other Pods containing the specified labels on the same node                                                              | `{}`                                                                                      |
| `example.podAffinity`                                       | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Example Pod scheduling by nodes relative to other Pods | `{}`                                                              |
| `example.nodeAffinity`                                      | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Example Pod scheduling by nodes                      | `{}`                                                                                      |
| `example.nodeSelector`                                      | Node labels for Example Pods assignment. If set to, it takes priority over the `nodeSelector`                                                                                  | `{}`                                                                                      |
| `example.tolerations`                                       | Tolerations for Example Pods assignment. If set to, it takes priority over the `tolerations`                                                                                   | `[]`                                                                                      |
| `example.terminationGracePeriodSeconds`                     | The time to terminate gracefully during which the Example Pod will have the `Terminating` status                                                                               | `30`                                                                                      |
| `example.hostAliases`                                       | Adds [additional entries](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) to the hosts file in the Example container                                  | `[]`                                                                                      |
| `example.initContainers`                                    | Defines containers that run before Example container in the Pod                                                                                                                | `[]`                                                                                      |
| `example.image.registry`                                    | Example container image registry. Takes priority over `images.registry`                                                                                                        | `""`                                                                                      |
| `example.image.repository`                                  | Example container image name                                                                                                                                                   | `onlyoffice/docs-example`                                                                 |
| `example.image.tag`                                         | Example container image tag. If set to, it takes priority over the `images.tag`                                                                                                | `""`                                                                                      |
| `example.image.pullPolicy`                                  | Example container image pull policy                                                                                                                                            | `IfNotPresent`                                                                            |
| `example.containerSecurityContext.enabled`                  | Enable security context for the Example container                                                                                                                              | `false`                                                                                   |
| `example.dsUrl`                                             | ONLYOFFICE Docs external address. It should be changed only if it is necessary to check the operation of the conversion in Example (e.g. http://\<documentserver-address\>/)   | `/`                                                                                       |
| `example.resources.requests`                                | The requested resources for the Example container                                                                                                                              | `memory: "128Mi", cpu: "100m"`                                                                                      |
| `example.resources.limits`                                  | The resources limits for the Example container                                                                                                                                 | `memory: "4Gi", cpu: "4000m"`                                                                                      |
| `example.extraEnvVars`                                      | An array with extra env variables for the Example container                                                                                                                    | `[]`                                                                                      |
| `example.extraConf.configMap`                               | The name of the ConfigMap containing the json file that override the default values. See an example of creation [here](https://github.com/ONLYOFFICE/Kubernetes-Docs?tab=readme-ov-file#71-create-a-configmap-containing-a-json-file) | `""`                               |
| `example.extraConf.filename`                                | The name of the json file that contains custom values. Must be the same as the `key` name in `example.extraConf.ConfigMap`                                                     | `local.json`                                                                              |
| `example.extraVolumes`                                      | An array with extra volumes for the Example Pod                                                                                                                                | `[]`                                                                                      |
| `example.extraVolumeMounts`                                 | An array with extra volume mounts for the Example container                                                                                                                    | `[]`                                                                                      |
| `jwt.enabled`                                               | Specifies the enabling the JSON Web Token validation by the ONLYOFFICE Docs. Common for inbox and outbox requests                                                              | `true`                                                                                    |
| `jwt.secret`                                                | Defines the secret key to validate the JSON Web Token in the request to the ONLYOFFICE Docs. Common for inbox and outbox requests. If the value is empty, a random one will be generated, which will be used later in the upgrade. If a value is set, it will be used | `""` |
| `jwt.header`                                                | Defines the http header that will be used to send the JSON Web Token. Common for inbox and outbox requests                                                                     | `Authorization`                                                                           |
| `jwt.inBody`                                                | Specifies the enabling the token validation in the request body to the ONLYOFFICE Docs                                                                                         | `false`                                                                                   |
| `jwt.inbox`                                                 | JSON Web Token validation parameters for inbox requests only. If not specified, the values of the parameters of the common `jwt` are used                                      | `{}`                                                                                      |
| `jwt.outbox`                                                | JSON Web Token validation parameters for outbox requests only. If not specified, the values of the parameters of the common `jwt` are used                                     | `{}`                                                                                      |
| `jwt.existingSecret`                                        | The name of an existing secret containing variables for jwt. If not specified, a secret named `jwt` will be created                                                            | `""`                                                                                      |
| `service.existing`                                          | The name of an existing service for ONLYOFFICE Docs. If not specified, a service named `documentserver` will be created                                                        | `""`                                                                                      |
| `service.annotations`                                       | Map of annotations to add to the ONLYOFFICE Docs service. If set to, it takes priority over the `commonAnnotations`                                                            | `{}`                                                                                      |
| `service.type`                                              | ONLYOFFICE Docs service type                                                                                                                                                   | `ClusterIP`                                                                               |
| `service.port`                                              | ONLYOFFICE Docs service port                                                                                                                                                   | `8888`                                                                                    |
| `service.externalTrafficPolicy`                             | ONLYOFFICE Docs service [External Traffic Policy](https://kubernetes.io/docs/reference/networking/virtual-ips/#external-traffic-policy). Valid values are `Cluster` and `Local` | `Cluster`                                                                                  |
| `service.sessionAffinity`                                   | [Session Affinity](https://kubernetes.io/docs/reference/networking/virtual-ips/#session-affinity) for ONLYOFFICE Docs service. If not set, `None` will be set as the default value | `""`                                                                                  |
| `service.sessionAffinityConfig`                             | [Configuration](https://kubernetes.io/docs/reference/networking/virtual-ips/#session-stickiness-timeout) for ONLYOFFICE Docs service Session Affinity. Used if the `service.sessionAffinity` is set | `{}`                                                                 |
| `gateway.enabled`                                           | Enable the creation of a Gateway and HTTPRoute resources for the ONLYOFFICE Docs                                                                                                      | `false`                                                                                   |
| `gateway.external.parentRefs`                               | An array required to identify an existing Gateway(s) resource for routing. If it is specified, the chart does NOT create its own Gateway resource. The elements specified here will be added to the `spec.parentRefs` of the HTTPRoute resource being created  | `[]`                                                                                    |
| `gateway.annotations`                                       | Map of annotations to add to the Gateway and HTTPRoute resources. If set to, it takes priority over the `commonAnnotations`. You can also use `tpl` as the value for the key  | `{}`                                                                                      |
| `gateway.gatewayClassName`                                  | Name of the GatewayClass to use. For NGINX Gateway Fabric the default class name is `nginx`                                                                                    | `nginx`                                                                                   |
| `gateway.listeners.custom`                                  | Used to add custom listener settings. For example, to use the same Gateway resource for HTTPRoute routes from [other namespaces](https://gateway-api.sigs.k8s.io/docs/concepts/security/#1-route-binding) | `[]`                                                                                   |
| `gateway.ssl.enabled`                                       | Enable TLS termination on the Gateway HTTPS listener(s)                                                                                                                        | `false`                                                                                   |
| `gateway.ssl.secret`                                        | Name of the Kubernetes Secret that holds the TLS certificate. Used only when `gateway.ssl.enabled=true`. When `gateway.letsencrypt.enabled=true` this Secret is created and managed by cert-manager | `tls`                                                                |
| `gateway.ssl.secretNamespace`                               | If you want to use an existing secret located in a different Namespace and containing a certificate,specify here the Namespace name and the secret file name in `gateway.ssl.secret`. To do this, you must have created a corresponding [ReferenceGrant](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/) in the same Namespace as the secret | `""`                                                                 |
| `gateway.ssl.redirect.enabled`                              | Enable HTTP -> HTTPS [redirect](https://docs.nginx.com/nginx-gateway-fabric/traffic-management/https-termination/). For more information, see the comments in [values.yaml](values.yaml) in the `gateway.ssl.redirect` field             | `false`                                                                                   |
| `gateway.ssl.redirect.statusCode`                               | HTTP status code returned by the redirect | `301`                                                                 |
| `gateway.host`                                              | Hostname for the Gateway listener(s)                                                                                                                                           | `""`                                                                                      |
| `gateway.tenants`                                           | Multiple hostnames for multi-tenant deployments. For each tenant, a pair of listeners (HTTP + HTTPS if `gateway.ssl.enabled`) is created. Takes priority over `gateway.host` if non-empty. If `gateway.ssl.enabled=true`, the Secret named in `gateway.ssl.secret` contain a certificate that is valid for all listed hostnames (e.g. a SAN cert or wildcard) | `[]` |
| `gateway.pathType`                                          | Specifies the path type for the ONLYOFFICE Docs HTTPRoute. Allowed values are `Exact`, `PathPrefix` or `RegularExpression`                                                     | `PathPrefix`                                                                              |
| `gateway.path`                                              | Specifies the path under which ONLYOFFICE Docs will be available. `"/"` serves at the root, `"/ds"` serves under `/ds` and injects `X-Forwarded-Prefix: /ds`, `"^/ds/.*$"` matches as RegularExpression | `/`                                                                              |
| `gateway.forwardedHeaders.trustClient`                      | Pass the client's `X-Forwarded-Prefix` header to ONLYOFFICE Docs when `gateway.path` is `/`. If set to `false`, the header is removed from the request. Enable only if a trusted L7 proxy in front of the Gateway sets this header | `false` |
| `gateway.clientSettingsPolicy`                              | Map of directives applied to the HTTPRoute via NGF `ClientSettingsPolicy`. The directives specified here are rendered as-is into `spec`. See [NGF custom policies](https://docs.nginx.com/nginx-gateway-fabric/overview/custom-policies) and [client settings reference](https://docs.nginx.com/nginx-gateway-fabric/traffic-management/client-settings) | `body.maxSize: "100m"`        |
| `gateway.upstreamSettingsPolicy`                            | NGF [UpstreamSettingsPolicy](https://docs.nginx.com/nginx-gateway-fabric/traffic-management/upstream-settings) spec applied to the ONLYOFFICE Docs Service (e.g. load balancing method for session stickiness) | `{}` |
| `gateway.letsencrypt.enabled`                               | Enable [cert-manager](https://cert-manager.io/docs/usage/gateway/) `ClusterIssuer` for Let's Encrypt via Gateway API. Used if `gateway.enabled` is set to `true` and `gateway.external.parentRefs` is not specified. Requires cert-manager (v1.14+) with the Gateway API feature flag enabled (`config.enableGatewayAPI=true`) | `false`                                                          |
| `gateway.letsencrypt.clusterIssuerName`                     | Name of the generated ClusterIssuer                                                                                                                                            | `letsencrypt-prod-gw`                                                                     |
| `gateway.letsencrypt.email`                                 | Your email address used for ACME registration                                                                                                                                  | `""`                                                                                      |
| `gateway.letsencrypt.server`                                | The address of the Let's Encrypt server to which requests for certificates will be sent                                                                                        | `https://acme-v02.api.letsencrypt.org/directory`                                          |
| `gateway.letsencrypt.secretName`                            | Name of the Secret that stores the ACME account private key                                                                                                                    | `letsencrypt-prod-gw-private-key`                                                         |
| `ingress.enabled`                                           | Enable the creation of an ingress for the ONLYOFFICE Docs                                                                                                                      | `false`                                                                                   |
| `ingress.annotations`                                       | Map of annotations to add to the Ingress. If set to, it takes priority over the `commonAnnotations`                                                                            | `nginx.org/client-max-body-size: 100m`                                                    |
| `ingress.ingressClassName`                                  | Used to reference the IngressClass that should be used to implement this Ingress                                                                                               | `nginx`                                                                                   |
| `ingress.controllerName`                                    | Used to distinguish between controllers with the same IngressClassName but from different vendors                                                                              | `nginx-ingress`                                                                           |
| `ingress.host`                                              | Ingress hostname for the ONLYOFFICE Docs ingress                                                                                                                               | `""`                                                                                      |
| `ingress.tenants`                                           | Ingress hostnames if you need to use more than one name. For example, for multitenancy. If set to, it takes priority over the `ingress.host`. If `ingress.ssl.enabled` is set to `true`, it is assumed that the certificate for all specified domains is kept secret by `ingress.ssl.secret` | `[]` |
| `ingress.ssl.enabled`                                       | Enable ssl for the ONLYOFFICE Docs ingress                                                                                                                                     | `false`                                                                                   |
| `ingress.ssl.secret`                                        | Secret name for ssl to mount into the Ingress                                                                                                                                  | `tls`                                                                                     |
| `ingress.path`                                              | Specifies the path where ONLYOFFICE Docs will be available                                                                                                                     | `/`                                                                                       |
| `ingress.pathType`                                          | Specifies the path type for the ONLYOFFICE Docs ingress resource. Allowed values are `Exact`, `Prefix` or `ImplementationSpecific`                                             | `ImplementationSpecific`                                                                  |
| `ingress.forwardedHeaders.trustClient`                      | Pass the client's `X-Forwarded-Prefix` header to ONLYOFFICE Docs. If set to `false`, for `nginx-ingress` and `haproxytech` the header is removed from the request when `ingress.path` is `/`, and for `haproxytech` it is always set to `ingress.path` otherwise. Not used for `ingress-nginx`. Enable only if a trusted L7 proxy in front of the Ingress controller sets this header | `false` |
| `ingress.letsencrypt.enabled`                               | Enabling certificate request creation in Let's Encrypt. Used if `ingress.enabled` is set to `true`                                                                             | `false`                                                                                   |
| `ingress.letsencrypt.clusterIssuerName`                     | ClusterIssuer Name                                                                                                                                                             | `letsencrypt-prod`                                                                        |
| `ingress.letsencrypt.email`                                 | Your email address used for ACME registration                                                                                                                                  | `""`                                                                                      |
| `ingress.letsencrypt.server`                                | The address of the Let's Encrypt server to which requests for certificates will be sent                                                                                        | `https://acme-v02.api.letsencrypt.org/directory`                                          |
| `ingress.letsencrypt.secretName`                            | Name of a secret used to store the ACME account private key                                                                                                                    | `letsencrypt-prod-private-key`                                                            |
| `openshift.route.enabled`                                   | Enable the creation of an OpenShift Route for the ONLYOFFICE Docs                                                                                                              | `false`                                                                                   |
| `openshift.route.annotations`                               | Map of annotations to add to the OpenShift Route. If set to, it takes priority over the `commonAnnotations`                                                                    | `{}`                                                                                      |
| `openshift.route.host`                                      | OpenShift Route hostname for the ONLYOFFICE Docs route                                                                                                                         | `""`                                                                                      |
| `openshift.route.path`                                      | Specifies the path where ONLYOFFICE Docs will be available                                                                                                                     | `/`                                                                                       |
| `openshift.route.forwardedHeaders.trustClient`              | Pass the client's `X-Forwarded-Prefix` header to ONLYOFFICE Docs when `openshift.route.path` is `/`. If set to `false`, the header is removed from the request. Enable only if a trusted L7 proxy in front of the OpenShift router sets this header | `false` |
| `openshift.route.wildcardPolicy`                            | The policy for handling wildcard subdomains in the OpenShift Route. Allowed values are `None`, `Subdomain`                                                                     | `None`                                                                                    |
| `grafana.enabled`                                           | Enable the installation of resources required for the visualization of metrics in Grafana                                                                                      | `false`                                                                                   |
| `grafana.namespace`                                         | The name of the namespace in which RBAC components and Grafana resources will be deployed. If not set, the name will be taken from `namespaceOverride` if set, or .Release.Namespace | `""`                                                                                |
| `grafana.gateway.enabled`                                   | Enable the creation of an HTTPRoute rules for the Grafana. Used if you set `grafana.enabled` to `true` and want to use Gateway API to access Grafana | `false` |
| `grafana.ingress.enabled`                                   | Enable the creation of an ingress for the Grafana. Used if you set `grafana.enabled` to `true`. When `ingress.controllerName=ingress-nginx`: creates a separate Grafana Ingress resource. When `ingress.controllerName=nginx-ingress`: creates a `/grafana/` path in the main ONLYOFFICE Docs Ingress                                    | `false`                                                                                   |
| `grafana.ingress.annotations`                               | **Deprecated**. Map of annotations to add to Grafana Ingress. Only used when `ingress.controllerName=ingress-nginx`. Not used with F5 NGINX Ingress and Gateway API. If set to, it takes priority over the `commonAnnotations` | `nginx.ingress.kubernetes.io/proxy-body-size: 100m`                       |
| `grafana.dashboard.enabled`                                 | Enable the installation of ready-made Grafana dashboards. Used if you set `grafana.enabled` to `true`                                                                          | `false`                                                                                   |
| `grafana.dashboard.list`                                    | Defines the list of dashboards that will be added to Grafana. For more information, see the comments in [values.yaml](values.yaml) in the `grafana.dashboard.list` field       | `grafana.dashboard.list[].name, grafana.dashboard.list[].url`                             |
| `grafana.sidecar.datasources.label`                         | The label set on the `grafana-datasource` Secret. For more information, see the comments in [values.yaml](values.yaml) in the `grafana.sidecar` field                          | `grafana_datasource`                                                                      |
| `grafana.sidecar.datasources.labelValue`                    | The value of the label set on the `grafana-datasource` Secret. For more information, see the comments in [values.yaml](values.yaml) in the `grafana.sidecar` field             | `docs`                                                                                    |
| `grafana.sidecar.dashboards.label`                          | The label set on the `dashboard-*` ConfigMaps. For more information, see the comments in [values.yaml](values.yaml) in the `grafana.sidecar` field                             | `grafana_dashboard`                                                                       |
| `grafana.sidecar.dashboards.labelValue`                     | The value of the label set on the `dashboard-*` ConfigMaps. For more information, see the comments in [values.yaml](values.yaml) in the `grafana.sidecar` field                | `docs`                                                                                    |
| `podSecurityContext.enabled`                                | Enable security context for the pods                                                                                                                                           | `false`                                                                                   |
| `podSecurityContext.converter.fsGroup`                      | Defines the Group ID to which the owner and permissions for all files in volumes are changed when mounted in the Converter Pod                                                 | `101`                                                                                     |
| `podSecurityContext.docservice.fsGroup`                     | Defines the Group ID to which the owner and permissions for all files in volumes are changed when mounted in the Docservice Pod                                                | `101`                                                                                     |
| `podSecurityContext.jobs.fsGroup`                           | Defines the Group ID to which the owner and permissions for all files in volumes are changed when mounted in Pods created by Jobs                                              | `101`                                                                                     |
| `podSecurityContext.example.fsGroup`                        | Defines the Group ID to which the owner and permissions for all files in volumes are changed when mounted in the Example Pod                                                   | `1001`                                                                                    |
| `podSecurityContext.tests.fsGroup`                          | Defines the Group ID to which the owner and permissions for all files in volumes are changed when mounted in the Test Pod                                                      | `101`                                                                                     |
| `webProxy.enabled`                                          | Specify whether a Web proxy is used in your network to access the Pods of k8s cluster to the Internet                                                                          | `false`                                                                                   |
| `webProxy.http`                                             | Web Proxy address for `HTTP` traffic                                                                                                                                           | `http://proxy.example.com`                                                                |
| `webProxy.https`                                            | Web Proxy address for `HTTPS` traffic                                                                                                                                          | `https://proxy.example.com`                                                               |
| `webProxy.noProxy`                                          | Patterns for IP addresses or k8s services name or domain names that shouldn’t use the Web Proxy                                                                                | `localhost,127.0.0.1,docservice`                                                          |
| `upgrade.job.enabled`                                       | Enable the execution of job pre-upgrade before upgrading ONLYOFFICE Docs                                                                                                       | `true`                                                                                    |
| `upgrade.job.annotations`                                   | Defines annotations that will be additionally added to pre-upgrade Job. If set to, it takes priority over the `commonAnnotations`                                              | `{}`                                                                                      |
| `upgrade.job.podAnnotations`                                | Map of annotations to add to the pre-upgrade Pod                                                                                                                               | `{}`                                                                                      |
| `upgrade.job.customPodAntiAffinity`                         | Prohibiting the scheduling of pre-upgrade Job Pod relative to other Pods containing the specified labels on the same node                                                      | `{}`                                                                                      |
| `upgrade.job.podAffinity`                                   | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for pre-upgrade Job Pod scheduling by nodes relative to other Pods | `{}`                                                      |
| `upgrade.job.nodeAffinity`                                  | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for pre-upgrade Job Pod scheduling by nodes                  | `{}`                                                                                  |
| `upgrade.job.nodeSelector`                                  | Node labels for pre-upgrade Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                           | `{}`                                                                                      |
| `upgrade.job.tolerations`                                   | Tolerations for pre-upgrade Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                            | `[]`                                                                                      |
| `upgrade.job.initContainers`                                | Defines containers that run before pre-upgrade container in the Pod                                                                                                            | `[]`                                                                                      |
| `upgrade.job.image.registry`                                | Upgrade container image registry. Takes priority over `images.registry`                                                                                                        | `""`                                                                                      |
| `upgrade.job.image.repository`                              | Job by upgrade image repository                                                                                                                                                | `onlyoffice/docs-utils`                                                                   |
| `upgrade.job.image.tag`                                     | Job by upgrade image tag. If set to, it takes priority over the `images.tag`                                                                                                   | `""`                                                                                      |
| `upgrade.job.image.pullPolicy`                              | Job by upgrade image pull policy                                                                                                                                               | `IfNotPresent`                                                                            |
| `upgrade.job.containerSecurityContext.enabled`              | Enable security context for the pre-upgrade container                                                                                                                          | `false`                                                                                   |
| `upgrade.job.resources.requests`                            | The requested resources for the job pre-upgrade container                                                                                                                      | `{}`                                                                                      |
| `upgrade.job.resources.limits`                              | The resources limits for the job pre-upgrade container                                                                                                                         | `{}`                                                                                      |
| `upgrade.existingConfigmap.tblRemove.name`                  | The name of the existing ConfigMap that contains the sql file for deleting tables from the database                                                                            | `remove-db-scripts`                                                                       |
| `upgrade.existingConfigmap.tblRemove.keyName`               | The name of the sql file containing instructions for deleting tables from the database. Must be the same as the `key` name in `upgrade.existingConfigmap.tblRemove.name`       | `removetbl.sql`                                                                           |
| `upgrade.existingConfigmap.tblCreate.name`                  | The name of the existing ConfigMap that contains the sql file for craeting tables from the database                                                                            | `init-db-scripts`                                                                         |
| `upgrade.existingConfigmap.tblCreate.keyName`               | The name of the sql file containing instructions for creating tables from the database. Must be the same as the `key` name in `upgrade.existingConfigmap.tblCreate.name`       | `createdb.sql`                                                                            |
| `upgrade.existingConfigmap.dsStop`                          | The name of the existing ConfigMap that contains the ONLYOFFICE Docs upgrade script. If set, the four previous parameters are ignored. Must contain a key `stop.sh`            | `""`                                                                                      |
| `rollback.job.enabled`                                      | Enable the execution of job pre-rollback before rolling back ONLYOFFICE Docs                                                                                                   | `true`                                                                                    |
| `rollback.job.annotations`                                  | Defines annotations that will be additionally added to pre-rollback Job. If set to, it takes priority over the `commonAnnotations`                                             | `{}`                                                                                      |
| `rollback.job.podAnnotations`                               | Map of annotations to add to the pre-rollback Pod                                                                                                                              | `{}`                                                                                      |
| `rollback.job.customPodAntiAffinity`                        | Prohibiting the scheduling of pre-rollback Job Pod relative to other Pods containing the specified labels on the same node                                                     | `{}`                                                                                      |
| `rollback.job.podAffinity`                                  | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for pre-rollback Job Pod scheduling by nodes relative to other Pods | `{}`                                                     |
| `rollback.job.nodeAffinity`                                 | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for pre-rollback Job Pod scheduling by nodes             | `{}`                                                                                      |
| `rollback.job.nodeSelector`                                 | Node labels for pre-rollback Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                          | `{}`                                                                                      |
| `rollback.job.tolerations`                                  | Tolerations for pre-rollback Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                           | `[]`                                                                                      |
| `rollback.job.initContainers`                               | Defines containers that run before pre-rollback container in the Pod                                                                                                           | `[]`                                                                                      |
| `rollback.job.image.registry`                               | Rollback container image registry. Takes priority over `images.registry`                                                                                                       | `""`                                                                                      |
| `rollback.job.image.repository`                             | Job by rollback image repository                                                                                                                                               | `onlyoffice/docs-utils`                                                                   |
| `rollback.job.image.tag`                                    | Job by rollback image tag. If set to, it takes priority over the `images.tag`                                                                                                  | `""`                                                                                      |
| `rollback.job.image.pullPolicy`                             | Job by rollback image pull policy                                                                                                                                              | `IfNotPresent`                                                                            |
| `rollback.job.containerSecurityContext.enabled`             | Enable security context for the pre-rollback container                                                                                                                         | `false`                                                                                   |
| `rollback.job.resources.requests`                           | The requested resources for the job rollback container                                                                                                                         | `{}`                                                                                      |
| `rollback.job.resources.limits`                             | The resources limits for the job rollback container                                                                                                                            | `{}`                                                                                      |
| `rollback.existingConfigmap.tblRemove.name`                 | The name of the existing ConfigMap that contains the sql file for deleting tables from the database                                                                            | `remove-db-scripts`                                                                       |
| `rollback.existingConfigmap.tblRemove.keyName`              | The name of the sql file containing instructions for deleting tables from the database. Must be the same as the `key` name in `rollback.existingConfigmap.tblRemove.name`      | `removetbl.sql`                                                                           |
| `rollback.existingConfigmap.tblCreate.name`                 | The name of the existing ConfigMap that contains the sql file for craeting tables from the database                                                                            | `init-db-scripts`                                                                         |
| `rollback.existingConfigmap.tblCreate.keyName`              | The name of the sql file containing instructions for creating tables from the database. Must be the same as the `key` name in `rollback.existingConfigmap.tblCreate.name`      | `createdb.sql`                                                                            |
| `rollback.existingConfigmap.dsStop`                         | The name of the existing ConfigMap that contains the ONLYOFFICE Docs rollback script. If set, the four previous parameters are ignored. Must contain a key `stop.sh`           | `""`                                                                                      |
| `delete.job.enabled`                                        | Enable the execution of job pre-delete before deleting ONLYOFFICE Docs                                                                                                         | `true`                                                                                    |
| `delete.job.annotations`                                    | Defines annotations that will be additionally added to pre-delete Job. If set to, it takes priority over the `commonAnnotations`                                               | `{}`                                                                                      |
| `delete.job.podAnnotations`                                 | Map of annotations to add to the pre-delete Pod                                                                                                                                | `{}`                                                                                      |
| `delete.job.customPodAntiAffinity`                          | Prohibiting the scheduling of pre-delete Job Pod relative to other Pods containing the specified labels on the same node                                                       | `{}`                                                                                      |
| `delete.job.podAffinity`                                    | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for pre-delete Job Pod scheduling by nodes relative to other Pods | `{}`                                                       |
| `delete.job.nodeAffinity`                                   | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for pre-delete Job Pod scheduling by nodes               | `{}`                                                                                      |
| `delete.job.nodeSelector`                                   | Node labels for pre-delete Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                            | `{}`                                                                                      |
| `delete.job.tolerations`                                    | Tolerations for pre-delete Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                             | `[]`                                                                                      |
| `delete.job.initContainers`                                 | Defines containers that run before pre-delete container in the Pod                                                                                                             | `[]`                                                                                      |
| `delete.job.image.registry`                                 | Delete container image registry. Takes priority over `images.registry`                                                                                                         | `""`                                                                                      |
| `delete.job.image.repository`                               | Job by delete image repository                                                                                                                                                 | `onlyoffice/docs-utils`                                                                   |
| `delete.job.image.tag`                                      | Job by delete image tag. If set to, it takes priority over the `images.tag`                                                                                                    | `""`                                                                                      |
| `delete.job.image.pullPolicy`                               | Job by delete image pull policy                                                                                                                                                | `IfNotPresent`                                                                            |
| `delete.job.containerSecurityContext.enabled`               | Enable security context for the pre-delete container                                                                                                                           | `false`                                                                                   |
| `delete.job.resources.requests`                             | The requested resources for the job delete container                                                                                                                           | `{}`                                                                                      |
| `delete.job.resources.limits`                               | The resources limits for the job delete container                                                                                                                              | `{}`                                                                                      |
| `delete.existingConfigmap.tblRemove.name`                   | The name of the existing ConfigMap that contains the sql file for deleting tables from the database                                                                            | `remove-db-scripts`                                                                       |
| `delete.existingConfigmap.tblRemove.keyName`                | The name of the sql file containing instructions for deleting tables from the database. Must be the same as the `key` name in `delete.existingConfigmap.tblRemove.name`        | `removetbl.sql`                                                                           |
| `delete.existingConfigmap.dsStop`                           | The name of the existing ConfigMap that contains the ONLYOFFICE Docs delete script. If set, the two previous parameters are ignored. Must contain a key `stop.sh`              | `""`                                                                                      |
| `install.job.enabled`                                       | Enable the execution of job pre-install before installing ONLYOFFICE Docs                                                                                                      | `true`                                                                                    |
| `install.job.annotations`                                   | Defines annotations that will be additionally added to pre-install Job. If set to, it takes priority over the `commonAnnotations`                                              | `{}`                                                                                      |
| `install.job.podAnnotations`                                | Map of annotations to add to the pre-install Pod                                                                                                                               | `{}`                                                                                      |
| `install.job.customPodAntiAffinity`                         | Prohibiting the scheduling of pre-install Job Pod relative to other Pods containing the specified labels on the same node                                                      | `{}`                                                                                      |
| `install.job.podAffinity`                                   | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for pre-install Job Pod scheduling by nodes relative to other Pods | `{}`                                                      |
| `install.job.nodeAffinity`                                  | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for pre-install Job Pod scheduling by nodes              | `{}`                                                                                      |
| `install.job.nodeSelector`                                  | Node labels for pre-install Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                           | `{}`                                                                                      |
| `install.job.tolerations`                                   | Tolerations for pre-install Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                            | `[]`                                                                                      |
| `install.job.initContainers`                                | Defines containers that run before pre-install container in the Pod                                                                                                            | `[]`                                                                                      |
| `install.job.image.registry`                                | Pre-install container image registry. Takes priority over `images.registry`                                                                                                    | `""`                                                                                      |
| `install.job.image.repository`                              | Job by pre-install ONLYOFFICE Docs image repository                                                                                                                            | `onlyoffice/docs-utils`                                                                   |
| `install.job.image.tag`                                     | Job by pre-install ONLYOFFICE Docs image tag. If set to, it takes priority over the `images.tag`                                                                               | `""`                                                                                      |
| `install.job.image.pullPolicy`                              | Job by pre-install ONLYOFFICE Docs image pull policy                                                                                                                           | `IfNotPresent`                                                                            |
| `install.job.containerSecurityContext.enabled`              | Enable security context for the pre-install container                                                                                                                          | `false`                                                                                   |
| `install.job.resources.requests`                            | The requested resources for the job pre-install container                                                                                                                      | `{}`                                                                                      |
| `install.job.resources.limits`                              | The resources limits for the job pre-install container                                                                                                                         | `{}`                                                                                      |
| `install.existingConfigmap.tblCreate.name`                  | The name of the existing ConfigMap that contains the sql file for craeting tables from the database                                                                            | `init-db-scripts`                                                                         |
| `install.existingConfigmap.tblCreate.keyName`               | The name of the sql file containing instructions for creating tables from the database. Must be the same as the `key` name in `install.existingConfigmap.tblCreate.name`       | `createdb.sql`                                                                            |
| `install.existingConfigmap.initdb`                          | The name of the existing ConfigMap that contains the initdb script. If set, the two previous parameters are ignored. Must contain a key `initdb.sh`                            | `""`                                                                                      |
| `clearCache.job.enabled`                                    | Enable the execution of job Clear Cache after upgrading ONLYOFFICE Docs. Job by Clear Cache has a `post-upgrade` hook executes after any resources have been upgraded in Kubernetes. He clears the Cache directory | `true`                                                |
| `clearCache.job.annotations`                                | Defines annotations that will be additionally added to Clear Cache Job. If set to, it takes priority over the `commonAnnotations`                                              | `{}`                                                                                      |
| `clearCache.job.podAnnotations`                             | Map of annotations to add to the Clear Cache Pod                                                                                                                               | `{}`                                                                                      |
| `clearCache.job.customPodAntiAffinity`                      | Prohibiting the scheduling of Clear Cache Job Pod relative to other Pods containing the specified labels on the same node                                                      | `{}`                                                                                      |
| `clearCache.job.podAffinity`                                | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Clear Cache Job Pod scheduling by nodes relative to other Pods | `{}`                                                      |
| `clearCache.job.nodeAffinity`                               | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Clear Cache Job Pod scheduling by nodes              | `{}`                                                                                      |
| `clearCache.job.nodeSelector`                               | Node labels for Clear Cache Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                           | `{}`                                                                                      |
| `clearCache.job.tolerations`                                | Tolerations for Clear Cache Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                            | `[]`                                                                                      |
| `clearCache.job.initContainers`                             | Defines containers that run before Clear Cache container in the Pod                                                                                                            | `[]`                                                                                      |
| `clearCache.job.image.registry`                             | Clear Cache container image registry. Takes priority over `images.registry`                                                                                                    | `""`                                                                                      |
| `clearCache.job.image.repository`                           | Job by Clear Cache ONLYOFFICE Docs image repository                                                                                                                            | `onlyoffice/docs-utils`                                                                   |
| `clearCache.job.image.tag`                                  | Job by Clear Cache ONLYOFFICE Docs image tag. If set to, it takes priority over the `images.tag`                                                                               | `""`                                                                                      |
| `clearCache.job.image.pullPolicy`                           | Job by Clear Cache ONLYOFFICE Docs image pull policy                                                                                                                           | `IfNotPresent`                                                                            |
| `clearCache.job.containerSecurityContext.enabled`           | Enable security context for the Clear Cache container                                                                                                                          | `false`                                                                                   |
| `clearCache.job.resources.requests`                         | The requested resources for the job Clear Cache container                                                                                                                      | `{}`                                                                                      |
| `clearCache.job.resources.limits`                           | The resources limits for the job Clear Cache container                                                                                                                         | `{}`                                                                                      |
| `clearCache.existingConfigmap.name`                         | The name of the existing ConfigMap that contains the clears the Cache directory custom script. If set, the default configmap will not be created                               | `""`                                                                                      |
| `clearCache.existingConfigmap.keyName`                      | The name of the script containing instructions for clears the Cache directory. Must be the same as the `key` name in `clearCache.existingConfigmap.name` if a custom script is used       | `clearCache.sh`                                                                |
| `grafanaDashboard.job.annotations`                          | Defines annotations that will be additionally added to Grafana Dashboard Job. If set to, it takes priority over the `commonAnnotations`                                        | `{}`                                                                                      |
| `grafanaDashboard.job.podAnnotations`                       | Map of annotations to add to the Grafana Dashboard Pod                                                                                                                         | `{}`                                                                                      |
| `grafanaDashboard.job.customPodAntiAffinity`                | Prohibiting the scheduling of Grafana Dashboard Job Pod relative to other Pods containing the specified labels on the same node                                                | `{}`                                                                                      |
| `grafanaDashboard.job.podAffinity`                          | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Grafana Dashboard Job Pod scheduling by nodes relative to other Pods | `{}`                                                |
| `grafanaDashboard.job.nodeAffinity`                         | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Grafana Dashboard Job Pod scheduling by nodes        | `{}`                                                                                      |
| `grafanaDashboard.job.nodeSelector`                         | Node labels for Grafana Dashboard Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                     | `{}`                                                                                      |
| `grafanaDashboard.job.tolerations`                          | Tolerations for Grafana Dashboard Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                      | `[]`                                                                                      |
| `grafanaDashboard.job.initContainers`                       | Defines containers that run before Grafana Dashboard container in the Pod                                                                                                      | `[]`                                                                                      |
| `grafanaDashboard.job.image.registry`                       | Grafana Dashboard container image registry. Takes priority over `images.registry`                                                                                              | `""`                                                                                      |
| `grafanaDashboard.job.image.repository`                     | Job by Grafana Dashboard ONLYOFFICE Docs image repository                                                                                                                      | `onlyoffice/docs-utils`                                                                   |
| `grafanaDashboard.job.image.tag`                            | Job by Grafana Dashboard ONLYOFFICE Docs image tag. If set to, it takes priority over the `images.tag`                                                                         | `""`                                                                                      |
| `grafanaDashboard.job.image.pullPolicy`                     | Job by Grafana Dashboard ONLYOFFICE Docs image pull policy                                                                                                                     | `IfNotPresent`                                                                            |
| `grafanaDashboard.job.containerSecurityContext.enabled`     | Enable security context for the Grafana Dashboard container                                                                                                                    | `false`                                                                                   |
| `grafanaDashboard.job.resources.requests`                   | The requested resources for the job Grafana Dashboard container                                                                                                                | `{}`                                                                                      |
| `grafanaDashboard.job.resources.limits`                     | The resources limits for the job Grafana Dashboard container                                                                                                                   | `{}`                                                                                      |
| `wopiKeysGeneration.job.annotations`                        | Defines annotations that will be additionally added to Wopi Keys Generation Job. If set to, it takes priority over the `commonAnnotations`                                     | `{}`                                                                                      |
| `wopiKeysGeneration.job.podAnnotations`                     | Map of annotations to add to the Wopi Keys Generation Pod                                                                                                                      | `{}`                                                                                      |
| `wopiKeysGeneration.job.customPodAntiAffinity`              | Prohibiting the scheduling of Wopi Keys Generation Job Pod relative to other Pods containing the specified labels on the same node                                             | `{}`                                                                                      |
| `wopiKeysGeneration.job.podAffinity`                        | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Wopi Keys Generation Job Pod scheduling by nodes relative to other Pods | `{}`                                                |
| `wopiKeysGeneration.job.nodeAffinity`                       | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Wopi Keys Generation Job Pod scheduling by nodes     | `{}`                                                                                      |
| `wopiKeysGeneration.job.nodeSelector`                       | Node labels for Wopi Keys Generation Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                  | `{}`                                                                                      |
| `wopiKeysGeneration.job.tolerations`                        | Tolerations for Wopi Keys Generation Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                   | `[]`                                                                                      |
| `wopiKeysGeneration.job.initContainers`                     | Defines containers that run before Wopi Keys Generation container in the Pod                                                                                                   | `[]`                                                                                      |
| `wopiKeysGeneration.job.image.registry`                     | Wopi Keys Generation container image registry. Takes priority over `images.registry`                                                                                           | `""`                                                                                      |
| `wopiKeysGeneration.job.image.repository`                   | Job by Wopi Keys Generation ONLYOFFICE Docs image repository                                                                                                                   | `onlyoffice/docs-utils`                                                                   |
| `wopiKeysGeneration.job.image.tag`                          | Job by Wopi Keys Generation ONLYOFFICE Docs image tag. If set to, it takes priority over the `images.tag`                                                                      | `""`                                                                                      |
| `wopiKeysGeneration.job.image.pullPolicy`                   | Job by Wopi Keys Generation ONLYOFFICE Docs image pull policy                                                                                                                  | `IfNotPresent`                                                                            |
| `wopiKeysGeneration.job.containerSecurityContext.enabled`   | Enable security context for the Wopi Keys Generation container                                                                                                                 | `false`                                                                                   |
| `wopiKeysGeneration.job.resources.requests`                 | The requested resources for the job Wopi Keys Generation container                                                                                                             | `{}`                                                                                      |
| `wopiKeysGeneration.job.resources.limits`                   | The resources limits for the job Wopi Keys Generation container                                                                                                                | `{}`                                                                                      |
| `wopiKeysDeletion.job.enabled `                             | Enable the execution of Wopi Keys Deletion job before deleting ONLYOFFICE Docs. He removes the WOPI secrets generated automatically. It is executed if `wopi.keys.generation` and `wopiKeysDeletion.job.enabled` are set to `true` | `true`                                |
| `wopiKeysDeletion.job.annotations`                          | Defines annotations that will be additionally added to Wopi Keys Deletion Job. If set to, it takes priority over the `commonAnnotations`                                       | `{}`                                                                                      |
| `wopiKeysDeletion.job.podAnnotations`                       | Map of annotations to add to the Wopi Keys Deletion Pod                                                                                                                        | `{}`                                                                                      |
| `wopiKeysDeletion.job.customPodAntiAffinity`                | Prohibiting the scheduling of Wopi Keys Deletion Job Pod relative to other Pods containing the specified labels on the same node                                               | `{}`                                                                                      |
| `wopiKeysDeletion.job.podAffinity`                          | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Wopi Keys Deletion Job Pod scheduling by nodes relative to other Pods | `{}`                                               |
| `wopiKeysDeletion.job.nodeAffinity`                         | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Wopi Keys Deletion Job Pod scheduling by nodes       | `{}`                                                                                      |
| `wopiKeysDeletion.job.nodeSelector`                         | Node labels for Wopi Keys Deletion Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                    | `{}`                                                                                      |
| `wopiKeysDeletion.job.tolerations`                          | Tolerations for Wopi Keys Deletion Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                     | `[]`                                                                                      |
| `wopiKeysDeletion.job.initContainers`                       | Defines containers that run before Wopi Keys Deletion container in the Pod                                                                                                     | `[]`                                                                                      |
| `wopiKeysDeletion.job.image.registry`                       | Wopi Keys Deletion container image registry. Takes priority over `images.registry`                                                                                             | `""`                                                                                      |
| `wopiKeysDeletion.job.image.repository`                     | Job by Wopi Keys Deletion ONLYOFFICE Docs image repository                                                                                                                     | `onlyoffice/docs-utils`                                                                   |
| `wopiKeysDeletion.job.image.tag`                            | Job by Wopi Keys Deletion ONLYOFFICE Docs image tag. If set to, it takes priority over the `images.tag`                                                                        | `""`                                                                                      |
| `wopiKeysDeletion.job.image.pullPolicy`                     | Job by Wopi Keys Deletion ONLYOFFICE Docs image pull policy                                                                                                                    | `IfNotPresent`                                                                            |
| `wopiKeysDeletion.job.containerSecurityContext.enabled`     | Enable security context for the Wopi Keys Deletion container                                                                                                                   | `false`                                                                                   |
| `wopiKeysDeletion.job.resources.requests`                   | The requested resources for the job Wopi Keys Deletion container                                                                                                               | `{}`                                                                                      |
| `wopiKeysDeletion.job.resources.limits`                     | The resources limits for the job Wopi Keys Deletion container                                                                                                                  | `{}`                                                                                      |
| `customResources.job.annotations`                           | Defines annotations that will be additionally added to Custom Resources Job. If set to, it takes priority over the `commonAnnotations`                                         | `{}`                                                                                      |
| `customResources.job.podAnnotations`                        | Map of annotations to add to the Custom Resources Pod                                                                                                                          | `{}`                                                                                      |
| `customResources.job.customPodAntiAffinity`                 | Prohibiting the scheduling of Custom Resources Job Pod relative to other Pods containing the specified labels on the same node                                                 | `{}`                                                                                      |
| `customResources.job.podAffinity`                           | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Custom Resources Job Pod scheduling by nodes relative to other Pods | `{}`                                                 |
| `customResources.job.nodeAffinity`                          | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Custom Resources Job Pod scheduling by nodes         | `{}`                                                                                      |
| `customResources.job.nodeSelector`                          | Node labels for Custom Resources Job Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                      | `{}`                                                                                      |
| `customResources.job.tolerations`                           | Tolerations for Custom Resources Job Pod assignment. If set to, it takes priority over the `tolerations`                                                                       | `[]`                                                                                      |
| `customResources.job.initContainers`                        | Defines containers that run before Custom Resources container in the Pod                                                                                                       | `[]`                                                                                      |
| `customResources.job.image.registry`                        | Custom Resources container image registry. Takes priority over `images.registry`                                                                                               | `""`                                                                                      |
| `customResources.job.image.repository`                      | Job by Custom Resources ONLYOFFICE Docs image repository*                                                                                                                       | `onlyoffice/docs-cluster-de`                                                              |
| `customResources.job.image.tag`                             | Job by Custom Resources ONLYOFFICE Docs image tag. If set to, it takes priority over the `images.tag`                                                                          | `""`                                                                                      |
| `customResources.job.image.pullPolicy`                      | Job by Custom Resources ONLYOFFICE Docs image pull policy                                                                                                                      | `IfNotPresent`                                                                            |
| `customResources.job.containerSecurityContext.enabled`      | Enable security context for the Custom Resources container                                                                                                                     | `false`                                                                                   |
| `customResources.job.resources.requests`                    | The requested resources for the job Custom Resources container                                                                                                                 | `{}`                                                                                      |
| `customResources.job.resources.limits`                      | The resources limits for the job Custom Resources container                                                                                                                    | `{}`                                                                                      |
| `tests.enabled`                                             | Enable the resources creation necessary for ONLYOFFICE Docs launch testing and connected dependencies availability testing. These resources will be used when running the `helm test` command | `true`                                                                     |
| `tests.annotations`                                         | Defines annotations that will be additionally added to Test Pod. If set to, it takes priority over the `commonAnnotations`                                                     | `{}`                                                                                      |
| `tests.customPodAntiAffinity`                               | Prohibiting the scheduling of Test Pod relative to other Pods containing the specified labels on the same node                                                                 | `{}`                                                                                      |
| `tests.podAffinity`                                         | Defines [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) rules for Test Pod scheduling by nodes relative to other Pods | `{}`                                                                 |
| `tests.nodeAffinity`                                        | Defines [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) rules for Test Pod scheduling by nodes                         | `{}`                                                                                      |
| `tests.nodeSelector`                                        | Node labels for Test Pod assignment. If set to, it takes priority over the `nodeSelector`                                                                                      | `{}`                                                                                      |
| `tests.tolerations`                                         | Tolerations for Test Pod assignment. If set to, it takes priority over the `tolerations`                                                                                       | `[]`                                                                                      |
| `tests.initContainers`                                      | Defines containers that run before Test container in the Pod                                                                                                                   | `[]`                                                                                      |
| `tests.image.registry`                                      | Test container image registry. Takes priority over `images.registry`                                                                                                           | `""`                                                                                      |
| `tests.image.repository`                                    | Test container image name                                                                                                                                                      | `onlyoffice/docs-utils`                                                                   |
| `tests.image.tag`                                           | Test container image tag. If set to, it takes priority over the `images.tag`                                                                                                   | `""`                                                                                      |
| `tests.image.pullPolicy`                                    | Test container image pull policy                                                                                                                                               | `IfNotPresent`                                                                            |
| `tests.containerSecurityContext.enabled`                    | Enable security context for the Test container                                                                                                                                 | `false`                                                                                   |
| `tests.resources.requests`                                  | The requested resources for the test container                                                                                                                                 | `{}`                                                                                      |
| `tests.resources.limits`                                    | The resources limits for the test container                                                                                                                                    | `{}`                                                                                      |

* *Note: The prefix `-de` is specified in the value of the image repository, which means solution type. Possible options:
  - `-de`. For commercial Developer Edition
  - `-ee`. For commercial Enterprise Edition

  The default value of this parameter refers to the ONLYOFFICE Document Server Developer Edition. To learn more about this edition and compare it with other editions, please see the comparison table on [this page](https://github.com/ONLYOFFICE/DocumentServer#onlyoffice-docs-editions).

Specify each parameter using the `--set key=value[,key=value]` argument to helm install. For example,

```bash
$ helm install documentserver onlyoffice/docs --set gateway.enabled=true,gateway.ssl.enabled=true,gateway.host=docs.example.com
```

This command gives expose ONLYOFFICE Docs via HTTPS.

Alternatively, a YAML file that specifies the values for the parameters can be provided while installing the chart. For example,

```bash
$ helm install documentserver -f values.yaml onlyoffice/docs
```

> **Tip**: You can use the default [values.yaml](values.yaml)

### 5. Configuration and installation details

### 5.1 Example deployment (optional)

To deploy the example, set the `example.enabled` parameter to true:

```bash
$ helm install documentserver onlyoffice/docs --set example.enabled=true
```

### 5.2 Metrics deployment (optional)
To deploy metrics, set `metrics.enabled` to true:

```bash
$ helm install documentserver onlyoffice/docs --set metrics.enabled=true
```

If you want to use Grafana to visualize metrics, set `grafana.enabled` to `true`. If you want to use Gateway API or Nginx Ingress to access Grafana, set `grafana.gateway.enabled` or `grafana.ingress.enabled` to `true`:

```bash
$ helm install documentserver onlyoffice/docs --set grafana.enabled=true --set grafana.ingress.enabled=true
```

### 5.3 Expose ONLYOFFICE Docs

#### 5.3.1 Expose ONLYOFFICE Docs via Service (HTTP Only)

*You should skip step[#5.3.1](#531-expose-onlyoffice-docs-via-service-http-only) if you are going to expose ONLYOFFICE Docs via HTTPS*

This type of exposure has the least overheads of performance, it creates a loadbalancer to get access to ONLYOFFICE Docs.
Use this type of exposure if you use external TLS termination, and don't have another WEB application in the k8s cluster.

To expose ONLYOFFICE Docs via service, set the `service.type` parameter to LoadBalancer:

```bash
$ helm install documentserver onlyoffice/docs --set service.type=LoadBalancer,service.port=80

```

Run the following command to get the `documentserver` service IP:

```bash
$ kubectl get service documentserver -o jsonpath="{.status.loadBalancer.ingress[*].ip}"
```

After that, ONLYOFFICE Docs will be available at `http://DOCUMENTSERVER-SERVICE-IP/`.

If the service IP is empty, try getting the `documentserver` service hostname:

```bash
$ kubectl get service documentserver -o jsonpath="{.status.loadBalancer.ingress[*].hostname}"
```

In this case, ONLYOFFICE Docs will be available at `http://DOCUMENTSERVER-SERVICE-HOSTNAME/`.


#### 5.3.2 Expose ONLYOFFICE Docs via Ingress

#### 5.3.2.1 Installing F5 NGINX Ingress Controller

To install the F5 NGINX Ingress Controller to your cluster using the OCI registry, run the following command:

```bash
$ helm install nginx-ingress oci://ghcr.io/nginx/charts/nginx-ingress --version 2.9.2 --set controller.setAsDefault=true --set controller.replicaCount=2
```

See more detail about installing F5 NGINX Ingress via Helm [here](https://docs.nginx.com/nginx-ingress-controller/install/helm/open-source/).

Note: The chart templates also support the deprecated community `ingress-nginx` controller. To use it, set `ingress.controllerName=ingress-nginx` and configure the appropriate `ingress.annotations` with the `nginx.ingress.kubernetes.io/` prefix.

#### 5.3.2.2 Expose ONLYOFFICE Docs via HTTP

*You should skip step[5.3.2.2](#5322-expose-onlyoffice-docs-via-http) if you are going to expose ONLYOFFICE Docs via HTTPS*

This type of exposure has more overheads of performance compared with exposure via service, it also creates a loadbalancer to get access to ONLYOFFICE Docs. 
Use this type if you use external TLS termination and when you have several WEB applications in the k8s cluster. You can use the one set of ingress instances and the one loadbalancer for those. It can optimize the entry point performance and reduce your cluster payments, cause providers can charge a fee for each loadbalancer.

To expose ONLYOFFICE Docs via ingress HTTP, set the `ingress.enabled` and the `ingress.host` parameters to true:

```bash
$ helm install documentserver onlyoffice/docs --set ingress.enabled=true --set ingress.host=example.com
```

Run the following command to get the `documentserver` ingress IP:

```bash
$ kubectl get ingress documentserver -o jsonpath="{.status.loadBalancer.ingress[*].ip}"
```

If the ingress IP is empty, try getting the `documentserver` ingress hostname:

```bash
$ kubectl get ingress documentserver -o jsonpath="{.status.loadBalancer.ingress[*].hostname}"
```

In this case, ONLYOFFICE Docs will be available at `http://DOCUMENTSERVER-INGRESS-HOSTNAME/`.

#### 5.3.2.3 Expose ONLYOFFICE Docs via HTTPS

This type of exposure allows you to enable internal TLS termination for ONLYOFFICE Docs.

Create the `tls` secret with an ssl certificate inside.

Put the ssl certificate and the private key into the `tls.crt` and `tls.key` files and then run:

```bash
$ kubectl create secret tls tls \
  --cert=./tls.crt \
  --key=./tls.key
```

```bash
$ helm install documentserver onlyoffice/docs --set ingress.enabled=true,ingress.ssl.enabled=true,ingress.host=example.com

```

The `ingress.host` field is required. 

Run the following command to get the `documentserver` ingress IP:

```bash
$ kubectl get ingress documentserver -o jsonpath="{.status.loadBalancer.ingress[*].ip}"
```

If the ingress IP is empty, try getting the `documentserver` ingress hostname:

```bash
$ kubectl get ingress documentserver -o jsonpath="{.status.loadBalancer.ingress[*].hostname}"
```

Associate the `documentserver` ingress IP or hostname with your domain name through your DNS provider.

After that, ONLYOFFICE Docs will be available at `https://your-domain-name/`.

#### 5.3.2.4 Expose ONLYOFFICE Docs via HTTPS using the Let's Encrypt certificate
- Installing cert-manager
  ```bash
  $ helm install cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.21.3 \
    --namespace cert-manager \
    --create-namespace \
    --set crds.enabled=true \
    --set crds.keep=false
  ```
Next, perform the installation or upgrade by setting the `ingress.enabled`, `ingress.ssl.enabled` and `ingress.letsencrypt.enabled` parameters to `true`. Also set your own values in the parameters `ingress.letsencrypt.email`, `ingress.host` or `ingress.tenants`(for example, `--set "ingress.tenants={tenant1.example.com,tenant2.example.com}"`) if you want to use multiple domain names.

Note: If you are enabling or disabling Grafana (`grafana.enabled=true/false`), changing the `ingress.path`, `ingress.host`, or `ingress.tenants` values after ONLYOFFICE Docs is already installed with `ingress.letsencrypt.enabled=true` and `ingress.controllerName=nginx-ingress`, run the upgrade with `--server-side=true` and `--force-conflicts` to avoid field ownership conflicts:

```bash
$ helm upgrade documentserver onlyoffice/docs --server-side=true --force-conflicts -f values.yaml
```

This is only required when using Let's Encrypt (`ingress.letsencrypt.enabled=true`). If you use your own certificate that is already installed in the cluster and do not enable Let's Encrypt, these flags are not needed during upgrade.

#### 5.3.2.5 Expose ONLYOFFICE Docs on a virtual path
This type of exposure allows you to expose ONLYOFFICE Docs on a virtual path, for example, `http://your-domain-name/docs`.
To expose ONLYOFFICE Docs via ingress on a virtual path, set the `ingress.enabled`, `ingress.host` and `ingress.path` parameters.

```bash
$ helm install documentserver onlyoffice/docs --set ingress.enabled=true,ingress.host=your-domain-name,ingress.path=/docs
```

The list of supported ingress controllers for virtual path configuration:
* [NGINX Ingress by NGINX (F5)](https://github.com/nginx/kubernetes-ingress/)
* [HAProxy Ingress by HAProxy](https://github.com/haproxytech/kubernetes-ingress/)

For complete controller-specific configuration examples, see the [Ingress guide](docs/INGRESS.md).

#### 5.3.3 Expose ONLYOFFICE Docs via Gateway API

> The [Gateway API](https://gateway-api.sigs.k8s.io/) is the successor to the
> Ingress API. This chart supports both — pick one,
> or run them in parallel during migration.
>
> You can keep `ingress.enabled=true` and `gateway.enabled=true` at the same
> time, but for production deployments choose one path.

#### 5.3.3.1 Installing Gateway API CRDs and NGINX Gateway Fabric

The Gateway API resources (Gateway, HTTPRoute, ReferenceGrant, …) are
delivered as CRDs that you install once per cluster. Install the standard
channel of the latest release:

```bash
$ kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
```

Install NGINX Gateway Fabric (NGF) via Helm using the OCI registry:

```bash
$ helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric --version 2.9.2 \
    --set nginxGateway.replicas=2 \
    --set nginx.replicas=2 \
    --create-namespace -n nginx-gateway
```

See the NGF documentation for additional installation options [here](https://docs.nginx.com/nginx-gateway-fabric/install/).

Verify that the GatewayClass is available:

```bash
$ kubectl get gatewayclass
NAME    CONTROLLER                                   ACCEPTED   AGE
nginx   gateway.nginx.org/nginx-gateway-controller   True       1m
```

If you want a different Gateway API implementation (Envoy Gateway, Cilium, Istio, …), install it according to its own docs and set
`gateway.gatewayClassName` accordingly.

#### 5.3.3.2 Exposing ONLYOFFICE Docs via Gateway API (HTTP)

*You should skip step[5.3.2.2](#5322-expose-onlyoffice-docs-via-http) if you are going to expose ONLYOFFICE Docs via HTTPS*

This type of exposure has more overheads of performance compared with exposure via service, it also creates a loadbalancer to get access to ONLYOFFICE Docs. 
Use this type if you use external TLS termination and when you have several WEB applications in the k8s cluster.

To expose ONLYOFFICE Docs over plain HTTP via Gateway API, set `gateway.enabled=true` and `gateway.host`:

```bash
$ helm install documentserver onlyoffice/docs \
    --set gateway.enabled=true \
    --set gateway.host=docs.example.com
```

Note: The `gateway.host` field is optional. Access is also possible by IP address.

Once the Gateway is programmed, NGF creates a dedicated NGINX data-plane Deployment and Service. Get the Gateway address:

```bash
$ kubectl get gateway documentserver \
    -o jsonpath="{.status.addresses[*].value}"
```

Associate the `documentserver` gateway IP with your domain name through your DNS provider.

In this case, ONLYOFFICE Docs will be available at `http://docs.example.com/`.

#### 5.3.3.3 Exposing ONLYOFFICE Docs via Gateway API (HTTPS)

This type of exposure allows you to enable internal TLS termination for ONLYOFFICE Docs.

Create the `tls` secret with an ssl certificate inside.

Put the ssl certificate and the private key into the `tls.crt` and `tls.key` files and then run:

```bash
$ kubectl create secret tls tls \
  --cert=./tls.crt \
  --key=./tls.key
```

```bash
$ helm install documentserver onlyoffice/docs \
    --set gateway.enabled=true \
    --set gateway.ssl.enabled=true \
    --set gateway.ssl.secret=tls \
    --set gateway.host=docs.example.com

```
The `gateway.host` field is required. Specify your domain name in it.

Once the Gateway is programmed, NGF creates a dedicated NGINX data-plane Deployment and Service. Get the Gateway address:

```bash
$ kubectl get gateway documentserver \
    -o jsonpath="{.status.addresses[*].value}"
```

Associate the `documentserver` gateway IP with your domain name through your DNS provider.

After that, ONLYOFFICE Docs will be available at `https://your-domain-name/`.

#### 5.3.3.4 Expose ONLYOFFICE Docs via HTTPS using the Let's Encrypt certificate

- Install cert-manager with Gateway API support enabled:

  ```bash
  $ helm install cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.21.3 \
      --namespace cert-manager \
      --create-namespace \
      --set crds.enabled=true \
      --set crds.keep=false \
      --set config.enableGatewayAPI=true
  ```
The `config.enableGatewayAPI=true` flag is required so that cert-manager will reconcile Gateway resources and create temporary HTTPRoutes for the ACME HTTP-01 challenge.

Then install the chart with TLS and Let's Encrypt enabled:

```bash
$ helm install documentserver onlyoffice/docs \
    --set gateway.enabled=true \
    --set gateway.ssl.enabled=true \
    --set gateway.ssl.secret=tls \
    --set gateway.host=docs.example.com \
    --set gateway.letsencrypt.enabled=true \
    --set gateway.letsencrypt.email=you@example.com
```

The `gateway.host` and `gateway.letsencrypt.email` fields is required. Specify your domain name and email address in it, respectively.

For multi-tenant deployments, use `gateway.tenants` instead of `gateway.host`:

```bash
$ helm install documentserver onlyoffice/docs \
    --set gateway.enabled=true \
    --set gateway.ssl.enabled=true \
    --set gateway.ssl.secret=tls \
    --set "gateway.tenants={tenant1.example.com,tenant2.example.com}" \
    --set gateway.letsencrypt.enabled=true \
    --set gateway.letsencrypt.email=you@example.com
```

Once the Gateway is programmed, NGF creates a dedicated NGINX data-plane Deployment and Service. Get the Gateway address:

```bash
$ kubectl get gateway documentserver \
    -o jsonpath="{.status.addresses[*].value}"
```

Associate the `documentserver` gateway IP with your domain name through your DNS provider.

After that, the certificate must be successfully issued.
To view the state of the certificate issuing, run the following command:

```bash
$ kubectl describe certificate tls
```

The chart creates a Gateway with both HTTP (port 80) and HTTPS (port 443) listeners. The HTTP listener is required so that the ACME HTTP-01 solver can answer challenge requests. cert-manager creates a temporary HTTPRoute through the same Gateway for the duration of the challenge, then writes the issued certificate into the Secret named in `gateway.ssl.secret`.

After that, ONLYOFFICE Docs will be available at `https://your-domain-name/`.

#### 5.3.3.5 Expose ONLYOFFICE Docs on a virtual path
This type of exposure allows you to expose ONLYOFFICE Docs on a virtual path, for example, `http://your-domain-name/docs`.
To expose ONLYOFFICE Docs via Gateway on a virtual path, set the `gateway.enabled` and `gateway.path` parameters.
If you set `gateway.path=/docs`, it will be at `http://documentserver-address/docs/` and `X-Forwarded-Prefix: /docs` will be injected for upstream.

```bash
$ helm install documentserver onlyoffice/docs \
    --set gateway.enabled=true \
    --set gateway.path=/docs
```

#### 5.3.4 Expose ONLYOFFICE Docs via route in OpenShift
This type of exposure allows you to expose ONLYOFFICE Docs via route in OpenShift. Route configuration can be found [here](./docs/OPENSHIFT.md#publish-onlyoffice-docs-via-route).

### 5.4 Admin Panel deployment (optional)

To deploy the Admin Panel, set the `adminpanel.enabled` parameter to true:

```bash
$ helm install documentserver onlyoffice/docs --set adminpanel.enabled=true
```

For the first authorization, you need to generate an administrator password. To do this, run the CLI command `kubectl exec -it adminpanel-0 -- documentserver-admin create-admin`.

### 6. Scale ONLYOFFICE Docs (optional)

*This step is optional. You can skip step [6](#6-scale-onlyoffice-docs-optional) entirely if you want to use default deployment settings.*

#### 6.1 Horizontal Pod Autoscaling

You can enable Autoscaling so that the number of replicas of `docservice` and `converter` deployments is calculated automatically based on the values and type of metrics.

For resource metrics, API metrics.k8s.io must be registered, which is generally provided by [metrics-server](https://github.com/kubernetes-sigs/metrics-server). It can be launched as a cluster add-on.

To use the target utilization value (`target.type==Utilization`), it is necessary that the values for `resources.requests` are specified in the deployment.

For more information about Horizontal Pod Autoscaling, see [here](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/).

To enable HPA for the `docservice` deployment, specify the `docservice.autoscaling.enabled=true` parameter. 
In this case, the `docservice.replicas` parameter is ignored and the number of replicas is controlled by HPA.

> **Note**
>
> If the editors use HTTP long-polling instead of WebSocket, all requests of one co-editing session must reach the same `docservice` Pod when more than one replica is running. See [here](./docs/SESSION_PERSISTENCE.md).

Similarly, to enable HPA for the `converter` deployment, specify the `converter.autoscaling.enabled=true` parameter. 
In this case, the `converter.replicas` parameter is ignored and the number of replicas is controlled by HPA.

With the `autoscaling.enabled` parameter enabled, by default Autoscaling will adjust the number of replicas based on the average percentage of CPU Utilization.
For other configurable Autoscaling parameters, see the [Parameters](#4-parameters) table.

> **Recommendation**
>
> It is recommended to additionally configure autoscaling based on the converttask6 queue size. CPU and memory metrics alone may not reflect the actual backlog of conversion tasks waiting to be processed.
>
> Combining queue-based autoscaling with CPU/memory metrics ensures the Converter scales up both when individual tasks are heavy (CPU/memory pressure) and when many tasks are queued up (queue length pressure). The HPA picks the maximum desired replica count across all configured metrics.
>
> For step-by-step instructions on setting up queue-based autoscaling, see [here](docs/HPA_CUSTOM_METRICS.md#configure-converter-auto-scaling-based-on-rabbitmq-queue-size).

#### 6.2 Manual scaling

The `docservice` and `converter` deployments consist of 2 pods each other by default.

To scale the `docservice` deployment, use the following command:

```bash
$ kubectl scale -n default deployment docservice --replicas=POD_COUNT
```

where `POD_COUNT` is a number of the `docservice` pods.

> **Note**
>
> If the editors use HTTP long-polling instead of WebSocket, all requests of one co-editing session must reach the same `docservice` Pod when more than one replica is running. See [here](./docs/SESSION_PERSISTENCE.md).

Do the same to scale the `converter` deployment:

```bash
$ kubectl scale -n default deployment converter --replicas=POD_COUNT
```

### 7. Update ONLYOFFICE Docs

It's necessary to set the parameters for updating. For example,

```bash
$ helm upgrade documentserver onlyoffice/docs \
  --set images.tag=[version]
```

  > **Note**: also need to specify the parameters that were specified during installation

Or modify the values.yaml file and run the command:

```bash
$ helm upgrade documentserver -f values.yaml onlyoffice/docs
```

Running the helm upgrade command runs a hook that shuts down the ONLYOFFICE Docs and cleans up the database. This is needed when updating the version of ONLYOFFICE Docs. The default hook execution time is 300s.
The execution time can be changed using --timeout [time], for example

```bash
$ helm upgrade documentserver -f values.yaml onlyoffice/docs --timeout 15m
```

Note: When upgrading ONLYOFFICE Docs in a private k8s cluster behind a Web proxy or with no internet access, see the [notes](#11-run-jobs-in-a-private-k8s-cluster-optional) below.

If you want to update any parameter other than the version of the ONLYOFFICE Docs, then run the `helm upgrade` command without `hooks`, for example:

```bash
$ helm upgrade documentserver onlyoffice/docs --set jwt.enabled=false --no-hooks
```

To rollback updates, run the following command:

```bash
$ helm rollback documentserver
```

Note: When rolling back ONLYOFFICE Docs in a private k8s cluster behind a Web proxy or with no internet access, see the [notes](#11-run-jobs-in-a-private-k8s-cluster-optional) below.

### 8. Shutdown ONLYOFFICE Docs (optional)

To perform the shutdown, run the following command:

```bash
$ kubectl apply -f https://raw.githubusercontent.com/ONLYOFFICE/Kubernetes-Docs/master/sources/shutdown-ds.yaml -n <NAMESPACE>
```

Where:
 - `<NAMESPACE>` - Namespace where ONLYOFFICE Docs is installed. If not specified, the default value will be used: `default`.

For example:

```bash
$ kubectl apply -f https://raw.githubusercontent.com/ONLYOFFICE/Kubernetes-Docs/master/sources/shutdown-ds.yaml -n onlyoffice
```

After successfully executing the Pod `shutdown-ds` that created the Job, delete this Job with the following command:

```bash
$ kubectl delete job shutdown-ds -n <NAMESPACE>
```

If after stopping ONLYOFFICE Docs you need to start it again then restart docservice and converter pods. For example, using the following command:

```bash
$ kubectl delete pod converter-*** docservice-*** -n <NAMESPACE>
```

### 9. Update ONLYOFFICE Docs license (optional)

After the release v5.1.1, you can update the license by simply recreating the secret with the new license, without deleting or rebooting pods. The documentserver is now able to dynamically reread the license file after replacing it. For example:

In order to update the license, you need to perform the following steps:
 - Place the license.lic file containing the new key in some directory
 - Run the following commands:
```bash
$ kubectl delete secret [SECRET_LICENSE_NAME] -n <NAMESPACE>
$ kubectl create secret generic [SECRET_LICENSE_NAME] --from-file=path/to/license.lic -n <NAMESPACE>
```

- Where `SECRET_LICENSE_NAME` is the name of an existing secret with a license

Thats all, the documentserver will reread the new license itself.

**[DEPRECATED METHOD]**

 - Restart `docservice` and `converter` pods. For example, using the following command:
```bash
$ kubectl delete pod converter-*** docservice-*** -n <NAMESPACE>
```

### 10. ONLYOFFICE Docs installation test (optional)

You can test ONLYOFFICE Docs availability and access to connected dependencies by running the following command:

```bash
$ helm test documentserver -n <NAMESPACE>
```

The output should have the following line:

```bash
Phase: Succeeded
```

To view the log of the Pod running as a result of the `helm test` command, run the following command:

```bash
$ kubectl logs -f test-ds -n <NAMESPACE>
```

The ONLYOFFICE Docs availability check is considered a priority, so if it fails with an error, the test is considered to be failed.

After this, you can delete the `test-ds` Pod by running the following command:

```bash
$ kubectl delete pod test-ds -n <NAMESPACE>
```

Note: This testing is for informational purposes only and cannot guarantee 100% availability results.
It may be that even though all checks are completed successfully, an error occurs in the application.
In this case, more detailed information can be found in the application logs.

### 11. Run Jobs in a private k8s cluster (optional)

As of Helm Chart version 6.1.0, SQL scripts required for DB initialization are bundled into the docs-utils image.

  > **Note**: If you map a custom script to the configmap specified in the `install.existingConfigmap.initdb` or `upgrade|rollback|delete.existingConfigmap.dsStop` parameters and it requires internet access, then and if it is possible to use a Web Proxy in your network to ensure the Pods containers have access to the Internet, then set the parameter `webProxy.enabled=true`, also setting the appropriate parameters for the Web Proxy.

### 12. Access to the info page (optional)

The access to `/info` page is limited by default.
In order to allow the access to it, you need to specify the IP addresses or subnets (that will be Proxy container clients in this case) using `proxy.infoAllowedIP` parameter.
Taking into consideration the specifics of Kubernetes net interaction it is possible to get the original IP of the user (being Proxy client) though it's not a standard scenario.
Generally the Pods / Nodes / Load Balancer addresses will actually be the clients, so these addresses are to be used.
In this case the access to the info page will be available to everyone.
You can further limit the access to the `info` page using Nginx [Basic Authentication](https://nginx.org/en/docs/http/ngx_http_auth_basic_module.html) which you can turn on by setting `proxy.infoAllowedUser` parameter value and by setting the password using `proxy.infoAllowedPassword` parameter, alternatively you can use the existing secret with password by setting its name with `proxy.infoAllowedExistingSecret` parameter.

## Using Grafana to visualize metrics (optional)

*This step is optional. You can skip this section if you don't want to install Grafana*

### 1. Deploy Grafana

Note: It is assumed that step [#6.2](#62-installing-prometheus) has already been completed.

#### 1.1 Deploy Grafana without installing ready-made dashboards

*You should skip step [#1.1](#11-deploy-grafana-without-installing-ready-made-dashboards) if you want to Deploy Grafana with the installation of ready-made dashboards*

To install Grafana to your cluster, run the following command:

```bash
$ helm install grafana oci://ghcr.io/grafana-community/helm-charts/grafana --version 13.5.0 \
  --set service.port=80 \
  --set 'grafana\.ini.server.root_url=%(protocol)s://%(domain)s:%(http_port)s/grafana/' \
  --set 'grafana\.ini.server.serve_from_sub_path=true' \
  --set sidecar.datasources.enabled=true \
  --set sidecar.datasources.label=grafana_datasource \
  --set-string sidecar.datasources.labelValue=docs
```

#### 1.2 Deploy Grafana with the installation of ready-made dashboards

#### 1.2.1 Installing ready-made Grafana dashboards

To install ready-made Grafana dashboards, set the `grafana.enabled` and `grafana.dashboard.enabled` parameters to `true`.
If ONLYOFFICE Docs is already installed you need to run the `helm upgrade documentserver onlyoffice/docs --set grafana.enabled=true --set grafana.dashboard.enabled=true` command or `helm upgrade documentserver -f ./values.yaml onlyoffice/docs` if the parameters are specified in the [values.yaml](values.yaml) file.
As a result, ready-made dashboards in the `JSON` format will be downloaded from the Grafana [website](https://grafana.com/grafana/dashboards),
the necessary edits will be made to them and configmap will be created from them. A dashboard will also be added to visualize metrics coming from the ONLYOFFICE Docs (it is assumed that step [#6](#6-deploy-statsd-exporter) has already been completed).

#### 1.2.2 Installing Grafana

To install Grafana to your cluster, run the following command:

```bash
$ helm install grafana oci://ghcr.io/grafana-community/helm-charts/grafana --version 13.5.0 \
  --set service.port=80 \
  --set 'grafana\.ini.server.root_url=%(protocol)s://%(domain)s:%(http_port)s/grafana/' \
  --set 'grafana\.ini.server.serve_from_sub_path=true' \
  --set sidecar.datasources.enabled=true \
  --set sidecar.datasources.label=grafana_datasource \
  --set-string sidecar.datasources.labelValue=docs \
  --set sidecar.dashboards.enabled=true \
  --set sidecar.dashboards.label=grafana_dashboard \
  --set-string sidecar.dashboards.labelValue=docs
```

After executing this command, the following dashboards will be imported into Grafana:

  - Node Exporter
  - Deployment Statefulset Daemonset
  - ONLYOFFICE Docs
  - Redis Dashboard for Prometheus Redis Exporter
  - RabbitMQ-Overview
  - PostgreSQL Database
  - Resource usage by Pods and Containers

Note: You can see the description of the ONLYOFFICE Docs metrics that are visualized in Grafana [here](https://github.com/ONLYOFFICE/Kubernetes-Docs/wiki/Document-Server-Metrics).

See more details about installing Grafana via Helm [here](https://github.com/grafana-community/helm-charts/tree/main/charts/grafana).

### 2. Access to Grafana via Gateway or Ingress

- Access via Gateway

  Note: It is assumed that step [#5.3.3.1](#5331-installing-gateway-api-crds-and-nginx-gateway-fabric) has already been completed.

  If ONLYOFFICE Docs was installed with the parameter `grafana.gateway.enabled` (step [#5.2](#52-metrics-deployment-optional)) then access to Grafana will be at: `http://documentserver-address/grafana/`

  If Gateway was installed using a secure connection (step [#5.3.3.3](#5333-exposing-onlyoffice-docs-via-gateway-api-https) or [#5.3.3.4](#5334-expose-onlyoffice-docs-via-https-using-the-lets-encrypt-certificate)), then access to Grafana will be at: `https://your-domain-name/grafana/`

- Access via Ingress

  Note: It is assumed that step [#5.3.2.1](#5321-installing-f5-nginx-ingress-controller) has already been completed.

  **Grafana Ingress Behavior Depends on Ingress Controller Type:**

  **F5 NGINX Ingress (`nginx-ingress`, recommended):** The Grafana Ingress resource is NOT created as a separate ingress. Instead, Grafana is accessed through the main ONLYOFFICE Docs ingress at the `/grafana/` path. This configuration uses annotations with the `nginx.org/` prefix from the main `ingress.annotations` parameter. The `grafana.ingress.annotations` parameter is not used in this case.

  For F5 NGINX Ingress users, access to Grafana will be at: `http(s)://your-domain-name/grafana/`

  - **Legacy Kubernetes NGINX Ingress (`ingress-nginx`, deprecated):** If you are still using the deprecated community `ingress-nginx` controller, you can create a separate Grafana Ingress resource by setting `grafana.ingress.enabled` to `true`.

### 3. View gathered metrics in Grafana

Go to the address `http(s)://your-domain-name/grafana/`

`Login - admin`

To get the password, run the following command:

```
$ kubectl get secret --namespace default grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

In the dashboard section, you will see the added dashboards that will display the metrics received from Prometheus.
