# 起動
## docker
```
cd docker
``` 
```
docker compose -f docker-compose.middleware.yaml up -d
```
## api
```
cd api
openssl rand -base64 42
flask db upgrade
```
```
flask run --host 0.0.0.0 --port=5001
```

```
cd api
```
```
celery -A app.celery worker -P gevent -c 1 -Q dataset,generation,mail --loglevel INFO
```
## web
```
cd web
npm run build  
```
```
npm run start
```
# 開発コンテナメモ



改行コードの違いで変更ファイル扱いにならないようにする  
`it config core.autocrlf true`

