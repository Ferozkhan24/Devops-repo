# DevOps Troubleshooting Guide: "Application is Not Accessible"

Hey! If the application isn't loading or users are reporting that they can't access it, don't worry. Here is a simple, conversational checklist to help you find the problem and fix it fast.

---

## 1. Server Status
* **Problem Identification Steps**: First, let's make sure the host server itself is alive and doing okay. We need to check if it is overloaded, running out of RAM memory, or if the hard drive is completely full.
* **Commands Used**:
  * Run `uptime` to check if the CPU load average is too high.
  * Run `free -h` to see if our system is running low on RAM memory.
  * Run `df -h` to see if our disk storage is 100% full.
* **Solution**: If the disk is full, clean up old logs or unused temporary files. If RAM memory is full, restart some heavy background services or look into upgrading the server's capacity.

---

## 2. Application Status
* **Problem Identification Steps**: Next, let's see if the web server (like Nginx) is actually turned on and listening on the server. If it is stopped, the website won't load.
* **Commands Used**:
  * Run `sudo systemctl status nginx` to check if Nginx is active.
  * Run `curl -I http://localhost` to test if the site responds locally.
* **Solution**: If the service is stopped, simply turn it back on by running `sudo systemctl start nginx`.

---

## 3. Container Status
* **Problem Identification Steps**: If the app runs inside Docker, we need to check if the container is running happily or if it crashed and stopped.
* **Commands Used**:
  * Run `docker ps -a` to list all containers and check if their status says "Up" or "Exited".
* **Solution**: If the container crashed (status is "Exited"), try starting it again using `docker start <container_id>` or rebuild it if needed.

---

## 4. Application Logs
* **Problem Identification Steps**: If the app crashed, we need to see what went wrong. We'll read the application's stderr/stdout messages to find the error.
* **Commands Used**:
  * Run `docker logs <container_name>` to read the logs printed by the container.
  * Run `tail -n 50 /var/log/syslog` to check the general system logs for issues.
* **Solution**: Read the last few lines for clues (like a bad password or a syntax error), fix the configuration file, and restart the app.

---

## 5. Network Connectivity
* **Problem Identification Steps**: We need to make sure the network port is open and that firewalls are not blocking users from hitting the web page.
* **Commands Used**:
  * Run `sudo ss -tulpn | grep :80` to make sure the app is listening on port 80.
  * Run `sudo ufw status` to check if the local Linux firewall is blocking connections.
* **Solution**: If the local firewall is blocking port 80, run `sudo ufw allow 80/tcp` to open it. If you're on a cloud server (like AWS), go to your Security Group settings and add an inbound rule to allow HTTP (port 80) traffic.

---

## 6. Database Connection
* **Problem Identification Steps**: Lastly, if the website loads but throws an error, the app might not be able to talk to the database. We need to check if the database port is reachable.
* **Commands Used**:
  * Run `nc -zv <database_ip> 5432` to test if the database port is open and accepting connections.
* **Solution**: If the connection times out, verify that the database is running and check if the database security group is configured to allow traffic coming from your application server's IP address.
