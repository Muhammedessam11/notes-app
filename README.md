# 📝 Notes App with Node.js, MongoDB, and Mongo Express

This is a simple notes application built with Node.js and MongoDB, containerized using Docker Compose. It also includes Mongo Express as a web-based admin interface for the database.

## ✨ Features

- 📦 **Dockerized** – Fully containerized using Docker Compose.
- ⚙️ **Node.js Backend** – Simple Express.js server handling notes logic.
- 🗃️ **MongoDB Integration** – Stores notes in a MongoDB database.
- 🧰 **Mongo Express GUI** – Visual interface for browsing and managing the Mongo database.
- 🔐 **Secure Config** – Uses environment variables for MongoDB credentials.
- ♻️ **Persistent Storage** – MongoDB data is stored in a Docker volume.
- 🚀 **One Command Setup** – `docker-compose up -d --build` to run the whole stack.

---

## 📂 Project Structure

notes-app/
├── backend/
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml

## 🛠️ Prerequisites

- Docker-compose installed

---

## 🚀🚀 How to Run the Project

**Build and start containers**

```bash
docker-compose up -d --build
```

## Example Request

```
GET http://<your-public-ip>:8081
```

## Note

If you are running this on an AWS EC2 instance, make sure to open **port 8081** in your EC2 instance's **Security Group** settings to allow external traffic.