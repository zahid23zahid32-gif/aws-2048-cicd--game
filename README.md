# AWS 2048 CI/CD Game

A browser-based 2048 puzzle game packaged for Docker and deployment to Amazon ECS on AWS Fargate.

## Run locally without Docker
Open `index.html` in a modern browser.

## Build and run with Docker
```bash
docker build -t aws-2048-game .
docker run --rm -p 8080:80 aws-2048-game
```
Open http://localhost:8080

## Files
- `index.html` — game UI, styling, and game logic
- `Dockerfile` — packages the game with Nginx
