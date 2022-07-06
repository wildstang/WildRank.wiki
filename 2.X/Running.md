# Running WildRank 2

One of the major improvements to WildRank in this release is the new [FastAPI](https://fastapi.tiangolo.com)/[Uvicorn](https://www.uvicorn.org) based web server. This server has vastly improved performance over the previous Python http.server based implementation while supporting even more extra features.

The server is run from the repository root and can be started with just one command:
```
uvicorn --host 0.0.0.0 --app-dir python server:app
```
This starts the server such that it can be accessed via any IP address that leads to the current machine at port 80 (you may require elivated permissions to use [well-known ports](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers#Well-known_ports) port like 80). A custom port can be used with the `---port` argument and the number of workers (think threads) used by the server (to increase performance) can be set with the `--workers` argument. Finally, the server will look for an environment variable named `WILDRANK_PASSWORD` to set a password for POST requests. For development purposes I often use this command:
```
WILDRANK_PASSWORD=test uvicorn --host 0.0.0.0 --port 8080 --workers 1 --app-dir python server:app
```
The app can then be accessed in your web browser at http://localhost:8080