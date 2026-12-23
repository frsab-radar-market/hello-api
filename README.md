# Hello API

## Build and test

On Windows, run:

```powershell
.\mvnw.cmd -B package
```

## Build and run the container

Build an image for x86_64 Kubernetes nodes, then publish port 8080:

```powershell
docker buildx build --platform linux/amd64 -t hello-api:local --load .
docker run --rm -p 8080:8080 hello-api:local
```

The application runs as a non-root user and listens on port 8080. Check the endpoint:

```powershell
curl.exe http://localhost:8080/api/hello
```

It returns `{"msg":"hello"}`.
