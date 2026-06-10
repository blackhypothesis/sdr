# Build Docker Image
```bash
docker build -t blackhypothesis/fedora-sdr-build .
```

# Run Docker Image
```bash
docker run --rm --privileged -it blackhypothesis/fedora-sdr-build:latest bash
```