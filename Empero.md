> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Empero

Empero (`friday setup-ai empero`, using your own `EMPERO_API_KEY`) is paid per
token on the person's own key, so it counts toward `friday limit`. FRIDAY reads
its chat models from Empero's public list (api.empero.org/v1/models). Its
free models (priced at 0) are treated like Kilo's stealth models: they may
train on what is sent, so they are used only when you chose
`friday free-models-train yes`. It never answers in private mode, and it is
not offered screen context (no vision tier).
