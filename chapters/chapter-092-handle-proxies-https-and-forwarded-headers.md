# Chapter 092 - Handle Proxies, HTTPS, and Forwarded Headers

Production apps often sit behind a reverse proxy or load balancer. The proxy accepts the public connection, may terminate HTTPS, and forwards a request to the application. The app needs a trustworthy way to know the original client address and whether the original request used HTTPS.

## Understand forwarded headers

Proxies commonly send headers such as `X-Forwarded-For` and `X-Forwarded-Proto`. Uvicorn can use these headers when proxy-header support is enabled, but it must trust only the proxy addresses that actually set them.

```bash
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips="10.0.0.10"
```

Replace `10.0.0.10` with the private address or network of your trusted proxy. The example is not a universal address. Uvicorn's defaults trust local loopback addresses; configure the real proxy path for your deployment.

## Do not trust arbitrary clients

A direct client can send a fake `X-Forwarded-For` header. If the app trusts all sources, the client may spoof its apparent address or scheme. Do not set `--forwarded-allow-ips="*"` unless the application can only be reached through trusted proxies that remove incoming forwarded headers and write their own.

If a proxy chain has several hops, understand which hop creates or appends each header. Trust only the known chain, and configure the edge proxy to sanitize the headers it receives from the public internet.

## Terminate HTTPS safely

A common arrangement is HTTPS from the user to a load balancer, then a protected internal connection to the app. The proxy must set the forwarded protocol correctly, and the app should only trust that value from the proxy. Redirect HTTP to HTTPS at the trusted edge or through carefully configured application middleware.

Use secure cookie settings (`Secure`, `HttpOnly`, and an appropriate `SameSite`) for browser sessions. Do not rely on the forwarded protocol alone as proof of identity; it only describes how a trusted proxy reports the connection.

## Prefix deployments and root path

If a proxy mounts the app under a URL prefix such as `/api`, configure the deployment and ASGI `root_path` consistently so generated URLs and documentation routes include the right prefix. Ensure only the proxy can reach the backend directly if the topology depends on proxy-provided metadata.

## Exercises with answers

1. **What does `X-Forwarded-Proto` tell the app?**  
   **Answer:** The protocol the client used to reach the proxy, such as HTTP or HTTPS, as reported by that proxy.

2. **Why not trust forwarded headers from every client?**  
   **Answer:** A client can forge them and spoof its apparent address or scheme.

3. **What must a trusted edge proxy do with incoming forwarded headers?**  
   **Answer:** Sanitize or replace untrusted values before setting the values the application will trust.

4. **Does a trusted forwarded HTTPS value replace authentication?**  
   **Answer:** No. It describes transport context and does not identify or authorize the user.

## Coding challenge: choose the trusted proxy setting

Your app is reachable only from a reverse proxy at `10.20.0.5`. Configure Uvicorn to accept forwarded headers only from that proxy.

**Solution:**

```bash
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips="10.20.0.5"
```

The network firewall should also prevent public clients from reaching the app port directly. If the proxy's address changes or a network is used, update the trusted configuration to match the actual topology.

**Expected behavior:** Uvicorn interprets forwarded headers from the configured proxy address. Headers from other connecting clients are not trusted for client address and scheme information.

## Recap

- Proxies can provide original client and scheme information in forwarded headers.
- Trust only the proxy addresses that sanitize and set those headers.
- Terminate HTTPS at a trusted edge and preserve secure cookie settings.
- Keep backend access restricted and configure path prefixes consistently.

## References

- [FastAPI behind a proxy](https://fastapi.tiangolo.com/advanced/behind-a-proxy/)
