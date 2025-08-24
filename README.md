# OBS Remote - Mini Client

Allows basic remote operation of an OBS stream.

Motivation: toggle mute from a separate device (laptop, phone) without leaving full-screen app on the streaming device.

## Usage
- Enable Web Socket in OBS
- Open [index.html](index.html) in a browser or run the demo at https://marn.dev/obs-remote

## Vibe
Created with a two-shot vibe with ChatGPT 5 / Codex

Prompt:
```
let's make a small web client with a mute/unmute and start/stop stream button. other ideas for a simple browser client designed for basic stream operation?
```

Follow-up:
```
[Error] Failed to load resource: the server responded
with a status of 404 () (obs-ws.min.js, line 0)
[Error] Refused to execute https://unpkg.com/
obs-websocket-js@5/dist/obs-ws.min.js as script
because "X-Content-Type-Options: nosniff" was given
and its Content-Type is not a script MIME type.
[Error] ReferenceError: Can't find variable:
OBSWebSocket
        Global Code (127.0.0.1:117)
```

Result: fixed

```
I switched the library to an ES module import and
removed the broken CDN script.

What I changed

- Removed the failing <script src="https://unpkg.com/
obs-websocket-js@5/dist/obs-ws.min.js">.
- Converted the inline script to a module and
imported the client:
    - In index.html:
    - `<script type="module">`
    - `import OBSWebSocket from 'https://esm.sh/
obs-websocket-js@5';`
    - `const obs = new OBSWebSocket();
```