# Canvas: Collaborative Digital Whiteboard

A full-stack, real-time collaborative digital whiteboard platform. Canvas allows multiple users to draw, sketch, and share ideas simultaneously across web and mobile devices with near-zero latency. 

## Why a Monorepo?

While Canvas consists of distinct, fully decoupled clients and backend services, they are housed together in a single repository. **The primary goal is frictionless deployment and environment parity.** 

By keeping the web application, mobile source code, Java WebSocket server, and database initialization scripts in one place alongside a unified `docker-compose.yml`, the entire ecosystem can be spun up simultaneously with a single command. This guarantees version synchronization across the entire stack, simplifies local development, and eliminates the overhead of managing cross-repository dependencies for a unified product release.

## Repository Structure

* **`/canvas-java-server`**
  The core backend engine. Built with Java and Spring Boot, it exposes a secure REST API for transactional operations (CRUD) and manages RFC 6455 WebSocket connections for real-time stroke synchronization and concurrency control.
* **`/canvas-web-app`**
  The web client. Built with React.js, featuring a highly responsive, mobile-optimized canvas editor and a clean dashboard for managing collaborative workspaces and sharing permissions.
* **`/canvas-mobile-app`**
  The native Android companion app. Built with Java and Retrofit, it provides users with a native dashboard to manage their whiteboards, modify collaborator access, and track projects on the go.
* **`/canvas-mysql-database`**
  Contains the initialization scripts (`docker-entrypoint-initdb.d`) and schema definitions for the centralized MySQL database. Features a hybrid relational model utilizing standard cascading foreign keys alongside optimized JSON fields.

## Deployment

Thanks to the monorepo architecture, deploying the entire Canvas ecosystem locally or to a production server is entirely automated.

1. Ensure [Docker](https://www.docker.com/) and Docker Compose are installed on your machine.
2. Clone the repository:

 ```
git clone https://github.com/fabioamarelle/canvas.git
 ```

 ```
 cd canvas
 ```

 ```
 docker-compose up -d
 ```
