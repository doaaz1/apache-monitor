# Problems Found and Solutions

Issues encountered while installing, running and testing the system, with their causes and the solutions applied.

| Problem | Cause | Solution |
|---------|-------|----------|
| AH00558 warning in `error.log` | Apache cannot determine its fully qualified domain name | Harmless warning. Add a global `ServerName` directive (see the Apache configuration notes in the main report). |
| HTTP 408 entries in `access.log` | A client opened a connection and sent no request (typical browser behaviour) | No action needed. Normal log noise. |
| Dashboard not reachable from the laptop (`ERR_CONNECTION_REFUSED` on `localhost:8080`) | Sentinel listens inside the Ubuntu server, not on the laptop | Create an SSH tunnel with `ssh -L 8080:localhost:8080 user@server-ip` and keep that window open. |
| Browser showed only a placeholder page ("System setup is ready") | The server held an older copy of the project without the dashboard files | Uploaded the latest project version to the server (`scp` and `unzip`), made the scripts executable and restarted the back-end. |
| Tunnel window prints many "connect failed: Connection refused" lines | The browser keeps requesting the back-end while it is stopped (expected during test T15) | Start the back-end again with `./scripts/start_backend.sh`. |
| SSH message "client_loop: send disconnect: Connection reset" | The SSH session dropped after restarting services | Reconnect over SSH and restart the back-end if needed. The dashboard reports the loss as "backend unreachable". |
