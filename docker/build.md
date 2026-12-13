Example application layout:

```text
app/
├── Dockerfile
└── app.py
```

Read Dockerfile from [examples/build/Dockerfile](examples/build/Dockerfile) to understand better

```bash
cd app
docker build -t hello-docker:1.0 .
docker run --rm hello-docker:1.0
```
