

### Simple Docker Tests

```bash
docker run hello-world
```

```bash
docker run -d -p 8081:80 nginx:alpine
curl http://127.0.0.1:8081/
```

### Fix No Space Left

```bash
docker system prune -a
```