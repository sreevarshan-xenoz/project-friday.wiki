> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Other ways to ask

```
friday ask --region      drag out an area of the screen and ask about it
friday ask --web "..."   search the web and answer with sources
                         ("search ..." and "look up ..." do the same)
friday ask --follow-up   ask about the last answer
```

A web page you ask about ("summarize https://…") is read by FRIDAY's headless Chrome. `friday obscura install` adds obscura, a much smaller browser (about 30 MB instead of hundreds, a third of a second for an ordinary page), which then reads pages first; Chrome still steps in for a page it can't read. It comes from obscura's own release, a version FRIDAY pins and checks by checksum (CI tries each new one before it moves the pin). It refuses addresses on your own network, like Chrome does here. `friday obscura remove` takes it away; `friday feature obscura-reader off` keeps it but stops using it.

Web search happens only when you ask for it, and never in private mode.

When a goal you gave has a step that opens a web page, FRIDAY fetches the page straight from its site, so the address goes to that site and nobody else. If that fetch fails or reads nothing, FRIDAY can ask a page-reader gateway (r.jina.ai, a third-party service) to read it instead; the page's address then goes to that company. That is off by default: `friday feature web-fetch-gateway on` turns it on, `off` turns it off again, with no restart. The gateway is only ever a fallback after the direct fetch, never first, never in private mode, and never for an address on this computer or your network. A goal's web step never fetches a numeric address on this computer or your network (`127.0.0.1`, `192.168.x.x`, `10.x.x.x`, `localhost`), so a planned step can't be pointed at your own services; to read a page from your own machine, open it in your browser. In private mode, and after `friday panic`, a goal's web search, page fetch, web-assistant step and YouTube lookup are refused with a plain sentence before anything is sent.

Private mode does not stop package installs by default: they contact the package mirrors, and they are steps that always ask you first. If you want nothing to leave this computer, installs included, turn on the `private-blocks-installs` switch (Settings > Features, or `friday feature private-blocks-installs on`; it is off until you do). While private mode or `friday panic` is on, FRIDAY then refuses to install or update a package, or to run a package-manager command that fetches from a mirror (`pacman -S`, `apt install`, `winget install`, `pip install`, `npm install`, `cargo install` and the like) from a terminal step, before it asks, and says why. Ordinary builds and runs (`cargo build`, `go test`, `npm run build`), read-only queries (`pacman -Qs`, `pip list`) and removing a package contact no mirror and are not refused by this switch.
