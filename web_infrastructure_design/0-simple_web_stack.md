# Simple Web Infrastructure Overview

![infra](https://github.com/lnqbat/holbertonschool-system_engineering-devops/blob/main/web_infrastructure_design/images/Server_infra.png)

### The Server
A server is essentially a computer designed to provide services, files, or applications to clients over a network.  
In this setup, it is a single machine (physical or virtual) that brings together the web server, application server, codebase, and database.

### Domain Name
The domain name (**foobar.com**) is what people type in their browser instead of remembering an IP address.  
It works like an easy-to-use label that directs requests to the correct server (**8.8.8.8**).

### DNS Record for www
The `www` part of `www.foobar.com` is typically handled by a **CNAME record**, which is an alias pointing to the root domain (`foobar.com`).  
That root domain then maps to the actual IP address of the server.  
*(Some setups may use an A record directly, but in this design it is a CNAME.)*

### Web Server (Nginx)
The web server has several responsibilities:
- Handling HTTP/HTTPS connections  
- Delivering static resources  
- Forwarding dynamic requests to the application server  
- Managing SSL/TLS certificates  
- Providing a first layer of security  

### Application Server
This component runs the application logic. Its tasks include:
- Executing the business rules coded in the application  
- Generating dynamic content  
- Managing sessions and user interactions  
- Acting as the link between the web server and the database  

### Database (MySQL)
The database engine’s role is to:
- Store and manage structured information  
- Respond to queries from the application server  
- Ensure consistency and relationships between data  
- Act as the persistent memory of the system  

### How Communication Works
When a user visits the site, the browser and the server exchange information over the **HTTP or HTTPS protocol** on top of **TCP/IP**.  
With HTTPS, the traffic is encrypted with **TLS/SSL** to guarantee privacy and authenticity.

---

## Limitations of This Design

### Single Point of Failure (SPOF)
- If the server fails, the entire site becomes unavailable  
- No backup server is present  

### Maintenance Downtime
- Any change or update requires restarting or stopping the server  
- Users experience downtime during updates  

### Scalability Issues
- Limited by the resources of a single machine (CPU, RAM, disk)  
- Cannot handle high volumes of traffic  
- The database becomes a bottleneck under heavy load  
- No horizontal scaling is possible  
