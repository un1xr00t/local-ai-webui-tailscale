# Self-Hosted Local AI with Ollama, Open WebUI, Docker, and Tailscale

![Self-Hosted Local AI Banner](assets/banner.png)

<img width="1536" height="1024" alt="ea002a39-8d9c-4996-b6a2-1c7b634b62f6" src="https://github.com/user-attachments/assets/4a569cd1-c76d-4b35-8722-c315a7b055bc" />


A private local AI setup that runs models on your own Linux machine using **Ollama**, provides a web chat interface through **Open WebUI**, and allows secure remote access through **Tailscale** without exposing the service to the public internet.

This repository documents a practical homelab-style setup for running local models from a phone, laptop, or desktop while keeping the AI stack self-hosted.

## What This Setup Does

- Runs local AI models with Ollama
- Provides a browser-based interface with Open WebUI
- Uses Docker to run Open WebUI
- Uses Tailscale Serve for private remote access
- Keeps access limited to your Tailnet
- Avoids public router port forwarding
- Supports GPU acceleration when available
- Includes troubleshooting notes for Docker networking issues

## Architecture

```text
Phone / Laptop / Remote Device
        |
        | Tailscale VPN
        |
https://your-machine.your-tailnet.ts.net
        |
        | Tailscale Serve
        |
Open WebUI on localhost:8080
        |
        | Ollama API
        |
Ollama on localhost:11434
        |
        | Local Models
        |
GPU / CPU on the host machine
```

## Recommended Security Model

This setup is designed around private remote access.

```text
Public internet exposure: No
Router port forwarding: No
Remote access method: Tailscale
Open WebUI auth: Yes
Ollama public exposure: No
```

Do not expose Ollama or Open WebUI directly to the public internet unless you fully understand the security risk and add proper authentication, firewalling, and reverse proxy hardening.

## Hardware Notes

This setup works on many Linux systems, but model size depends heavily on available RAM and VRAM.

General guidance:

| VRAM | Practical Model Range |
|---:|---|
| 8 GB | 7B to 8B quantized models |
| 12 GB | 7B, 8B, and some 13B quantized models |
| 16 GB | 13B class models and some larger quantized models |
| 24 GB | 30B to 34B quantized models, depending on quantization and context size |
| 48 GB+ | Larger quantized models may work, depending on backend, split behavior, and context size |

Important notes:

- Quantized models are usually the best option for local use.
- Higher context lengths use significantly more memory.
- Multi-GPU systems do not always behave like one large pooled GPU.
- A 24 GB plus 24 GB GPU setup does not automatically equal one simple 48 GB VRAM pool for every model.
- Always test models with realistic prompts before assuming they are stable.

## Tested Model Examples

Example Ollama models that work well for a local AI stack:

```bash
ollama pull llama3.1:8b
ollama pull qwen2.5-coder:32b
ollama pull deepseek-r1:32b
ollama pull mistral-small
ollama pull dolphin3
ollama pull dolphin-mistral
ollama pull dolphin-mixtral
```

Use cases:

| Model | Purpose |
|---|---|
| `llama3.1:8b` | Fast general chat |
| `qwen2.5-coder:32b` | Coding and scripting |
| `deepseek-r1:32b` | Reasoning-style testing |
| `mistral-small` | General local assistant use |
| `dolphin3` | Flexible local chat |
| `dolphin-mistral` | Lightweight local chat |
| `dolphin-mixtral` | Heavier local model testing |

## 1. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Enable and start the service:

```bash
sudo systemctl enable --now ollama
```

Test Ollama:

```bash
curl http://127.0.0.1:11434/api/tags
```

Check the service:

```bash
systemctl status ollama --no-pager
```

Pull a test model:

```bash
ollama pull llama3.1:8b
ollama run llama3.1:8b
```

## 2. Install Docker

Install prerequisites:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
```

Add Docker's official GPG key:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add Docker's repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Enable Docker:

```bash
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker
```

Test Docker:

```bash
docker --version
docker compose version
docker run hello-world
```

## 3. Run Open WebUI with Docker Host Networking

This setup uses Docker host networking because it avoids common Docker-to-host routing problems when Open WebUI tries to reach Ollama.

```bash
docker run -d \
  --name open-webui \
  --restart always \
  --network host \
  -e OLLAMA_BASE_URL=http://127.0.0.1:11434 \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

Open WebUI should now be available locally at:

```text
http://127.0.0.1:8080
```

Test it:

```bash
curl -I http://127.0.0.1:8080
```

Check the container:

```bash
docker ps
docker logs open-webui --tail=100
```

## 4. Connect Open WebUI to Ollama

Open Open WebUI in your browser:

```text
http://127.0.0.1:8080
```

Create your first account. The first account becomes the admin account.

Then go to:

```text
Admin Panel > Settings > Connections
```

Set the Ollama API URL to:

```text
http://127.0.0.1:11434
```

Save the setting.

Restart Open WebUI:

```bash
docker restart open-webui
```

Refresh the page and check the model dropdown.

## 5. Install Tailscale

Install Tailscale:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

Start and authenticate:

```bash
sudo tailscale up
```

Check status:

```bash
tailscale status
tailscale ip -4
```

Install Tailscale on your phone or laptop, then sign into the same Tailnet.

## 6. Expose Open WebUI Privately with Tailscale Serve

Open WebUI is running locally on port `8080`. Use Tailscale Serve to make it reachable only inside your Tailnet.

```bash
sudo tailscale serve --bg localhost:8080
```

Check the Serve status:

```bash
tailscale serve status
```

Expected output will look similar to this:

```text
https://your-machine.your-tailnet.ts.net (tailnet only)
|-- / proxy http://localhost:8080
```

From your phone or another Tailnet device, open:

```text
https://your-machine.your-tailnet.ts.net
```

## 7. Firewall Hardening

Enable UFW and allow only what is needed.

```bash
sudo ufw allow OpenSSH
sudo ufw allow in on tailscale0
sudo ufw deny 8080
sudo ufw deny 11434
sudo ufw enable
sudo ufw status verbose
```

Why deny `8080` and `11434`?

- `8080` is Open WebUI on the host.
- `11434` is Ollama.
- Tailscale Serve can still access `localhost:8080`.
- The deny rules help prevent normal LAN or public access.

## 8. Reboot Persistence

Enable services:

```bash
sudo systemctl enable --now ollama
sudo systemctl enable --now docker
sudo systemctl enable --now tailscaled
```

The Open WebUI Docker container was started with:

```text
--restart always
```

Verify:

```bash
docker inspect open-webui --format='{{.HostConfig.RestartPolicy.Name}}'
```

Expected:

```text
always
```

Reboot test:

```bash
sudo reboot
```

After reboot:

```bash
systemctl status ollama --no-pager
systemctl status docker --no-pager
systemctl status tailscaled --no-pager
docker ps
tailscale serve status
```

## 9. Phone Setup

On your phone:

1. Install the Tailscale app.
2. Sign into the same Tailnet.
3. Turn on the Tailscale VPN.
4. Open your Tailscale Serve URL.
5. Log into Open WebUI.
6. Select a model.
7. Run a query.

You can also add the Open WebUI URL to your phone's home screen.

## Troubleshooting

### Open WebUI loads but models do not appear

Check Ollama:

```bash
curl --max-time 5 http://127.0.0.1:11434/api/tags
ollama list
```

Check Open WebUI:

```bash
docker ps
docker logs open-webui --tail=100
```

Verify the Open WebUI Ollama URL:

```text
Admin Panel > Settings > Connections
```

It should be:

```text
http://127.0.0.1:11434
```

Restart Open WebUI:

```bash
docker restart open-webui
```

### Docker bridge networking cannot reach Ollama

A common issue is that Open WebUI running in Docker bridge mode cannot reach Ollama on the host.

Symptoms:

```bash
docker exec -it open-webui curl --max-time 5 http://host.docker.internal:11434/api/tags
```

returns:

```text
Connection timed out
```

Or:

```bash
docker exec -it open-webui curl --max-time 5 http://172.17.0.1:11434/api/tags
```

also fails.

The clean fix used in this setup is to run Open WebUI with host networking:

```bash
docker rm -f open-webui

docker run -d \
  --name open-webui \
  --restart always \
  --network host \
  -e OLLAMA_BASE_URL=http://127.0.0.1:11434 \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

Then update Tailscale Serve:

```bash
sudo tailscale serve reset
sudo tailscale serve --bg localhost:8080
```

### Open WebUI works locally but not from phone

Check Tailscale:

```bash
tailscale status
tailscale serve status
```

Make sure your phone:

- Has Tailscale installed
- Is signed into the same Tailnet
- Has the VPN toggle enabled
- Is opening the HTTPS Tailscale Serve URL

### Ollama is not using GPU

Check NVIDIA visibility:

```bash
nvidia-smi
```

Run a model and watch GPU usage:

```bash
ollama run llama3.1:8b
```

In another terminal:

```bash
watch -n 1 nvidia-smi
```

### Check which model is currently loaded

```bash
ollama ps
```

## Useful Commands

List models:

```bash
ollama list
```

Run a model:

```bash
ollama run llama3.1:8b
```

Show active Ollama runners:

```bash
ollama ps
```

Restart Ollama:

```bash
sudo systemctl restart ollama
```

Restart Open WebUI:

```bash
docker restart open-webui
```

View Open WebUI logs:

```bash
docker logs open-webui --tail=100
```

View Tailscale Serve status:

```bash
tailscale serve status
```

Stop Tailscale Serve:

```bash
sudo tailscale serve reset
```

Update Open WebUI:

```bash
docker rm -f open-webui
docker pull ghcr.io/open-webui/open-webui:main

docker run -d \
  --name open-webui \
  --restart always \
  --network host \
  -e OLLAMA_BASE_URL=http://127.0.0.1:11434 \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

The `open-webui` Docker volume keeps your Open WebUI data:

```bash
docker volume ls | grep open-webui
```

## Lessons Learned

- Ollama can work perfectly on the host while Open WebUI still fails to see models because of Docker networking.
- `host.docker.internal` may not work reliably on every Linux Docker setup.
- Docker bridge IP testing is useful, but host networking is the simplest fix when bridge routing becomes annoying.
- Tailscale Serve is a clean way to access Open WebUI remotely without opening public ports.
- Open WebUI should have authentication enabled before remote access is used.
- VRAM determines what model sizes are practical.
- Quantized models make local AI much more usable.
- Multi-GPU systems require testing because not every model or runtime treats multiple GPUs like one shared VRAM pool.
- Firewall rules should block direct access to Open WebUI and Ollama while allowing access through Tailscale.

## Final Working Pattern

```text
Ollama:
  http://127.0.0.1:11434

Open WebUI:
  http://127.0.0.1:8080

Docker:
  Open WebUI runs with --network host

Tailscale:
  Tailscale Serve proxies HTTPS to localhost:8080

Remote access:
  https://your-machine.your-tailnet.ts.net

Public exposure:
  None
```

## Suggested Repository Layout

```text
.
├── README.md
├── LESSONS_LEARNED.md
├── assets/
│   └── banner.png
└── scripts/
    └── collect-local-ai-setup.sh
```

## Disclaimer

This project is for personal homelab, research, and private self-hosted AI use. Do not expose local AI services directly to the public internet without proper authentication, access controls, monitoring, and security hardening.
