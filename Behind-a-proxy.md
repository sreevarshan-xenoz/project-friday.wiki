> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Behind a proxy

`friday proxy set http://proxy.example.com:8080` makes FRIDAY's own requests (AI providers, web search, updates, page reads) go through that proxy; `socks5://` and `https://` URLs work too. It writes `HTTPS_PROXY` (and `NO_PROXY=localhost,127.0.0.1,::1` if you have none) to `friday.env`, which only you can read, and restarts FRIDAY. `friday proxy` shows the host only: a `user:password@` part is masked as `***`. `friday proxy off` removes it. On Windows, the same is the Proxy box on Settings, General. It covers FRIDAY, not your browser or other programs.
