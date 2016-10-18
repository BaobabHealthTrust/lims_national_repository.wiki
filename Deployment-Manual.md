# Malawi National Laboratory Information Management System (NLIMS) Deployment Manual

The Malawi National Laboratory Information System (NLIMS) is a distributed and shared repository of laboratory orders and results for the country of Malawi.  The NLIMS has been designed using distributed database technology that allow for operation on unreliable network network connections.  Each node of the NLIMS is colocated with a local laboratory information management system (LIMS) such as iBLIS or the CHAI LIMS or electronic medical record system (e.g., Malawi EMR, BART) and functions as a local repository of laboratory information that can operate independently but has synchronization abilities that allow it to update itself with new information across the country via a wide area network (e.g., Baboab Health Trust Wide area Network).

This manual details the requirements and setup for the Malawi National LIMS (NLIMS) system.  It also details how to connect a local laboratory information system (e.g., Malawi iBLIS, CHAI VL/EID) with the National LIMS.

## Requirements for installation

### Skills
+ Linux administration
+ CouchDB administration
+ Mirth Connect administration

### Hardware
+ Server
- 4 core minimum processor, 1Tb minimum storage, 8GB minimum memory
- recommended: low power 12 volt server
- recommended: solid state hard drives

### Network
+ Connectivity to an private WAN to connect to other nodes for synchronization
- recommended: VPN connections to other sites
- recommended: VLANs to isolate traffic
- network maintenance downtime: maximum of of 2 hours downtime/day allows for adequate synchronization of nodes
+ Connectivity to LAN to connect to local LIMS and EMR
- network maintenance downtime: maximum of 1 hours of downtime/day during off hours

### Operating System
+ Ubuntu - GNU/Linux-based operating system

### Middleware
+ CouchDB - distributed document database available from https://couchdb.apache.org
+ Mirth Connect - integration engine available from https://www.mirth.com/

### Software
+ National LIMS software - a Node.js application available from https://github.com/BaobabHealthTrust/lims_national_repository
+ optional: Malawi EMR / BART with NLIMS connectivity modules - a Ruby on Rails application; also requires MySQL
+ optional: Malawi iBLIS - a PHP application available from https://github.com/BaobabHealthTrust/iBLIS; also requires MySQL

### Services
+ recommended: connectivity to a Demographic Data Exchange (DDE) node

## Setup and Configuration

### CouchDB
+ Configure SSL
+ Create user account for accessing NLIMS database.  This account will be provided to NLIMS application and Mirth.

### NLIMS application
+ Configure SSL settings on the application
+ Configure url, username, password for CouchDB

### Mirth Connect
+ Load default channels available from NLIMS github repository - configure them with correct IP address, urls, username, password for connectivity with CouchDb


## Connecting to the NLIMS