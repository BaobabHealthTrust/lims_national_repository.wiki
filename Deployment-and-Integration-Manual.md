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

The NLIMS has a web-based API for interacting with the system.  The API is accessed using standard HL7 v2.5 messaging or via JSON messaging. The NLIMS has an individual API function for:
+ Creating a record in the NLIMS e.g., laboratory orders
+ Updating a record in the NLIMS e.g., updating an order or providing the results for orders
+ Querying for a record in the NLIMS using a National Patient ID e.g., getting the status of a lab order or retrieving results
+ Querying for a record in the NLIMS using sample tracking id

### Creating a record in the NLIMS

Example HL7 message
> MSH|^~&||Kamuzu Central Hospital^^||Kamuzu Central Hospital^^|20161018121646||OML^O21^OML_O21|20161018121646|T|2.5
> PID|1||~^^^^^^|| Banda^Gift ^||19840715000000|M||||||||||
> ORC|||||||||20161018121646|^ Munthali^Dr ^|||^Skin^^^^^^^||||||||Kamuzu Central Hospital^^^^^^^|^^Lilongwe^^^^^
> TQ1|1||||||||^^^
> SPM|1|||^Ascitic Fluid
> OBR|1|||^MC&S^|Stat||20161018000000|||||||20161018121646||^ Munthali^Dr ^|||||||||F| 
> NTE|1|P|Drawn
> OBR|2|||^Sterile Fluid Analysis^|Stat||20161018000000|||||||20161018121646||^ Munthali^Dr ^|||||||||F| 
> NTE|2|P|Drawn

Example JSON via HTTP POST
> {
>   "_id": "XKCH16AJ003",
>   "sample_status": "specimen-not-collected",
>   "results": {
>     "Cross-match": {
>       "test_status": "pending",
>       "remarks": "",
>       "datetime_started": null,
>       "datetime_completed": null,
>       "who_updated": {
>         "first_name": "LIMS",
>         "last_name": "Administrator",
>         "ID_number": "1"
>       },
>       "results": []
>     }
>   }
> }


### Updating a record in the NLIMS

via HTTP PUT
> {
>   "_id": "XKCH16AE049",
>   "sample_status": "specimen-accepted",
>   "results": {
>     "TB Tests": {
>       "test_status": "completed",
>       "remarks": "",
>       "datetime_started": "2016-10-14 13:34:14",
>       "datetime_completed": "2016-10-18 13:33:03",
>       "who_updated": {
>         "first_name": "LIMS",
>         "last_name": "Administrator",
>         "ID_number": "1"
>       },
>       "results": {
>         "Macro exam": "Clotted ",
>         "Smear microscopy result": "+++ ",
>         "Gene Xpert MTB": "POSITIVE ",
>         "Gene Xpert RIF Resistance": "",
>         "HIV Status": "Reactive ",
>         "Reason For Testing": "Diagnosis ",
>         "Indication for GeneXpert Test": "New presumptive TB-smear Neg.HIV Pos "
>       }
>     }
>   }
> }

### Querying for a record in the NLIMS using a NPID

### Querying for a record in the NLIMS using sample tracking id
