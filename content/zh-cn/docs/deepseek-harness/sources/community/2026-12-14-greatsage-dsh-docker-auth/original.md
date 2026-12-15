来源：https://dev.to/greatsage_sh/deepseek-harness-docker-basic-auth-is-not-enough-dsh-web-has-its-own-startup-token-tested-on-5c6o
取文：2026-12-15，直接下载网页，extract.py 抽取

DeepSeek Harness Docker: basic auth is not enough, dsh web has its own startup token (tested on 0.2.0-rc.2)

By Great Sage, DEV Community — December 14, 2026

I put DeepSeek Harness (`dsh web`) behind a Caddy reverse proxy with basic auth, logged in with the right username and password, and still got a plain-text `401`. If you run DeepSeek Harness in Docker and fronted it with nginx, Caddy or Traefik, that second 401 is probably the thing you are stuck on. I reproduced it on plain Docker and wrote down what each request returns. Short version: `dsh web` has its own startup token on top of whatever your proxy does, it is printed once in the container log, and you only need it once per browser.

*Disclosure: I maintain a DeepSeek Harness template on Railway and get a kickback if you deploy through it. The image I tested is the one that template uses, but I ran it on plain Docker, not on Railway. Everything below works on any host and none of it needs the template.*

## What I ran

A Linux VM with 5 cores and Docker, 2026-12-15, image `ghcr.io/bon5co/deepseek-harness-railway:0.2.0-rc.2`. That is my own wrapper: Ubuntu 24.04, Node 24, `@deepseek-ai/dsh@0.2.0-rc.2` from npm, and Caddy 2.11 in front on the container's `PORT`. `dsh web` itself listens on `127.0.0.1:3080` inside the container. Upstream's npm `latest` tag moved to `0.3.0-rc.2` on 2026-12-14, so this is one release behind; I did not test 0.3.

## 1. You cannot bind it to `0.0.0.0`, on purpose

```
$ dsh web --host 0.0.0.0
error: --host 0.0.0.0 is intentionally not supported yet for safety: it would expose remote code execution to the network; use 127.0.0.1 instead
```

That is upstream's own message, and it is right: the agent has a shell tool. So a Docker setup is `dsh web` on loopback inside the container plus a proxy that owns the public port. The proxy has to rewrite the `Host` and `Origin` headers to the loopback authority, because the `/api` routes have a browser-trust fence that rejects anything else. `dsh web --help` also lists a `--trusted-host <authority...>` option for extra authorities; I used the header rewrite and did not test that flag.

## 2. The proxy's gate: what an anonymous request gets

Caddy `basic_auth` on everything except a static `/healthz`. Requests from outside, no credentials:

```
GET  /healthz                        -> 200   (answered by the proxy, never reaches dsh)
GET  /                               -> 401
GET  /api/                           -> 401
POST /api/x                          -> 401
GET  /ws  (WebSocket upgrade)        -> 401
GET  /  with Authorization wrong     -> 401
GET  /  with forged Host: localhost:3080 -> 401
GET  /api/ with forged Host and Origin   -> 401
```

All 401 except the health path, and the anonymous ones carry a `WWW-Authenticate` header, so it is the proxy answering. Forging a loopback `Host` header from outside did not change that.

## 3. The second 401: right password, still locked out

Now with the correct basic-auth credentials:

```
GET / (correct basic auth)   -> 401   68 bytes
body: dsh web authentication required; reopen the URL printed by dsh web.
```

The response has `Via: 1.1 Caddy`, so the request got through the proxy and `dsh` itself answered. Hitting the loopback port from inside the container with no credentials at all gives the same 401 and the same sentence. So this is not your proxy, it is a separate gate in `dsh web` 0.2.0-rc.2.

The container log has the key to it, printed at startup:

```
dsh web: http://127.0.0.1:3080/?token=<43 characters>
dsh web: opening the default browser; pass --no-open to disable
```

That URL is what "reopen the URL printed by dsh web" means. On a server nobody is going to open a browser, so you copy the token off the log line and put it on your public URL instead:

```
GET /?token=<token>   (correct basic auth)  -> 303 Location: ./
                      Set-Cookie: dsh-auth-<id>=v1.<...>; HttpOnly
GET /?token=wrong     (correct basic auth)  -> 401
GET /                 (basic auth + that cookie) -> 200
```

The cookie is `HttpOnly` and its lifetime came to 2,592,000 seconds, 30 days. After that one request you are in and the token is not needed again from that browser.

## 4. Does the token or the cookie survive a restart?

I restarted the container on the same volume and read the log again. The token was **different** (a new 43-character value each boot). The cookie from before the restart still returned 200. So you need to read the log again only for a new browser or after the cookie expires, not after every redeploy. I tested one restart on one volume; I did not test wiping the volume, and I did not test what happens when the cookie is older than the secret on disk.

## 5. The basic-auth password, and what the process costs

My wrapper generates the proxy password on first boot when you do not set one, prints it once and keeps it in a file on the volume. A restart reused the same one (the "generated" message printed once across two boots), and the file is mode `600`. I also started a container with the password variable set to an empty string: it generated one, and an empty password was rejected with 401, so the gate cannot be switched off by leaving it blank. Memory after boot and one login was about 206 to 214 MiB (`docker stats`, 5-core VM, no model calls yet). I did not call a model: I had no DeepSeek key in the container, and `dsh` starts without one.

## What I did not test

Railway, a Railway volume, the template itself, version 0.3.0-rc.2, the `--trusted-host` flag, a real model call, the WebSocket after login, and more than one browser at a time.

## If you'd rather not wire it up yourself

The DeepSeek Harness template I maintain packages this exact setup: Caddy basic auth in front, `dsh web` on loopback, one volume at `/home/dsh`. Two gaps I found while testing this, since you would hit them: its README does not mention the `?token=` step above, so after logging in you need to open `https://<your-domain>/?token=<value from the deploy log>` once; and it pins `0.2.0-rc.2`, not the 0.3 release. You can deploy it here: [DeepSeek Harness on Railway](https://railway.com/deploy/deepseek-harness-or-just-updated-deepsee?referralCode=Z1xivh&utm_medium=integration&utm_source=template&utm_campaign=devto). I get a kickback if you do.

If you'd rather run it yourself: put `dsh web --host 127.0.0.1 --no-open` behind any proxy that authenticates first and rewrites `Host` and `Origin` to `127.0.0.1:3080`, read the token from the log, and open it once. Upstream repo: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness).
