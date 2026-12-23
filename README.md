# OpenSocial BD

Content calendar • পোস্টের ক্যালেন্ডার. Local single-user edition, MIT.

Open index.html directly or run `python3 -m http.server 8102 --bind 127.0.0.1` in this directory. Open the printed address. For Docker run `docker build -t opensocial-bd .` then `docker run --rm -p 127.0.0.1:8080:80 opensocial-bd` and visit http://localhost:8080.

Use a dedicated browser profile and origin. Records live in localStorage, unencrypted. Clearing browser data removes them. Export JSON regularly. Never commit exports or enter credentials. No server sync, provider API, automated actions or authentication.

Times follow your device clock. Planned items show due status while open. Copy the caption to publish manually. No background scheduler.

## Smoke test
Add an entry, change its status, reload and check persistence. Search for its reference, export and inspect JSON, then delete the test entry.
