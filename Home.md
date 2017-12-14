# Welcome to eWALL platform wiki pages

## Content
* [ About eWALL Platfrom ] ( #about-ewall-platform )
 - [Cloud Infrastructure Layer] (cloud-infrastructure-layer)
 - [Data Manager] (data-manager)
 - [Cloud Gateway] (cloud-gateway)
 - [eWALL Portal] (ewall-portal)
 - [Profiling Server] (profiling-server)
 - [Notification Manager] (notification-manager)
 - [Intelligent Decision Support System] (idss)
 - [Commons Data Model] (commons-data-model) 
 - [Remote Proxy] (remote-proxy)

* [Guidlines and instructions] (#guidlines-and-instructions)

## About eWALL Platform
The eWALL system involves an ecosystem of sensing devices, computing resources and display devices. The interaction within the elements of the ecosystem is enabled by the central component of the system, eWALL Platform with core running in cloud environment and which aggregates data coming from sensors, analyses them, transforms them into specific formats suitable for the user/system that needs them and infers new higher level knowledge by applying advanced reasoning on data. The objective of the ecosystem is providing added values services to the end users.
The eWALL Platform is defined as a set of software artifacts developed within work on WP4 that are used as a base upon which other eWALL artifacts, namely devices and processing components from WP3 on one side, and personalized services and applications from WP5 on the other side, are implemented, integrated and deployed. The eWALL Platform provides core services to eWALL system which include secure and reliable communication between home and cloud environment, scalability, data management, security and privacy handling. Beside these core services, eWALL Platform also provides generic reusable set of services which ease the development of personalized services and applications, namely profiling, notification support, intelligent decision making, provisioning and configuration. 

Main artifacts of first version of the eWALL Platform implemented are:
* [Cloud Infrastructure Layer ] (cloud-infrastructure-layer) - provides the eWALL cloud infrastructure and the related services, and acts as an abstraction layer for the physical resources used in the eWALL backend for computational, communication and storage purposes.
* [Data Manager ] (data-manager) - responsible for basic data processing, format exchange, and input validation of received data.
* [Cloud Gateway ]  (cloud-gateway) - responsible for interconnecting eWALL Cloud with Sensing Environments (Home and Mobile)
* [eWALL Portal ] (ewall-portal) - responsible for providing interface and support for administrative and technical management of the eWALL Platform
* [Profiling Server ] (profiling-server) - manages user profile information represented by user profile ontology
* [Notification Manager ] (notification-manager) - processing entity that is capable of managing (i.e. storing, forwarding or deleting) all eWALL notifications
* [Intelligent Decision Support System ] (idss) - responsible for decision making activities in eWALL system
* [Commons Data Model ] (commons-data-model) - represents data model for eWALL Platform
* [Remote Proxy ] (remote-proxy) - responsible for connecting home sensing environment with eWALL Cloud.
