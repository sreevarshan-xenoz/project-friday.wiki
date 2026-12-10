> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Local AI on a small computer

`friday setup-ai local` picks a model that fits the memory it may use (Light is a quarter of the computer's memory, Balanced half, Most three quarters). The smallest it offers is a Tiny model, Qwen3-0.6B (about 0.6 GB to download, about 1 GB of memory while it answers, text only, Apache-2.0), so a 4 GB computer's Light preset, or a 2 GB computer's Balanced, still answers a little on its own and offline. Tiny models are for short, simple asks: cloud models still answer first while you are online and the Tiny one backs them up, and below 1 GB of budget it still says there is too little memory.

On a computer with less than 6 GB of memory, FRIDAY's own llama.cpp keeps the model's context (its KV cache) in 8 bits instead of 16. At FRIDAY's 8K context that takes about 400 MB off: Qwen3-0.6B went from 1.57 GB to 1.16 GB in a test on a laptop CPU, with the same answers to five fixed questions. The cost is time: on a CPU the first answer after a pause came about twice as slow (warm answers a little slower), which is why bigger computers keep the full cache. `friday feature small-kv-cache off` turns it off. Ollama has the same setting in its own service (`OLLAMA_KV_CACHE_TYPE=q8_0` with `OLLAMA_FLASH_ATTENTION=1`); FRIDAY doesn't change Ollama's service for you.
