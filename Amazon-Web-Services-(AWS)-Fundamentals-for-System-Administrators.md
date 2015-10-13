##Introduction - at a glance
- An infrastructure for the world
- Elastic computing
- Storage in the Cloud
- Security and compliance
- Pricing and Availability

##AWS Certification Tracks

 * AWS Certified Solutions Architect - Profesional/Associate, AWS Certified DevOps Engineer - Profesional,
   AWS Certified Developer Associate, AWS Certified SysOps Administrator - Associate.

##What's is Cloud Computing?
 * **A model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources** (e.g networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction.


##A- 5 Essential characteristics | B- 3 Service models | C- 4 Deployment models

* A ->
 * On-demand
 * Broad Network Access
 * Resource Pooling
 * Rapid Elasticity - Scale up/down very quickly 
 * Measured Service 

* B ->
 * IaaS: Infrastructure as a Service, abstraction layer between the data  center(Facilities,server,networking,etc)
 * PaaS: Platform as a Service, applications aware of the infrastructure, 
 * SaaS: Software as a Service, Things like SailsForce, things that you can consume.

* C ->
 * Private
 * Hybrid
 * Community: Vertical clouds
 * Public


##AWS History

* In 2002 Amazon Web Services was born
* In 2006 EC2 and S3

##Understanding IaaS

Physical Infrastructure, Virtual Infrastructure, Management Layer, Identity Access Management, Centralized Management - Integration & Operation, Public cloud connection, Orchestration, Infrastructure Authority, Service Catalog, Self-service Portal.

##DIY vs AWS

Scale Up                              ------> Elastic Services
Assume reliable infrastructure        ------> Expect infrastructure failure
Diverse Technical Expertise           ------> Expertise forced on applications
Application unaware of infrastructure ------> Application aware infrastructure
High upfront costs                    ------> Usage-based costs
Design, build, operate, support       ------> Limited knowledge / Shared support



##What's Elastic Computing

Scale up and Scale down regarding of company needs, without expensive costs on equipment. Use cases like:
New Product, New Application, New service, New marketing Campaign.


##Regions and Availability Zones

* Regions
Geographic Area that Amazon Specifies

* Availability Zones
Data Center within that region that amazon has

* Edge Locations
Services that amazon offers that are complementary services, not something that you can place a resource, you can consume services that are in edge locations like DNS.

##Understanding AWS Security Measures

###Physical Access

* Secret Locations
* Controlled physical access
* Best in class datacenter security
* Video surveillance

###Servers and Network Infrastructure

* Hardware refresh cycle to avoid component failure
* Properly decommissioned storage
* Always on monitoring system

###Security Certifications and Compliance

HIPAA, SOC1/SSAE 16/ISAE 3402, SOC 2, SOC 3, PCI DSS Level 1, ISO 27001, FedRAMP(SM), DIACAP and FISMA, ITAR, FIPS 140-2, CSA, MPAA.




##Shared Security Responsibility

###AWS Responsibility

* Virtual host security
* Storage security
* Network security
* Data Center security
* Database security

###Our Responsibility

* AWS account security (MFA, API)
* Operating system
* Applications
* Data encryption
* Authentication
* Network integrity


##Security Methods and Connectivity

* Security Groups
  Which components have access to another components
* Virtual Private Cloud (VPC)
* Direct Connect
* Import / Export 
* VPN Access
* Dedicated Server

##Identity and Access Management (IAM)

* Users and service management
* Controls access to AWS resources
* Multi-factor authentication
* API access


##The AWS Free Tier

* Easy and Fast sign up to get an account on AWS
* Excellent for training and concepts
* Allows limited workloads and resources
* Offers basic support and access to resources
* Only credit card and phone number is needed
* Monthly recurring program
* Some services are only allowed for 12 months(EC2, ELB, EBS, S3)
* Will be discounted from the bill continuously
* Charges over free tier will be charged to credit card


##Working with AWS Storage: Ephemeral and S3

###Understanding Ephemeral Storage
* Instance store
* Temporary block-level storage
* Free storage with and EC2 instance
* Data is lost when instance is terminated or stopped
* There is no SLA, access speed is not guaranteed
* Buffers, caches, scratch data, etc...
* Replicated data for load-balanced web servers

###Amazon Simple Storage Service(S3)

* First AWS service introduced in 2006
* Internet accessible storage via HTTP / HTTPS
* Audio, video, images backup,etc..
* Unlimited bucket size
* Up to 5TB object size
* Priced on storage used and transfer out
* It's not a file system
* 99.99% SLA


###Two Types of S3 Storage

* Standard storage
  * 99.999999999% durability
  * First 1TB $0.300 / GB

* Reduced Redundancy Storage (RRS)
  * First 1TB $0.0240 / GB
  * Reduced durability - 99.99%

* Granular storage type selection
































 