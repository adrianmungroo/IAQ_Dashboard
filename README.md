# IAQ Dashboard

One file (`index.html`) reads the IAQ Google Sheet and draws live charts. 

Run locally: `python -m http.server 8765` in this folder, then open http://localhost:8765/. Change the port from 8765 if you want. 

Missing packets & inactive sensors show as gaps in the lines, never as zeros.
