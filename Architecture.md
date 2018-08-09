#### CURRENT SETUP
_Installation of all the below components are necessary for functioning of Acawriter._

* TAP: [TAP Installation](https://github.com/heta-io/tap)

* ATHANOR: [Athanor Server](https://github.com/heta-io/athanor-server)

* AcaWriter:

***


#### TECH STACK for Acawriter

PHP, Postgres, Nginx, Laradock, Node & Redis

#### UTS Current Setup

A working model of all the 3 tiers are setup in UTS on AWS.
 
TAP & ATHANOR images are deployed using ECS. 

Acawriter is dockersied but needs to be manually deployed into a single EC2 instance. Docker will install nginx, php, php-worker, redis, postgres. However based on local requirements that may vary for each installation postgres can be removed out of the container and installed into a RDS on AWS. If this is the case please update the details to link to the RDS. (refer: [Setup](https://github.com/heta-io/acawriter#setup) )

All of the components below are deployed on AWS.
* TAP: ECS, EC2 - c5.xlarge Linux AMI
* ATHANOR: ECS, EC2 - r4.xlarge Linux AMI
* Acawriter: EC2 - t2.large Linux AMI, RDS - PostgreSQL 10.1, db.t2.small


All the three components use load balancers to enable scaling and port forwarding where necessary. 

  

#### Pilot testing conducted in UTS:`April 2018`

The test was conducted on **approx 30 students** using Acawriter at once. There were around 4/5 such sessions conducted over a span of one week.
Athanor and TAP was installed on c5.xlarge Linux AMI images. Acawriter was installed on t2.xlarge Linux AMI image. 6 Athnor-server instances of the size c5.xlarge, 4 TAP instances of c5.xlarge and 1 Acawriter instance of the size t2.xlarge were used for the pilot to run successfully on the day.
Initially TAP and athanor servers were set to automatically scale via the load balancer.

_Some of the inferences from the pilot:_
* The application took close to 5-10s on an average to analyse and provide feedback depending on the text and its length. 
* Acawriter is found to work well for providing feedback on smaller chunks of text.
* Auto scaling for TAP and Athanor did not work and it was found that it took relatively large time for the load balancer to register the newly created instances and had to be manually scaled before the pilot.

Please allow for adequate resources (CPU's and memory) when provisioning Athanor to cover for higher loads especially if the intended usage is over a mass of users as once. 


