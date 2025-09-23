# Distributed Web Infrastructure

![infra](https://github.com/lnqbat/holbertonschool-system_engineering-devops/blob/main/web_infrastructure_design/images/distributed_infra.png)

## Components
- **Load Balancer (HAProxy):** Distributes traffic across servers for availability and scalability.  
- **Web Server (Nginx):** Handles HTTP/HTTPS requests, serves static files, forwards dynamic ones to the app server.  
- **Application Server:** Runs the code, processes business logic, manages sessions.  
- **Application Files:** The deployed codebase available on each server.  
- **Database (MySQL):** Stores persistent data, set up in a Primary-Replica cluster (Primary = writes, Replica = reads).  

## Workflow
1. User requests `www.foobar.com`.  
2. DNS resolves the domain to the load balancer’s IP.  
3. HAProxy forwards traffic to one of the backend servers.  
4. Nginx serves static files or routes requests to the application server.  
5. The app server executes code, queries MySQL if needed, and returns a response.  
6. Response flows back → Nginx → Load Balancer → User.  

## Limitations
- **SPOF:** Load balancer and primary DB can fail.  
- **Security gaps:** No firewall, HTTPS not guaranteed by default.  
- **No monitoring:** No alerting or centralized logs.  
- **Scalability:** Limited to two backend servers in this design.  
