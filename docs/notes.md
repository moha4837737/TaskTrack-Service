# Deployment Challenges & Solutions

1. **Free VPS availability & DNS issue:** Nodaroo paused new VPS deployments and announced shutdown on Dec 30, 2026, while run.claw.cloud returned a DNS error. Resolved by deploying on GitHub Codespaces with Docker Compose.
2. **Port visibility:** Port 5000 was Private by default. Resolved by switching visibility to Public in the Ports tab.
