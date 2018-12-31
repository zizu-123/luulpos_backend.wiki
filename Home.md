
# ****# Building Docker based luulpos_backend from Bitbucket Repositories with Maven****
_## # ****# Ahmed Dini****_
Last modified Oct 16, 2018
This article is instructions of "How to build Generated Jhipster Apps using Docker environment with Maven.  



The aim of this project is to create a very advanced Company Management System, especially Construction Company Management for all its departments including Engineering, Project Control, Document Management Control, Procurement, HR, Transport and Management Insite reports and approval workflows, currently we started with two modules, the project management system and the document management system. The idea is to have a core platform which is extendable via microservices.

The projects are based on the latest technologies but the idea is to borrow source code from existing opensource project which may be out-dated or may be not. Where possible we use opensource software where the license permits but wrap it around our projects. 

The Project you are about to checkout from Luul Solution's Bitbucket where generated with JHipster, and are full Microservices Apps including Service Discovery, UAA server (based on OAuth2, and Spring Security), a gateway based on Netflix's Zuul, Ribon and Hystrix  and plus a Microservices for Project Management named projectms and another microservice for document management named dms.  Understanding JHipster will make your life easy, but we will give you a step by step instructions to build the applications that have already been generated with JHipster, so you can proceed even without the knowledge of JHipster.



See the architecture diagram below to understand how the system will be deployed and its production environment setup. Note this only demonstrators one Microservice called acomp, we are will have more than 10 similar microservices such ass dms, projectms etc.