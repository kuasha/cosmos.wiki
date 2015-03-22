## Nginx configuration

```

server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /usr/share/nginx/html;
    index index.html index.htm;

    server_name yoursite.com localhost;

    location / {
        try_files $uri @proxy_to_app;
    }

    location @proxy_to_app {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_set_header X-Scheme $scheme;
        proxy_pass_header Server;

        proxy_pass   http://127.0.0.1:8080;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

```

## Supervisor configuration

Create runserver.sh inside the application root beside the ```cosmosmain.py```. You will have to fix the full path for the virtualenv:

```

#!/bin/bash

# Assuming you have created virtualenv at /home/ubuntu/appenv/
source /home/ubuntu/appenv/bin/activate

# Run the cosmos service at port 8080
python cosmosmain.py start-service 8080

```

## Supervisor config

```
[program:myservice]
user=myuser
autostart=true
autorestart=true
stderr_logfile=/var/log/supervisor/myservice.err.log
stdout_logfile=/var/log/supervisor/myservice.out.log
command=/home/myuser/app/runserver.sh
directory=/home/myuser/app/
```

