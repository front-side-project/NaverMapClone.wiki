# Nginx

우리의 EC2는 ubuntu입니다. ubuntu에 맞춰서 nginx를 설치해 줍니다.

```bash
sudo apt-get install nginx
```

설치가 잘 됐는지 확인해 봅니다.

```bash
sudo systemctl status nginx
```

nginx의 기본 설정은 `/etc/nginx/nginx.conf`에 있고, 기본 디렉토리는 `/var/www/html`입니다.