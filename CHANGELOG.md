# Change log

<<<<<<< HEAD
## 7.1.0

### New Features

* Added the ability to modify the PostgreSQL schema for Docs tables
* Added the ability to connect to Redis Standalone and Redis Sentinel over TLS
* Added the ability to disable the Redis server TLS certificate verification
* Added the ability to specify a user name for the connection to Redis Sentinel
* Added the ability to configure the IP filter rules
* Added the ability to change the RabbitMQ queue type (`connections.amqpQueueType`)
* Added the ability to configure the trusted proxies for the Proxy container (`proxy.trustedProxies`)

### Changes

* Released ONLYOFFICE Docs v10.0.5
* When ONLYOFFICE Docs is available at the root path (`/`), the `X-Forwarded-Prefix` header sent by the client is no longer passed to ONLYOFFICE Docs through the Gateway API, the NGINX Ingress controller by nginx.org, the HAProxy Ingress controller and the OpenShift Route. For a virtual path, the HAProxy Ingress controller now always replaces this header with `ingress.path` instead of adding it only when the request has no `X-Forwarded-Host` header. To restore the previous behavior, set `gateway.forwardedHeaders.trustClient`, `ingress.forwardedHeaders.trustClient` or `openshift.route.forwardedHeaders.trustClient` to `true`

### Fixes

* Fixed ONLYOFFICE Docs to run on OpenShift with the documented SCC setup
=======
## 7.0.2

### Fixes

* Fixed CVE-2026-123007 and related vulnerabilities
>>>>>>> origin/master

## 7.0.1

### Changes

* Released ONLYOFFICE Docs v10.0.2

### Fixes

* Fixed the connection to Redis Cluster over TLS. Added the `connections.redisClusterTLSEnabled` parameter

## 7.0.0

### New Features

* Added the ability to customize the list of installed Grafana dashboards
* Added the ability to configure session persistence for HTTP long-polling connections when using Gateway API or Ingress

### Changes

* Released ONLYOFFICE Docs [v10.0.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#1000)
* Changed the base image from Fedora:43 to Fedora:44
* The ONLYOFFICE Docs services images repository now uses a single common image by default
* Changed the Nginx `gzip_proxied` default to `any` in the Proxy container
* Default values for `resources.requests` and `resources.limits` have been set for Docs services
* The Database deployment has been moved from the Bitnami chart to the [CloudNativePG](https://cloudnative-pg.io/docs/devel/)
* The Message Broker deployment has been moved from the Bitnami chart to the [RabbitMQ Cluster Operator](https://www.rabbitmq.com/kubernetes/operator/operator-overview)
* The Key-Value Datastore deployment has been moved from the Bitnami chart to the [Valkey Cluster Operator](https://github.com/valkey-io/valkey-operator)
* Migrated Grafana deployment from the Bitnami chart to the [Grafana Community chart](https://github.com/grafana-community/helm-charts/tree/main/charts/grafana). The datasource Secret and dashboard ConfigMaps are now auto-discovered via the Grafana sidecars (`grafana_datasource` / `grafana_dashboard` labels)
* The HPA Custom Metrics have been updated to work with the RabbitMQ Cluster Operator
* The length of the generated secrets has been increased to 32 characters

## 6.1.1

### Changes

* Released ONLYOFFICE Docs v9.4.1

## 6.1.0

### New Features

* Added the ability to connect via Gateway API HTTPRoute
* Added a common image registry for ONLYOFFICE Docs services and jobs

### Changes

* Released ONLYOFFICE Docs [v9.4.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#940)
* The default Kubernetes Nginx Ingress Controller has been replaced with F5 NGINX Ingress Controller

### Fixes

* Fixed a wasm duplicate in MIME types in Proxy

## 6.0.0

### New Features

* Added the ability to add custom fonts, plugins, and dictionaries without rebuilding container images
* Added the ability to use a single common image for running ONLYOFFICE Docs services
* Added a common image tag for ONLYOFFICE Docs services and jobs
* Added a separate field for selector labels

### Changes

* Released ONLYOFFICE Docs [v9.3.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#931)
* ONLYOFFICE Docs services are now run from a single common container image
* Updated the mechanism used to start ONLYOFFICE Docs services
* Updated and aligned the installation process for OpenShift environments

### Fixes

* Fixed an upgrade issue occurring when dynamic values were used in `commonLabels`

## 5.3.1

### Changes

* Released ONLYOFFICE Docs [v9.2.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#921)
* Changed the base image to Fedora

### Fixes

* Fixed a bug with starting services on ARM

## 5.3.0

### Changes

* Released ONLYOFFICE Docs [v9.2.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#920)

### Fixes

* Fixed the lack of WOPI keys when enabling WOPI in the Admin panel

## 5.2.0

### New Features

* Added Admin panel service
* Added the ability to connect Oracle Thick Mode

### Changes

* Released ONLYOFFICE Docs [v9.1.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#910)

## 5.1.1

### Changes

* Released ONLYOFFICE Docs [v9.0.4](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#904)

## 5.1.0

### New Features

* Added the ability to specify multiple hostname for Ingress
* Added the ability to set up the certificate request in Let's Encrypt
* Added the ability to use custom user dictionaries

### Changes

* Released ONLYOFFICE Docs [v9.0.3](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#903)

## 5.0.0

### New Features

* Added the ability to connect to multiple Redis Sentinel nodes
* Added the creation of a PVC to store a shared runtime config. You can specify an existing PVC
* Added the ability to specify an existing Secret for Proxy `secure_link`
* Added support for Ingress [NGINX Ingress by NGINX](https://github.com/nginx/kubernetes-ingress/) and [HAProxy](https://github.com/haproxytech/kubernetes-ingress/) for virtual path connection
* Added the ability to connect via Openshift route

### Changes

* Released ONLYOFFICE Docs [v9.0.2](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#902)
* The connection configuration via the virtual path has been [changed](https://github.com/ONLYOFFICE/Kubernetes-Docs#5325-expose-onlyoffice-docs-on-a-virtual-path)

## 4.7.0

### New Features

* Added the ability to connect to Dameng databases
* Added the ability to set up the `hostAliases`

### Changes

* Released ONLYOFFICE Docs [v8.3.3](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#833)

## 4.6.0

### New Features

* Added the ability to connect to Oracle and MS SQL Server databases

### Changes

* Released ONLYOFFICE Docs [v8.3.2](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#832)

## 4.5.1

### Changes

* Released ONLYOFFICE Docs [v8.3.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#831)

## 4.5.0

### New Features

* Added the ability to automatically generate WOPI keys during installation or upgrades, or to use existing ones
* Added the ability to modify the names of created resources by appending a specified suffix

### Changes

* The values of the parameters `jwt.secret`, `proxy.secureLinkSecret`, and `proxy.infoAllowedPassword` have been replaced with empty values instead of default ones, with the option to either generate random values or use the provided value
* Released ONLYOFFICE Docs [v8.3.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#830)

## 4.4.1

### Changes

* Released ONLYOFFICE Docs [v8.2.2](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#822)

## 4.4.0

### New Features

* Added the ability to connect to Redis Sentinel nodes with a password
* Added the ability to set additional custom env variables for containers
* Added the ability to add additional custom volumes for containers
* Added the ability to set up Nginx log format in the Proxy container

### Changes

* Released ONLYOFFICE Docs [v8.2.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#821)

## 4.3.0

### New Features

* Added a signal control processing handler as the first process in Docs containers
* Added the ability to set up the `terminationGracePeriodSeconds`
* Added the ability to generate a hash that will be appended to the ONLYOFFICE Docs version in the request URLs

### Changes

* Released ONLYOFFICE Docs [v8.2.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#820)

## 4.2.2

### Changes

* Released ONLYOFFICE Docs [v8.1.3](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#813)

## 4.2.1

### Changes

* Changed the default value for `converter.updateStrategy.type` to `Recreate`
* Released ONLYOFFICE Docs [v8.1.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#811)

### Fixes

* Fixed a bug related to cases when the installation/update continued with database tables recreation errors, an additional check of database availability is added in Jobs scripts

## 4.2.0

### New Features

* Added the ability set up the `containerSecurityContext`
* Added the ability to set up its own `nodeSelector` and `tolerations` for each service or define them globally
* Added the ability to separate a subdirectory for storing cache (data) and service (errors and forgotten) files
* Actions to clean the directory ".../cache/files/" are placed in a separate Job with a `post-upgrade` hook
* Added the ability to set up container `lifecycle` hooks

### Changes

* Changed the default values for `podSecurityContext`
* In `pre-upgrade` Job, the actions for cleaning the directory ".../cache/files/" have been removed
* Released ONLYOFFICE Docs [v8.1.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#810)

## 4.1.0

### New Features

* Added the ability set up annotations for all the deployed resources
* Added the ability to disable  `PVC` creation when using the S3 storage

### Changes

* Using an already configured image for the `helm test` command
* Released [v8.0.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#801) of ONLYOFFICE Docs

### Fixes

* Fixed a bug when adding multiline annotations to Ingress

## 4.0.0

### New Features

* Added the ability to connect to Redis Cluster 
* Added the ability to set up custom `podAntiAffinity`
* Added the ability to set up max size uploaded file
* Added the ability to map config file to Example

### Changes

* Updated the Security Context Constraints policy for OpenShift
* Released [v8.0.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#800) of ONLYOFFICE Docs

## 3.5.0

### New Features

* Added the ability to restrict access to the info page

## 3.4.1

### Changes

* Released [v7.5.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#751) of ONLYOFFICE Docs

## 3.4.0

### Changes

* Released [v7.5.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#750) of ONLYOFFICE Docs

## 3.3.0

### New Features

* Added the ability to connect to the ONLYOFFICE Docs via a virtual path
* Added the ability to connect to Redis Sentinel 

### Changes

* Released [v7.4.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#741) of ONLYOFFICE Docs

### Fixes

* Fixed Ingress Class definition

## 3.2.0

### New Features

* Added the ability to use private IP addresses to connect to ONLYOFFICE Docs

### Changes

* Released [v7.4.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#740) of ONLYOFFICE Docs

### Fixes

* Fixed ONLYOFFICE Docs crash in k8s cluster without ipv6
* Fixed an error with the Api Version when running Horizontal Pod Autoscaling in k8s cluster v1.26+

## 3.1.0

### New Features

* Added `helm test` for ONLYOFFICE Docs launch testing and connected dependencies availability testing
* Added `NOTES.txt`
* Added the ability set up `imagePullSecrets`

### Fixes

* Fixed variable handling for DocumentServer metrics

## 3.0.2

### Changes

* Released [v7.3.3](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#733) of ONLYOFFICE Docs

## 3.0.1

### Fixes

* Fixed a set of dashboards for Grafana

## 3.0.0

### New Features

* Added the ability set up session affinity for the "DocumentServer" Service
* Automated installation of ready-made Grafana dashboards

### Changes

* Released [v7.3.2](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#732) of ONLYOFFICE Docs
* Changed the Helm repository of the NFS Server Provisioner chart

### Fixes

* Fixed a bug with displaying solution type on the welcome page

## 2.2.0

### New Features

* Added the ability to disable the welcome page
* Added the ability set up custom Init Containers

### Changes

* Released [v7.2.2](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#722) of ONLYOFFICE Docs

## 2.1.0

### New Features

* Added additional parameters to connect to Redis
* Added the ability to specify an existing ServiceAccount or create a new one
* Added the ability set up custom `labels`, `nodeAffinity`, `podAffinity` and `namespace`

### Fixes

* Fixed service port in ONLYOFFICE Docs ingress

## 2.0.1

### New Features

* Added the ability to set up a list of IP addresses to access the Info page

### Changes

* Released [v7.2.1](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#721) of ONLYOFFICE Docs

## 2.0.0

### New Features

* Added the ability to use MySQL or MariaDB as a database server
* Added the ability set up `updateStrategy`
* Added the ability set up `containerPorts`

### Changes

* Released [v7.2.0](https://github.com/ONLYOFFICE/DocumentServer/blob/master/CHANGELOG.md#720) of ONLYOFFICE Docs
* Changed the syntax and algorithm for processing the following parameters: `Affinity`, `SecurityContext`, `Probes`, `Images`
* Changed the Redis version
* Changed the Welcome page

## 1.1.3

### Fixes

* Fixed the path to sql scripts

## 1.1.2

### Fixes

* Fixed running Jobs in an OpenShift cluster

## 1.1.1

### New Features

* Added the ability to disable the run of Jobs

### Fixes

* Fixed errors when connecting via the WOPI protocol
* Fixed the conversion error in Example

## 1.1.0

### New Features

* Added the ability to perform Jobs: `pre-upgrade`, `pre-rollback` and `pre-delete` in private k8s cluster
* Added `Job` `pre-install` (with support for execution in private cluster) to initialize the database before starting ONLYOFFICE Docs
* Added the ability to run ONLYOFFICE Docs in a private k8s cluster behind a Web Proxy

### Changes

* Changed the algorithm in the deletion script, which is executed in `Job` `pre-delete`
* Changed the image for the Jobs, which includes the utilities necessary for execution
* Changed the scripts executed by Jobs, taking into account the image change

## 1.0.1

### New Features

* Added the ability to specify an existing `Service` for "DocumentServer"

### Changes

* Release v7.1.1 of ONLYOFFICE Docs
* Added a variable to specify the port number of the `Redis` server in `ConfigMap` `documentserver`

### Fixes

* Fixed the name of the variable for specifying the host of the Redis server

## 1.0.0

### New Features

* Added the ability set up Horizontal Pod Autoscaling
* Added the ability set up `nodeSelector` and `tolerations`
* Added the ability set up annotations for ingress
* Added build of Helm Chart releases with their publication in the repository
* Added a description of the DocumentServer metrics that are visualized in Grafana

### Changes

* Release v7.1.0 of ONLYOFFICE Docs
* Changed the Helm Chart name from `documentserver` to `docs`
* Changed the Helm Chart versioning to the `SemVer` format
* Removed the instruction for updating the "DocumentServer" using a script

## 22.5.4

### New Features

* Added the ability to map a `ConfigMap` containing its own json file with interface themes
* Added the ability to specify different `JWT` parameters for inbox and outbox requests
* Added the ability to use `activemq` as an `AMQP` server
* Added the ability set up `annotations` for `Pods`
* Added the ability set up `annotations` for `Service`

## 22.4.15

### New Features

* Added the ability to specify the type and template of logging
* Added the ability to specify an existing `Secret` with `JWT` variables
* Added the ability to rollback `helm rollback` after updating "DocumentServer" via `helm upgrade`
* Added the ability to use existing `PVC` or `Secret` to store the license

### Changes

* Edits to the Helm Chart release deletion procedure
* Changed the Helm Chart versioning to the `CalVer` format

## 7.0.1

### New Features

* Added the ability to upgrade using `helm upgrade`
* Added the ability to map node-config files
* Added a `podAntiAffinity` policy for distributing `Pods` across the `Nodes` of the "k8s" cluster
* Added the ability to specify an existing `PVC` for "DocumentServer"
* Added the ability to specify existing `Secrets` containing passwords for `PostgreSQL` and `RabbitMQ`
* Added the ability to specify the DNS name when installing with Nginx Ingress Controller without certificates

### Changes

* Release v7.0.1 of ONLYOFFICE Docs
* Edited the instructions for installing metrics
* Improved the update and shutdown scripts
* Added the list of variables in `ConfigMap` `documentserver` and in `Secret` `jwt`

### Fixes

* Fixed the operation of `Example` when installing with Nginx Ingress Controller

## 7.0.0

### Changes

* Release v7.0.0 of ONLYOFFICE Docs

