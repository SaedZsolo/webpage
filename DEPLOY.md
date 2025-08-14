# Deploy útmutató (Flask + Oracle + Nginx)

## 1) Környezeti változók
Másold le `.env.example` fájlt `.env` néven, és töltsd ki a DB adatokat:
```
cp .env.example .env
# szerkeszd:
# DB_USER=...
# DB_PASS=...
# DB_DSN=...
# FLASK_DEBUG=0
```

## 2) Telepítés
```
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## 3) Fejlesztői futtatás (helyben)
```
export FLASK_DEBUG=1
python backend_flask.py
```
Majd nyisd meg: http://127.0.0.1:5000

## 4) Éles futtatás Gunicorn-nal
```
gunicorn -w 4 -b 127.0.0.1:5000 backend_flask:app
```

## 5) Nginx reverse proxy példa
```
server {
    listen 80;
    server_name sajatdomain.hu;

    location /static/ {
        alias /var/www/webapp/static/;
        access_log off;
        expires 30d;
    }

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 6) HTTPS (Let's Encrypt / certbot)
```
sudo certbot --nginx -d sajatdomain.hu
```
