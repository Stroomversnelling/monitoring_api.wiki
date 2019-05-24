## Purpose and scope

The purpose of this document is to outline the Application Programming Interface (API) for safely and uniformly exchanging (energy) monitoring data. This API was created for the Stroomversnelling [Monitoring Norm](https://monitoringnorm.nl/) but is designed to also be useful for the exchange of other monitoring data that relates to a specific home or building. This document provides information about the technical features of the API and describes its parameters, formats and other details.  

The API is used to connect different parts of the monitoring market as described in the norm and depicted here:  

![Monitoring Ecosystem](https://github.com/Stroomversnelling/monitoring_api/blob/master/monitoring_ecosystem.png)

## Introduction

**This API serves as a data exchange standard between different components of the energy performance monitoring system.** 
 
The standard aims to be well defined, robust and anticipate both current and future needs of the energy performance market, a.o.:  
* There are multiple housing corporations that each have their own ERP system.  
* These housing corporations often work with multiple suppliers of net-zero energy housing solutions.  
* Suppliers of net-zero energy housing solutions work with multiple housing corporations and other consumers.  
* There are multiple suppliers of energy performance monitoring systems that work with different suppliers of net-zero energy housing solutions.  
* Some housing corporations want to manage their own monitoring application for tenants in-house, whereas others rather outsource development and maintenance of this application.  
* The API is not only intended for the rental market, but should also be able to serve the market for private housing.  
* There is an important future use case for being able to control certain functions of the HVAC installations from a distance. This use case is currently out of scope but the API design is intended to allow extensions in the future.  

**Starting points for the development of the API**  
* The API is built on previous research and documentation concerning the monitoring of net-zero energy houses (called nul-op-de-meter or NOM in Dutch), a.o. about how to keep this sensitive kind of data secure.  
* The above documents lead to the decision to store user data and performance data in separate locations with potentially independent providers. The locations are the User Database (UDB) and the Performance Database (PDB), respectively. This arrangement minimizes the risk and fallout from potential data leaks.  
* The use of existing systems and data infrastructures and the development of an attractive market for energy performance monitoring solutions should be balanced. The decision to separate user data and performance data that connect through this API allows suppliers to focus their product on one of the two markets should they want to. It also forces suppliers that previously offered both services in one package to separate these functionalities, at least on the backend.  
* Housing corporations use an ERP for the administration of user and real estate data, such as tenant information, financial data and addresses. Changes to the data are made in the ERP, for instance adding a new tenant, linking a tenant to an address, and classifying a home as NOM or EPV. For the purpose of this API, a separate User Database (UDB) may synchronize with the ERP system of the housing corporation. The linking of the UDB and the ERP system is out of scope of this document. It is expected that the UDB provider will provide an interface for contract and access management. Notably, a data exchange standard for ERP systems – which can be used to develop housing corporation applications – is already defined for the Netherlands: [VERA](http://www.stichting-vera.nl/publicaties/vera-3-1).  
* Housing corporations often have their own online environment for tenants, for instance to file repair requests. 

**The following actions take place  in the following locations:**  
1. Timestamping monitoring data: in sensors and the performance database (PDB).  
2. Error identification and data cleaning: in the PDB. APP's may also apply additional cleaning.  
3. Processing raw monitoring data into variables as defined in the Appendix: in the PDB.  
4. Addition of annual climate data: in an APP.  
5. Alerts for unexpected monitoring data and informing relevant stakeholders: there is a log in the PDB. APP's can query this log. Alerts could be an additional service of an PDB or APP provider.  
6. Aggregating performance data from household level to the level of a street, block, neighborhood or other level: in an APP.  
7. Visualization of monitoring data: in an APP.  
8. Compiling the annual energy performance overview (for the Dutch case: the "EPV Jaaroverzicht") and management report: in an APP.  

## System overview  

The figure below provides a schematic overview of the API. The **User Database** is hosted by an Identity Provider and authenticates users and defines their access to resources, such as user roles and performance information. The Identity Provider requires a list of users, their roles, and the timebound access each has to specific performance information found in the Performance Database held by the Monitoring System Supplier. The management of the users and their access is outside of scope fo the API and is an additional service provided by the trusted Identity Provider hosting the UDB.  

![API Overview](https://github.com/Stroomversnelling/monitoring_api/blob/master/api_overview.png)

On the basis of this information, the **UDB Authentication Server** returns an OAuth2 access token on a successful login granting the specific API scope that the user has. The token will follow the JSON Web Token (JWT) standard. The JWT token will contain the information that identifies the Resource Servers that may be accessed using this token and a unique signature to allow the Resource Servers to validate the token originates from the expected UDB Authentication Server. 

The **UDB Resource Server** stores information about the link between user and connection (home and/or device), the role (and therefore permission) that a user has for a specific connection and the starting and end date for which this user has this role. That link is defined as a contract with a contract_id. In addition the UDB contains information about each connection, including an address.  

The **PDB Resource Server** stores information about the (energy) performance of a connection (home), both the raw data and the processed information as defined by the Monitoring Norm. This information is accessed by the app with the token provided by the UDB Authentication Server. The PDB server will keep track of which UDB servers it trusts to provide access to each connection.  

The **APP** uses data from the UDB and PDB Resource Servers to provide useful information to the user.  

The **PDB API** is detailed in this document. The UDB API is hosted and detailed in a separate Github Repo with SwaggerHub Sync. The management of users, contracts and connections in the UDB is outside of the scope of the API and is handled by the Identity Provider.  