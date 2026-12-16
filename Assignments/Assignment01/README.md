cat > ~/DevOps/Assignments/Assignment01/README.md << 'EOF'
# Assignment 01: Build a Multi-Container Web Application with Docker Compose

- **Student Name:** Areeba Hameed
- **GitHub Username:** areebahameed936-dot
- **Repository:** DevOps
- **Directory:** Assignments/Assignment01

## Objective
Build and run a 10-service multi-container web application using Docker Compose:
- 9 Flask containers (`main`, `home`, `login`, `signup`, `about`, `contact`, `privacy`, `settings`, `credits`)
- 1 Redis container (`redis:alpine`) with a named volume `redis-data` mounted at `/data`
- Prove Redis data persists across container recreation using `docker compose down` (without `-v`) and `docker compose up -d`

## Project Structure
