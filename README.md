# Docker-WebApp(Docker Learning Project)

> **Learning Objective**: This is a hands-on Docker practice project designed for understand containerization, multi-container applications, Docker Compose, networking, volumes, and service orchestration.


## 📚 Project Overview

This is a simple 3-tier application stack consisting of:
1. **Frontend** (HTML/CSS) - User interface for registration
2. **Backend** (Node.js/Express) - API server
3. **Database** (MongoDB) - Data storage
4. **Admin Panel** (Mongo Express) - Database viewer

All components run in separate Docker containers and communicate with each other through a Docker network.

## 🎯 Docker Concepts Demonstrated

### 1. **Multi-Container Application**
```
┌─────────────────────────────────────────┐
│         Docker Network (app-network)    │
│  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │  Web App │◄─┤  MongoDB │◄─┤ Mongo  ││
│  │  (4500)  │  │ (27017)  │  │ Express││
│  │          │  │          │  │ (8081) ││
│  └──────────┘  └──────────┘  └────────┘│
└─────────────────────────────────────────┘
```

### 2. **Service Dependencies**
The `web-app` and `mongo-express` wait for MongoDB to be healthy before starting.

### 3. **Named Volumes**
MongoDB data is stored in a Docker volume (`mongo-data`) so it persists even if containers are deleted.

### 4. **Custom Networks**
All services communicate through a custom bridge network (`app-network`).

## 🛠️ Prerequisites

**What you need installed:**

1. **Docker Desktop** (Windows/Mac) or **Docker Engine** (Linux)
   - Download: https://www.docker.com/products/docker-desktop/
   - Check installation: `docker --version`

2. **Docker Compose** (usually included with Docker Desktop)
   - Check installation: `docker-compose --version`

**That's it!** You don't need Node.js, MongoDB, or any other software installed. Everything runs in containers.

## 🚀 Step-by-Step Setup Guide

### Step 1: Get the Project Files

```bash
# Clone or download the repository
git clone https://github.com/sardarvali/Docker-WebApp.git
cd lpu-webapp
```

Your project structure should look like this:
```
lpu-webapp/
├── docker-compose.yml    # Main Docker configuration file
├── public/
│   ├── index.html       # Frontend HTML
│   └── style.css        # Styling
├── server.js            # Backend Node.js server
├── package.json         # Node.js dependencies
└── README.md           # This file
```

### Step 2: Understanding the Docker Compose File

Open `docker-compose.yml` - this file defines 3 services:

```yaml
services:
  mongo:           # MongoDB database container
  mongo-express:   # MongoDB admin UI container
  web-app:         # Your Node.js application container
```

**Key Docker Concepts in this file:**

| Concept | Where Used | What It Does |
|---------|------------|--------------|
| `image:` | All services | Specifies which Docker image to use |
| `ports:` | All services | Maps container port to host port (host:container) |
| `environment:` | All services | Sets environment variables inside container |
| `volumes:` | mongo | Persists data outside container |
| `networks:` | All services | Connects containers to same network |
| `depends_on:` | web-app, mongo-express | Controls startup order |
| `healthcheck:` | mongo | Checks if service is ready |

### Step 3: Start the Application

```bash
# Start all containers in detached mode (background)
docker-compose up -d
```

**What happens behind the scenes:**

1. Docker downloads images (first time only):
   - `mongo:latest` (~700MB)
   - `mongo-express:latest` (~130MB)
   - `sardarvali/lpu-webapp:latest` (~1GB with Node.js)

2. Docker creates a network: `lpu-webapp_app-network`

3. Docker creates a volume: `lpu-webapp_mongo-data`

4. Docker starts containers in order:
   - MongoDB first (with health check)
   - Web-app and Mongo Express after MongoDB is healthy

**Expected Output:**
```
Creating network "lpu-webapp_app-network" with driver "bridge"
Creating volume "lpu-webapp_mongo-data" with local driver
Creating mongodb ... done
Creating mongo-express ... done
Creating lpu-webapp ... done
```

### Step 4: Verify Everything is Running

```bash
# Check container status
docker-compose ps
```

**Expected Output:**
```
NAME            IMAGE                          STATUS          PORTS
lpu-webapp      sardarvali/lpu-webapp:latest   Up 30 seconds   0.0.0.0:4500->4500/tcp
mongo-express   mongo-express:latest           Up 29 seconds   0.0.0.0:8081->8081/tcp
mongodb         mongo:latest                   Up 31 seconds   0.0.0.0:27017->27017/tcp
```

All containers should show `Up` status.

### Step 5: Access the Application

Open your web browser and visit:

1. **Main Application**: http://localhost:4500
   - You'll see a registration form
   - Fill in email, username, password
   - Click "Create Account"

2. **Mongo Express (Database Viewer)**: http://localhost:8081
   - Click on `user-db` database
   - Click on `users` collection
   - See all registered users

3. **Health Check**: http://localhost:4500/health
   - Returns: `{"status":"ok","message":"Server is running"}`

## 🔍 Understanding How It Works

### Container Communication

```
Browser → localhost:4500 → web-app container
                ↓
        web-app connects to: mongodb://username:password@mongo:27017
                ↓
            mongo container (MongoDB running)
```

**Important**: Inside Docker network, containers use service names as hostnames:
- `mongo` = MongoDB container
- `web-app` = Node.js container
- `mongo-express` = Admin UI container

### Port Mapping Explained

```yaml
ports:
  - "4500:4500"
    ↑     ↑
    |     └─ Container internal port
    └─ Host machine port (your computer)
```

- Your browser connects to `localhost:4500`
- Docker forwards it to container's port `4500`

### Volume Persistence

```yaml
volumes:
  - mongo-data:/data/db
```

- MongoDB stores data in `/data/db` inside the container
- This data is saved in Docker volume `mongo-data`
- **Even if you delete the container, data remains safe**

## 🧪 Testing and Experimentation

### Experiment 1: Add a User

1. Go to http://localhost:4500
2. Fill the form:
   - Email: `student@lpu.in`
   - Username: `John Student`
   - Password: `test123`
3. Submit the form
4. Check database at http://localhost:8081

### Experiment 2: View Container Logs

```bash
# View all logs
docker-compose logs

# View specific service logs
docker-compose logs web-app

# Follow logs in real-time
docker-compose logs -f web-app

# Last 50 lines
docker-compose logs --tail=50 web-app
```

**What to look for:**
- `Connected successfully to server` - MongoDB connection successful
- `Server running on port 4500` - Web app started
- Any error messages

### Experiment 3: Enter a Container

```bash
# Execute bash inside web-app container
docker exec -it lpu-webapp bash

# Now you're inside the container! Try:
ls                    # List files
cat server.js         # View server code
env                   # See environment variables
exit                  # Leave container
```

### Experiment 4: Test Container Restart

```bash
# Stop web-app container
docker-compose stop web-app

# Try accessing http://localhost:4500 (won't work!)

# Start it again
docker-compose start web-app

# Access http://localhost:4500 (works again!)
```

### Experiment 5: Test Data Persistence

```bash
# Add a user via the web interface
# Then stop and remove ALL containers
docker-compose down

# Start everything again
docker-compose up -d

# Check http://localhost:8081
# Your user data is still there! (because of volume)
```

### Experiment 6: Test Without Volume Persistence

```bash
# Remove everything including volumes
docker-compose down -v

# Start again
docker-compose up -d

# Check http://localhost:8081
# All data is gone! (volume was deleted)
```

## 📋 Essential Docker Commands

### Starting/Stopping

```bash
# Start all services
docker-compose up -d

# Start and see logs
docker-compose up

# Stop services (containers remain)
docker-compose stop

# Start stopped services
docker-compose start

# Restart services
docker-compose restart

# Stop and remove containers
docker-compose down

# Stop and remove containers + volumes + networks
docker-compose down -v
```

### Monitoring

```bash
# List running containers
docker-compose ps

# View resource usage (CPU, Memory)
docker stats

# View logs
docker-compose logs [service_name]

# Inspect a service
docker-compose inspect web-app
```

### Container Management

```bash
# Execute command in container
docker exec -it lpu-webapp bash

# Copy file from container to host
docker cp lpu-webapp:/app/server.js ./server-backup.js

# Copy file from host to container
docker cp ./newfile.txt lpu-webapp:/app/
```

### Cleanup

```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove unused volumes
docker volume prune

# Remove everything unused
docker system prune -a
```

## 🔧 Docker Compose File Breakdown

Let's understand each section:

### MongoDB Service

```yaml
mongo:
  image: mongo:latest                    # Use official MongoDB image
  container_name: mongodb                # Name the container
  restart: always                        # Auto-restart if crashes
  environment:                           # Environment variables
    MONGO_INITDB_ROOT_USERNAME: username
    MONGO_INITDB_ROOT_PASSWORD: password
    MONGO_INITDB_DATABASE: user-db
  ports:
    - "27017:27017"                      # Expose MongoDB port
  volumes:
    - mongo-data:/data/db                # Persist data
  networks:
    - app-network                        # Join network
  healthcheck:                           # Check if MongoDB is ready
    test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017/test --quiet
    interval: 30s                        # Check every 30 seconds
    timeout: 10s                         # Wait 10s for response
    retries: 5                           # Try 5 times before failing
```

### Web Application Service

```yaml
web-app:
  image: sardarvali/lpu-webapp:latest    # Your custom image
  container_name: lpu-webapp
  restart: always
  ports:
    - "4500:4500"                        # Expose application port
  environment:
    MONGO_URL: "mongodb://username:password@mongo:27017"  # Connection string
  depends_on:                            # Wait for MongoDB
    mongo:
      condition: service_healthy         # Only start when MongoDB is healthy
  networks:
    - app-network
```

### Volumes and Networks

```yaml
volumes:
  mongo-data:                            # Named volume
    driver: local                        # Store on local disk

networks:
  app-network:                           # Custom network
    driver: bridge                       # Bridge network type
```

## 🐛 Common Issues and Solutions

### Issue 1: Port Already in Use

**Error**: `Bind for 0.0.0.0:4500 failed: port is already allocated`

**Solution**:
```bash
# Find what's using the port (Linux/Mac)
sudo lsof -i :4500

# Find what's using the port (Windows)
netstat -ano | findstr :4500

# Kill the process or change port in docker-compose.yml
ports:
  - "4501:4500"  # Use different host port
```

### Issue 2: Containers Won't Start

**Solution**:
```bash
# View logs to see error
docker-compose logs

# Remove everything and start fresh
docker-compose down -v
docker-compose up -d
```

### Issue 3: Cannot Connect to MongoDB

**Solution**:
```bash
# Check if MongoDB is healthy
docker-compose ps

# View MongoDB logs
docker-compose logs mongo

# Restart MongoDB
docker-compose restart mongo
```

### Issue 4: Web App Shows Error

**Solution**:
```bash
# Check web-app logs
docker-compose logs web-app

# Verify MongoDB is running
docker exec -it mongodb mongosh -u username -p password

# Restart web-app
docker-compose restart web-app
```

### Issue 5: Data Not Persisting

**Cause**: You used `docker-compose down -v` which removes volumes

**Solution**: Use `docker-compose down` (without `-v`) to keep volumes

## 📊 Monitoring Your Application

### Check Container Health

```bash
# View container status
docker-compose ps

# View resource usage
docker stats

# Check logs for errors
docker-compose logs --tail=100
```

### Access MongoDB Shell

```bash
# Enter MongoDB container
docker exec -it mongodb mongosh -u username -p password

# Run MongoDB commands
show dbs
use user-db
show collections
db.users.find()
exit
```

### Test API Endpoints Manually

```bash
# Health check
curl http://localhost:4500/health

# Get all users
curl http://localhost:4500/getUsers

# Add a user
curl -X POST http://localhost:4500/addUser \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "email=test@test.com&username=TestUser&password=pass123"
```

## 🎓 Learning Exercises

### Exercise 1: Modify the Application
1. Stop the containers
2. Edit `docker-compose.yml` to use port `5000` instead of `4500`
3. Restart containers
4. Access the app at http://localhost:5000

### Exercise 2: Add Another Database
1. Modify `docker-compose.yml` to add a PostgreSQL container
2. Learn about service dependencies and networking

### Exercise 3: Create Your Own Image
1. Learn how to write a Dockerfile
2. Build your own image from the source code
3. Replace `sardarvali/lpu-webapp:latest` with your image

### Exercise 4: Environment Variables
1. Create a `.env` file with credentials
2. Use `${VARIABLE}` syntax in docker-compose.yml
3. Keep sensitive data out of version control

## 📖 Additional Resources

**Learn More About Docker:**
- Official Docker Documentation: https://docs.docker.com/
- Docker Compose Reference: https://docs.docker.com/compose/
- Docker Hub (Image Registry): https://hub.docker.com/

**Understand the Components:**
- MongoDB Basics: https://docs.mongodb.com/manual/
- Express.js Guide: https://expressjs.com/
- Node.js Documentation: https://nodejs.org/docs/

## 🎯 Key Takeaways

After completing this project, you should understand:

✅ **Containerization**: Each service runs in isolation
✅ **Orchestration**: Docker Compose manages multiple containers
✅ **Networking**: Containers communicate through Docker networks
✅ **Persistence**: Volumes store data outside containers
✅ **Dependencies**: Services can wait for others to be ready
✅ **Port Mapping**: Access containerized apps from your host
✅ **Environment Variables**: Configure containers without changing code

## 🤝 Contributing

This is a learning project. Feel free to:
- Add features
- Fix bugs
- Improve documentation
- Share with other students

## 📝 Notes

**Important Points:**
1. This uses default credentials (`username/password`) - **NEVER use these in real projects**
2. Passwords are stored in plain text - **NOT secure, only for learning**
3. No authentication or authorization - **Learn about JWT, OAuth for production**
4. Basic error handling - **Production apps need comprehensive error handling**

**This project focuses on Docker concepts, not web development best practices.**


## 👨‍💻 Created By

**Syed Sardar Valli**
- Docker Hub: [@sardarvali](https://hub.docker.com/u/sardarvali)
- Image: `sardarvali/lpu-webapp:latest`

## 🆘 Need Help?

If something doesn't work:
1. Check the **Common Issues** section above
2. Review container logs: `docker-compose logs`
3. Ensure Docker is running: `docker --version`
4. Try restarting: `docker-compose restart`
5. Clean start: `docker-compose down -v && docker-compose up -d`
