# Starting

Welcome to the installation guide for the Calculator Web Service. This page will walk you through setting up everything you need to run the service, including dependencies and containerization options.

## Prerequisites

Before running the service, ensure you have the following installed:

### Windows

1. Install Go from the [official website](https://go.dev/dl/).
2. Install `jq` for JSON formatting:
   - Use `winget install jqlang.jq` (Windows 10+ recommended) or download it manually from [jq official site](https://stedolan.github.io/jq/download/).
   - Add `jq.exe` to your `PATH` environment variable.
3. Install Docker (optional but recommended):
   - Download and install Docker Desktop from [Docker's official site](https://www.docker.com/products/docker-desktop/).
   - Ensure WSL 2 backend is enabled for Windows compatibility.

### Linux (Debian/Ubuntu)

```sh
sudo apt update && sudo apt install -y golang jq docker.io
```

### macOS

```sh
brew install go jq docker
```

## Running the Service

### Without Docker

Run the service manually with Go:

```sh
go run main.go
```

The server will be available at `http://localhost:8080`.

### With Docker

If you prefer to run the service in a container:

Requried download .tar archive for platform Docker.

```sh
docker load -i path/to/file/calculator-server2.0.tar
docker run -p 8080:8080 calculator-server2.0
```

This will start the service inside a Docker container and expose it on port 8080.

## Open the .exe file(only Windows)

Download .zip archive release this repository, and extating to any folder.
And just open, but when write **Server is running on :8080.** 
Server run, and you log on site [localhost:8080](http://localhost:8080) open web-interface and to explorer to math.

## Next Steps

Once everything is installed, proceed to using the API or web interface. For details, visit the [[API Usage]] page.