# Production Setup for React, Node, and MongoDB

Hey! Here is how we should set up our production environment so it is fast, secure, and doesn't crash when lots of users visit. 

---

## 1. How It All Fits Together (Deployment Architecture)

Here is a simple look at how a user connects to our app and how the servers talk to each other:

```mermaid
graph TD
    User([User / Browser]) -->|Loads website| CDN[CloudFront / CDN]
    CDN -->|Pulls files from| S3[AWS S3: React Frontend]
    User -->|Sends API requests| ALB[Load Balancer]
    ALB -->|Routes requests| Backend[Node.js Backend]
    Backend -->|Saves/Reads data| MongoDB[(MongoDB Database)]
    MongoDB -->|Sends daily backups| Backup[S3 Backup Storage]
```


## 2. How We Ship Code (CI/CD Flow)

We want to make deploying updates as simple as pushing code to GitHub. Here is how the automated workflow handles it:

```mermaid
flowchart LR
    Dev[Push Code] --> GitHub[GitHub Repository]
    GitHub --> Workflow[GitHub Actions Run]
    Workflow --> Build[Build & Test]
    Build --> DeployFE[Upload React to S3]
    Build --> DeployBE[Push Node Container to Servers]
```

### Deploying the Frontend (React):
Every time we update the frontend, our automated script builds the React project and uploads it to our storage bucket:
```bash
# Build the project
npm install && npm run build

# Upload to S3 and refresh the cache so users see the updates
aws s3 sync ./dist s3://my-web-bucket --delete
aws cloudfront create-invalidation --distribution-id MY_ID --paths "/*"
```

### Deploying the Backend (Node.js):
For the backend, we package our app into a Docker container and ship it to our servers:
```bash
# Package the app
docker build -t backend-app:latest .

# Push it to our cloud registry and tell the servers to pull the new version
docker tag backend-app:latest myregistry/backend-app:latest
docker push myregistry/backend-app:latest
```

---

## 3. Keeping Things Safe (Server & Security Setup)

To keep the application secure, we lock down our server ports so only the right traffic gets through.

### Firewall Rules:
* **The Load Balancer**: Open to the public on ports **80 (HTTP)** and **443 (HTTPS)** so anyone can access the website.
* **The Backend Server**: Closed to the public. Only allows connections coming from our **Load Balancer** on port **3000**.
* **The Database**: Closed to the public. Only allows connections coming from our **Backend Server** on port **27017**.

### Our Docker setup for Node.js:
We use a small, secure environment to run the backend:
```dockerfile
FROM node:20-alpine
WORKDIR /app

# Install packages
COPY package*.json ./
RUN npm install --only=production

# Copy app code
COPY . .

# Run as a safe, non-admin user
USER node
EXPOSE 3000
CMD ["node", "index.js"]
```

---

## 4. Backing Up Our Data (Backup Strategy)

We need to make sure we never lose user data if a server crashes.

* **Daily Automated Backups**: We take a snapshot of the database every single night.
* **Point-in-Time Recovery**: This keeps a continuous log of changes so we can restore the database to a specific minute if something goes wrong.
* **S3 Backup Script**: We run a script to compress the database and upload it to a separate AWS S3 bucket:
  ```bash
  # Dump and compress database
  mongodump --db=app_db --archive | gzip > db_backup.gz
  
  # Upload to backup storage
  aws s3 cp db_backup.gz s3://my-backups/db_backup.gz
  ```
* **Saving Costs**: We keep daily backups in active storage for **7 days**. After that, we move them to cheaper archive storage (like AWS Glacier) and permanently delete them after **1 year**.

---

## 5. Knowing When Things Break (Monitoring Approach)

We want to know if the system is down before users start complaining. We monitor three key areas:

* **Server Health**: We track CPU and RAM memory usage. If our backend servers get overloaded (e.g., above 85% CPU for more than 5 minutes), we get an automatic alert.
* **Error Logs**: We collect all backend server logs in one central dashboard. If the servers start throwing lots of error codes (like `500 Internal Server Errors`), it alerts our team on Slack or Discord.
* **Uptime Pings**: We use a simple external tool (like Uptime Robot) that checks if our website is loading every 60 seconds. If the site doesn't load, it immediately pages the on-duty engineer.
