> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# A local engine you installed yourself

FRIDAY answers with any llama.cpp-style server running on `127.0.0.1:8080`
(`friday local-ai engines` lists it and the model it serves; `friday local-ai
use llamacpp <model>` makes it answer). That includes
[openset-llm](https://github.com/opensetlabs/openset-llm) (MIT), a CPU-only
engine that runs a 27B ternary model in 8 GB of RAM on x86-64 Linux with AVX2
or AVX-512: start it with `openset-llm serve` and its model shows as
`openset-llm`. FRIDAY does not install, bundle or start it, and it only ever
talks to it on this computer. It needs about 6 GB of RAM while it runs (on an
8 GB machine little is left for anything else), and its speed figures are its
authors' own.

[InferSSD](https://github.com/wici-ai/inferssd) (Apache-2.0, built on
llama.cpp) runs mixture-of-experts models larger than your memory by reading
the experts each token needs from a fast SSD: Qwen3.6-35B-A3B (22 GB) or
Qwen3.8 Flash Next (66 GB and up) on a computer with 16 to 32 GB of RAM and an
NVMe drive. `inferssd serve -m <model.gguf>` serves it on `127.0.0.1:8080`,
the same port as FRIDAY's own llama.cpp, so stop that one first (`systemctl
--user stop friday-llama.service`), then `friday local-ai use llamacpp
<model>`. Keep it on `127.0.0.1`: its API has no password, so never start it
with `--host 0.0.0.0`. On Linux its installer builds it from source (Git,
Python, a compiler, and CUDA or ROCm for a GPU); FRIDAY does not install or
pin it. The biggest models answer at a few words a second even on a large GPU,
too slow for a quick question; a 35B-A3B model is the practical size. Its
speed figures are its authors' own.

The same goes for any model you run yourself, including "uncensored" or
"abliterated" variants (safety training removed) pulled into Ollama or served
by llama.cpp: pick it with `friday local-ai use <engine> <model>`. FRIDAY never
chooses or recommends one for you and never uses a model like that by default.
What it may do does not depend on the model: the agent firewall, the consent
for screen capture and the per-use approvals are fixed rules, not the model's
judgment, so they hold the same. FRIDAY does not offer hosted "uncensored"
services: nobody names an operator or terms for them, and they would see your
questions.
