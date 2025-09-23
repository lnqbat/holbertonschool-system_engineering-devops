# Scale Up Web Infrastructure

![Scale_up](https://github.com/lnqbat/holbertonschool-system_engineering-devops/blob/main/web_infrastructure_design/images/scaleup_infra_final.png)

## Overview
This design improves scalability and reliability by:
- Adding an extra server
- Using a **HAProxy cluster** (two load balancers in sync/failover mode)
- Splitting roles into dedicated servers:
  - **Web server (Nginx)**
  - **Application server**
  - **Database server (MySQL)**

---

## Workflow
1. User requests **www.foobar.com**.  
2. **DNS** resolves the domain to the HAProxy cluster.  
3. **HAProxy** distributes traffic to the backend.  
4. **Web server (Nginx)** serves static content or forwards requests.  
5. **Application server** processes logic and business rules.  
6. **Database server (MySQL)** handles persistent data.  
7. Response flows back the same path to the user.  

---

## Key Points
- **Clustered load balancers** prevent single point of failure.  
- Dedicated servers improve **performance** and **scalability**.  
- Clear role separation (Web, App, DB) makes maintenance easier.  
