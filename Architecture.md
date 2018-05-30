TAP:

ATHANOR:

AcaWriter:

#### TECH STACK: 
PHP, Postgres, Nginx, Node & Redis.


#### CURRENT SETUP

A working model of all the 3 tiers are setup in UTS in AWS.
 
TAP & ATHANOR images are deployed using ECS. While Acawriter images are dockersied and run into a single EC2 instance.


#### Load testing as conducted in UTS: ```[April 2018]```

The application may take close to 5-10s on an average to analyse and provide feedback depending on the text and its length. Acawriter is found to work well for providing feedback on smaller chunks of text. 

Please allow for adequate resources (CPU's and memory) when provisioning Athanor to cover for higher loads especially if the intended usage is over a mass of users as once.
