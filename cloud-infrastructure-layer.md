[Back] (home)
# Cloud Infrastructure Layer

## Content
* [Description] (#description)
* [Components] (#components)
* [Hardware] (#hardware)
* [Cache services] (#cache-services)
* [Monitoring and alerting services] (#monitoring-and-alerting-services)
* [Access instructions] (#access-instructions)

---
| Artifact:| cloud-infrastructure-layer|
| -------- | -------- |
| Responsible partner(s)  | HP, UPB |
| Related to task  | T4.3  |

## Description
The Cloud Infrastructure Layer (CIL) provides the eWALL cloud infrastructure and the related services, and acts as an abstraction layer for the physical resources used in the eWALL backend for computational, communication and storage purposes.

The CIL implements the Infrastructure as a Service (IaaS) cloud paradigm based on [OpenStack] (http://www.openstack.org/).

More details on Cloud Infrastructure Layer can be found in  deliverable document [D4.3.2. Cloud middleware services for eWALL] (http://ewallproject.eu/plugin.php?plugin%5B%5D=FileShare&FileShare-get=915) (intranet). 

Within eWALL, a set of “parallel” environments have been set up, each one dedicated to a specific phase of the software lifecycle management:
* The **alm** environment: dedicated to the hosting of virtual machines and tools which enable the whole process of Application Lifecycle Management
* The **dev** environment: dedicated to the hosting of a set of virtual machines that allow to test the software artifacts in the development phases
* The **int-level-1** environment: integration environment dedicated to the hosting of a set of virtual machines that allow (nightly) automated testing of the software artifacts released on the code repository 
* The **int-level-2** environment: integration environment dedicated to the hosting of a set of virtual machines that allow end to end testing of the eWALL platform before releasing it into a final environment
* The **prod** environment: environment dedicated to the hosting of a set of virtual machines that allow the execution of the eWall platform to be used by trial end users

More details on the parallel environments can be found in the deliverable document [D6.1 Integration report] (http://ewallproject.eu/plugin.php?plugin%5B%5D=FileShare&FileShare-get=752) (intranet).



## Components
The Cloud Infrastructure Layer consists of the following set of OpenStack modules:
* **Compute**: the Compute module is installed on every physical server which is dedicated to run virtual machines. It basically interacts with the operating system hypervisor and manages all the operations related to the handling of the virtual resources on it. 
* **Glance**: the Glance module is responsible for the management (creation, maintenance, provisioning) of virtual machine images, which are then made available to the users of the cloud platform to launch instances of virtual machines based on a specific image.
* **Neutron**: the Neutron module is responsible for the management of all the network-related operations of the cloud: creation of virtual networks, management of IP addresses, definition of access rules and firewalls, etc.
* **Keystone**: the Keystone module is the OpenStack module which provides identity, token, catalog and policy services throughout all the other OpenStack modules.
* **Cinder**: the Cinder module is responsible for the provisioning of on demand, self-service access to Block Storage resources to be used within virtual machines.
* **Swift**: the Swift module is responsible for the provisioning of on demand, self-service access to Object Storage resources to be used as remote storage areas. This service has not been installed yet for the eWALL Platform, but it might be included in the next project phase, depending on the outcomes of the evaluation of the first prototype. 
* **Controller**: the Controller module is responsible for providing a set of management functionalities, which allow orchestrating the various OpenStack services provided by all the other modules. It hosts all the centralized functions like the cloud status database, the message broker, the compute and the storage schedulers, API endpoints, authentication, services, image catalogue, orchestration engine, monitoring and accounting functions, the web dashboard server, etc.;


## Hardware
The server dedicated to the eWALL private cloud infrastructure is hosted by the Telecommunication Department of the University Politehnica of Bucharest (UPB), and has the following characteristics:
- Model: HP PROLIANT DL180G6 server
- CPU: 12 x 2,80 GHz, Intel Xeon processors 
- Storage: 3 TB HDD 
- RAM: 96 GB RAM DRR3

## Cache services
A caching mechanism is included in the platform. Components that perform a lot of data retrieval operations on behalf of a client, when possible, can leverage the cache services to save temporarily response data, so that if the same data is needed by a following request it is not necessary to retrieve them again. The caching service  is based on [Memcached] (http://memcached.org/), an open source, high-performance memory object caching system particularly suitable for web based applications. Details on how it has been used are provided in deliverable document [D4.4.2 eWALL platform] (http://ewallproject.eu/plugin.php?plugin%5B%5D=FileShare&FileShare-get=916) (intranet).

## Monitoring and alerting services
The Cloud Infrastructure Layer and the set of virtual machines running on it constitute an ecosystem of services which have many interdependencies. To work effectively, it is mandatory to maximize the uptime of the virtual machines, and to verify the connectivity and responsiveness of the services provided. Therefore, the ecosystem requires continuous monitoring for verifying that all the interdependencies are satisfied, and automated alerting to notify responsible actors about issues. For this purpose, a monitoring and alerting infrastructure based on the open source [Zabbix]  (http://www.zabbix.com/product.php) solution has been installed and configured. Details on the specific tasks configured in Zabbix for eWALL are described in deliverable document [D4.4.2 eWALL platform] (http://ewallproject.eu/plugin.php?plugin%5B%5D=FileShare&FileShare-get=916) (intranet).

## Access instructions
Details about how to access eWALL Cloud Infrastructure are provided [here] (accessing-openstack).
