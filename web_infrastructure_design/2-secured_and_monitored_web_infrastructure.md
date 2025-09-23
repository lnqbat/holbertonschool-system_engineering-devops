# Secured and Monitored Web Infrastructure

![secured](https://github.com/lnqbat/holbertonschool-system_engineering-devops/blob/main/web_infrastructure_design/images/secured_monitored_infra.png)

## Components
- **DNS**: Resolves `www.foobar.com` to the load balancer.  
- **Load Balancer (SSL)**: Distributes traffic and secures connections with HTTPS.  
- **Firewalls**: Protect each backend server from unauthorized access.  
- **Servers**: Each runs Nginx (web), an application server, and MySQL for data storage.  
- **Monitoring Clients**: Collect logs and metrics for performance and security.  

## Flow
1. User requests the website.  
2. DNS points to the load balancer.  
3. Load balancer forwards the request securely (HTTPS).  
4. Firewalls filter traffic before it reaches servers.  
5. Servers handle requests (Web → App → DB).  
6. Monitoring agents gather system data in parallel.  

## Key Points
- Security with **SSL + Firewalls**.  
- Observability with **Monitoring**.  
- Improved reliability with multiple servers.  
