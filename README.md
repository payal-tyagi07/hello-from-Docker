# Dockerized Portfolio Website on AWS EC2

My portfolio site, served by Nginx inside a Docker container on an Ubuntu EC2 instance.

**Live:** http://YOUR_PUBLIC_IP

## Run locally
```bash
git clone https://github.com/payal-tyagi07/hello-from-Docker.git
cd hello-from-Docker
sudo docker build -t portfolio-website .
sudo docker run -d -p 80:80 --restart unless-stopped --name portfolio portfolio-website
```
Open http://13.234.21.202

## Deploy on EC2
1. Launch an Ubuntu t3.micro instance and allow inbound HTTP (port 80).
2. Connect using EC2 Instance Connect.
3. Install Docker: `sudo apt update && sudo apt install -y docker.io git`
4. Run the commands above, then open the instance's public IP.

## Issues faced
- `Dockerfile` was missing from the repository: added and committed it.
- `docker: command not found` on EC2: installed Docker on the server.
- Site did not load on `172.31.x.x`: that is the private IP, so I used the public one.
