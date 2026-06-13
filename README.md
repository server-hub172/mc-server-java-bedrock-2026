# Minecraft Java + Bedrock Server (Geyser) - Ready for Codespaces

## 🚀 Quick Start
1. Click **Code** → **Open with Codespaces** → Create new codespace
2. In terminal run:
   ```bash
   docker compose up -d
   ```
3. Wait for server to start (check logs with `docker compose logs -f`)

## Ports
- **Java Edition**: `localhost:25565`
- **Bedrock Edition**: `localhost:19132` (UDP)

## Configuration
- Edit `docker-compose.yml` to change:
  - Server name, MOTD, difficulty
  - Add `WHITELIST` or `OPS` for your username

## Note for Codespaces
Ports are forwarded automatically in Codespaces. For playing with friends from outside, use ngrok or a VPS.

Enjoy! ⚒️🌍