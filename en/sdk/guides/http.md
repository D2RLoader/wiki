---
title: HTTP Requests
description: Send asynchronous HTTPS and loopback HTTP requests.
published: true
date: '2026-12-07T00:57:59.369Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.369Z'
---

# HTTP Requests

`HttpService` sends GET, POST, PUT, PATCH, DELETE, and HEAD requests to `https://` URLs. It also sends HTTP requests to `localhost`, `127.0.0.1`, and `[::1]`. `send` copies the URL, headers, and body before it returns. A request uses no thread while it waits for the network. The response callback runs on a D2RLoader worker thread, never on the UI or game thread. At most 8 worker threads run callbacks, and one thread runs the callbacks of many requests, one after the other. So keep a callback short, and do not keep request state in a `thread_local` variable. Queue UI or game work through `ThreadService` when a response must affect D2R.

Local HTTP requests do not use a proxy or follow redirects. HTTPS requests keep normal certificate and host-name checks. HTTPS redirects can remain on HTTPS. They cannot redirect to HTTP. A transport success may still have an HTTP error status such as 404. The response headers, strings, and body are borrowed and valid only during the callback. Zero timeout and response-limit fields use the documented defaults. `cancel` stops a request and suppresses its callback. When the response is ready and its callback is queued or running, `cancel` returns `Busy`. D2RLoader also cancels every outstanding request when the plugin unloads.

A plugin can have at most 128 requests open at the same time, and all plugins together at most 1,024. A request counts from `send` until its callback returns or `cancel` succeeds. When a new request would go over a limit, `send` returns `Busy`.

D2RLoader does not keep cookies. Each request starts with no cookies. A cookie that a response sets is not sent with a later request. It is also not sent when the same request follows a redirect. To keep a session, read the `Set-Cookie` response header and send a `Cookie` request header yourself.

`timeoutMs` limits the whole request: the connection, the request, the response headers, and the whole body. When the time ends, the callback gets `Timeout`. For example, with `timeoutMs = 1000`, D2RLoader stops a server that sends its body slowly after about 1 second. D2RLoader sends requests with WinHTTP, the HTTP library of Windows.

