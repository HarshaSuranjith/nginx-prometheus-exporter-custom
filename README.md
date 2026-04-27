# NGINX Prometheus 

> [!info] TLDR; Basic project to setup nginx with prometheus exporter


## NGINX Setup
```bash
# generate base nginx.conf
podman run --rm nginx:latest --entrypoint=cat /etc/nginx/nginx.conf > conf/nginx.conf
```

```conf
# add server block and stub_status to nginx.conf
{
    #gzip  on;

    server {
        listen 80;
        server_name localhost nginx;

        location /stub_status {
          stub_status;
        }
    }

    include /etc/nginx/conf.d/*.conf;
}
```

