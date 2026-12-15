# Security tools and controlled lab

## 1. Start the local target

From the repo folder, run:

```sh
docker compose up -d juice-shop
```

Visit <http://127.0.0.1:3000>. The Compose file binds the app to loopback and puts lab containers on an internal Docker network. Do not change the port binding to `0.0.0.0` or forward it from your router.

## 2. Nmap: one local port

After confirming Juice Shop is running, scan only the lab address and port:

```sh
nmap -sV -p 3000 127.0.0.1
```

`-p 3000` limits the requested port; `-sV` asks Nmap to identify the service. Record the exact output and Nmap version. If the app is stopped, the port may appear closed; that is a useful setup check, not a security finding. Do not add a subnet, range, or other host to this command.

## 3. Wireshark: observe local browser traffic

1. Open Wireshark and select the loopback capture interface. On Windows, this may be named **Adapter for loopback traffic capture** and requires Npcap.
2. Start capturing, visit `http://127.0.0.1:3000`, click a public page or product, then stop the capture.
3. Use this display filter:

   ```text
   tcp.port == 3000
   ```

4. Note the source/destination addresses, TCP setup, and whether HTTP request/response details are visible. This is local HTTP traffic, so do not enter personal data. A capture can contain sensitive content; keep it local and don't commit it.

## 4. Burp Suite: inspect ordinary requests

1. Start Burp Suite and use its built-in browser.
2. Visit only `http://127.0.0.1:3000`.
3. Add `127.0.0.1:3000` to the target scope and filter Proxy HTTP history to in-scope items.
4. Browse the home page without submitting personal information. Inspect one ordinary request and response: method, path, status, content type, and any visible security-related headers.
5. Do not send modified requests, fuzz inputs, brute-force logins, or follow links to external sites for this exercise.

## 5. ZAP: passive baseline scan

With Juice Shop running, execute:

```sh
docker compose run --rm zap-baseline
```

This uses the official ZAP Docker baseline script, which spiders briefly and reports passive alerts. It is not configured for an active scan. Save a short summary in the lab record; avoid committing raw output if it contains session data. Alerts can be version-dependent and need manual review.

If Compose cannot pull the image, check that Docker is running and retry the pull/start later. Don't switch to a public target as a workaround.

## 6. Clean up

```sh
docker compose down
```

## Observation prompts

- Did Nmap find the expected local port? What service name did it identify, and how certain is that identification?
- Which parts of a normal page load appeared in Wireshark? What does local HTTP expose to someone with access to the capture?
- What request methods and response status codes did Burp show during normal browsing?
- Which ZAP alerts were informational or low risk? What evidence would be needed before calling any alert a confirmed issue?
- Did any result differ from expectations? Record the difference rather than changing the target scope.
