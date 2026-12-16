> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Public free models

Groq, Cerebras, SambaNova, Cloudflare Workers AI, Gemini, NVIDIA NIM and OpenRouter's free models give out free
keys, but their free tiers may keep or train on what is sent (SambaNova's free
tier allows 20 requests and 200K tokens a day per model, with no written
retention terms). Add a key with
`friday setup-ai --keep-others groq`, then turn it on with
`friday free-tiers on groq`: it says so in red first.

Cloudflare Workers AI gives 10,000 Neurons a day free with no card, and Cloudflare's
data-usage docs say it does not train on customer content; it is still a public
tier, so treat it as public. It needs two values, an API token and your account
id (not secret; both in the Cloudflare dashboard): `friday setup-ai
--keep-others cloudflare-workers-ai`, then `friday free-tiers on
cloudflare-workers-ai`. Typed questions only, never a default or a fallback.

apisfreellm.com is also the last-resort fallback when every other model has
failed: on by default, for a plain typed question only (never a screen,
selection, clipboard or memory), and `friday free-tiers off apisfreellm` turns
it off. `friday free-tiers on apisfreellm` needs no key at all: apisfreellm.com
answers with one ~35B model (`free-ai`, 32k context, about 10,000 requests a
day). It names no operator and no terms, and it records each request's IP
address and reads every prompt, so never send it anything private.

FreeInference, a free research service run by Harvard SEAS's MadSys lab, has
three free models (DeepSeek V4 Flash and GLM 5.3 Flash with 1M tokens of
context, Qwen 3.6 35B with 262k). Sign up with an email at freeinference.org,
then `friday setup-ai --keep-others freeinference` and
`friday free-tiers on freeinference`. It logs every prompt and answer for
research and may publish anonymised data from them, and it publishes no rate
limits, so treat it as public too.

FreeAI (freeai.com) is an ad-supported free gateway that sends each question to
whichever free provider answers (model `auto/coding:free`, or a named free
model), with no daily cap and up to 100 requests a minute per account. Create
your own account and copy its token from Settings > API (FRIDAY never makes an
account or a token for you), then `friday setup-ai --keep-others freeai`: it
shows its red warning first and asks before it takes the token (`--yes` from a
script; `FREEAI_MODEL=<id>` picks another model, which is kept in `friday.env`).
Turn it on with `friday free-tiers on freeai`, which warns again. Some providers
behind it may train on what they receive, some are flagged "terms: caution" in
FreeAI's own list, and FreeAI keeps your chats until you delete them, so never
send it anything private. It has the guard always on, whatever
`free-tiers-everywhere` says: only a plain typed question goes there, never the
screen, a selection, the clipboard, memory, a page, a file or anything spoken,
and nothing in private mode. When FreeAI says its free limit is reached (HTTP
429 or 402) FRIDAY goes on to the next model. FRIDAY only calls its API address
(`https://www.freeai.com/api/v1`), never its website or ad tags, and every
request is in `friday sent`.

Your own endpoint: any OpenAI-compatible service you picked yourself. Directories
such as uncensoredapi.pages.dev list hosted models (DeepSeek V4.1 Flash, GLM-5.3,
Inkling 2 Mini, Qwen3.8-27B and others, some with safety training removed) with
the providers that serve them, their prices and base URLs. Pick one there, then
`friday setup-ai --keep-others custom` (the https address ending in `/v1`, the
model ids exactly as the provider writes them, comma separated, then your key)
and `friday free-tiers on custom`. FRIDAY cannot vouch for any of those
providers: most name no operator or terms, and each sees every question you
send it, so it is a public tier with the guard always on: only a plain typed
question goes there, never the screen, a selection or memory, whatever
`free-tiers-everywhere` says. It is never used on its own. `friday free-tiers list`
shows which are on; `friday free-tiers off groq` stops using one.

Once on, it answers like your other models, the screen and selections too.
To keep them to questions you typed with nothing added (not the screen, a
selection, the clipboard, a file, a page, your memory, the about-me line or
earlier turns), switch on the guard: `friday feature free-tiers-everywhere off`
(Settings → Features). Private mode still keeps every ask on this computer.
`friday feature free-tiers off` stops using all of them.

By default, FRIDAY only uses named `:free` models on Kilo and never sends asks
to Kilo's `kilo-auto/free` router or unnamed stealth models. If you do not mind
free providers using prompts to improve their services, run
`friday free-models-train yes` to allow `kilo-auto/free` and stealth free
models and try Kilo and the other keyless free models first (ahead of local
probes; your own API keys still win). Check or change this any time with
`friday free-models-train status` or `friday free-models-train no`. Free model
providers may log your prompts and use them to improve their services. FRIDAY
sends them only what you type, never when private mode is on. You can change
this any time with `friday free-models-train no`.
