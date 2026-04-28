# 69 open-source AI repos · $0/month

> most AI tools you're paying for have better free alternatives.
> 
> i went through 300+ repos. pulled out 69 that are production-ready, actively maintained, and genuinely useful.
> 
> **this is the full AI stack. free.**

curated by [@seelffff](https://x.com/seelffff)

---

## table of contents

- [01 · llm inference](#01--llm-inference)
- [02 · rag & knowledge](#02--rag--knowledge)
- [03 · ai agents](#03--ai-agents)
- [04 · prompts & evals](#04--prompts--evals)
- [05 · fine-tuning](#05--fine-tuning)
- [06 · tools & context](#06--tools--context)
- [07 · deployment](#07--deployment)
- [08 · claude-specific](#08--claude-specific)
- [09 · data prep](#09--data-prep)
- [10 · vision & multimodal](#10--vision--multimodal)

---

## 01 · llm inference
> run models locally. no api. no limits. no bill.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 01 | [ollama](https://github.com/ollama/ollama) | ★ 98K | run llama, mistral, qwen, gemma locally with one command. `ollama run llama3` and you're done. gpu acceleration, openai-compatible api. |
| 02 | [llama.cpp](https://github.com/ggml-org/llama.cpp) | ★ 72K | llm inference in pure c++. cpu, gpu, apple silicon. the engine behind most local ai tools. |
| 03 | [vllm](https://github.com/vllm-project/vllm) | ★ 44K | high-throughput llm serving for production. continuous batching, paged attention, openai-compatible api. |
| 04 | [lm studio](https://github.com/lmstudio-ai/lmstudio.js) | ★ 28K | desktop app for running local llms. download models from hugging face, get a local openai server. best onboarding for non-devs. |
| 05 | [jan](https://github.com/janhq/jan) | ★ 26K | open-source chatgpt alternative. runs 100% offline. clean ui, model management, local api. |
| 06 | [text-generation-webui](https://github.com/oobabooga/text-generation-webui) | ★ 42K | swiss army knife for local llms. every model format, every backend, every sampler. |
| 07 | [localai](https://github.com/mudler/LocalAI) | ★ 26K | self-hosted openai drop-in replacement. same api, local models. no code changes needed. |
| 08 | [open-webui](https://github.com/open-webui/open-webui) | ★ 52K | the ui layer for every local llm. rag, image gen, voice, web search built in. most polished open-source chat interface. |
| 09 | [anything-llm](https://github.com/Mintplex-Labs/anything-llm) | ★ 34K | full-stack ai chat app for your documents. multi-user, workspaces, permissions. the most complete self-hosted chatgpt alternative for teams. |

---

## 02 · rag & knowledge
> make ai answer from your own data.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 10 | [langchain](https://github.com/langchain-ai/langchain) | ★ 98K | the most popular llm framework. chains, agents, retrievers, memory. connects llms to any data source. |
| 11 | [llamaindex](https://github.com/run-llama/llama_index) | ★ 38K | index any data source — pdf, sql, notion, slack — and query with natural language. better than langchain for pure rag. |
| 12 | [rag-anything](https://github.com/HKUDS/RAG-Anything) | ★ 12K | multimodal rag. text, tables, images, charts, graphs. actually everything. 6 lines to set up. |
| 13 | [chroma](https://github.com/chroma-core/chroma) | ★ 16K | the open-source vector database. store embeddings, search by similarity. simplest way to add semantic search. |
| 14 | [weaviate](https://github.com/weaviate/weaviate) | ★ 12K | vector database with built-in ml models. hybrid search, multi-tenancy, real-time updates. scales to billions of objects. |
| 15 | [haystack](https://github.com/deepset-ai/haystack) | ★ 18K | end-to-end nlp framework for rag pipelines. modular, production-ready, works with any llm or vector db. |
| 16 | [docling](https://github.com/DS4SD/docling) | ★ 22K | convert pdfs with tables, figures, and formulas to structured markdown. not just plain text extraction. by ibm research. |
| 17 | [privateGPT](https://github.com/zylon-ai/private-gpt) | ★ 54K | chat with your documents using local llms. 100% private. no cloud, no data leaving your machine. |
| 18 | [OpenBB](https://github.com/OpenBB-finance/OpenBB) | ★ 34K | open-source bloomberg terminal. 100+ data providers: equities, crypto, forex, macro. replaces $24K/year. |

---

## 03 · ai agents
> let the model act, not just answer.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 19 | [autogen](https://github.com/microsoft/autogen) | ★ 40K | multi-agent conversation framework by microsoft. agents talk to each other, delegate tasks, write and run code. |
| 20 | [crewai](https://github.com/crewAIInc/crewAI) | ★ 28K | orchestrate role-playing ai agents. define a crew, assign roles — agents collaborate like a team. |
| 21 | [langgraph](https://github.com/langchain-ai/langgraph) | ★ 10K | stateful multi-agent workflows as graphs. handles complex logic, loops, human-in-the-loop. production-grade. |
| 22 | [agno](https://github.com/agno-agi/agno) | ★ 22K | fast multi-modal ai agents. any llm, any tool, memory, knowledge, storage. 10x faster than langchain for simple agents. |
| 23 | [smolagents](https://github.com/huggingface/smolagents) | ★ 14K | minimal agent framework by hugging face. code agents that write and execute python. 1000 lines total. the anti-langchain. |
| 24 | [openhands](https://github.com/All-Hands-AI/OpenHands) | ★ 48K | open-source devin. ai software engineer that writes code, runs tests, fixes bugs, deploys. |
| 25 | [superagi](https://github.com/TransformerOptimus/SuperAGI) | ★ 16K | self-hosted autonomous ai agent infrastructure. run multiple agents in parallel on your own server. |
| 26 | [flowise](https://github.com/FlowiseAI/Flowise) | ★ 34K | drag-and-drop ui to build llm flows. chatbots, agents, rag pipelines — no code. self-hosted. |
| 27 | [dify](https://github.com/langgenius/dify) | ★ 82K | open-source llm app platform. visual builder, rag, agents, model management, observability. the most complete ai app platform. |
| 28 | [mem0](https://github.com/mem0ai/mem0) | ★ 26K | memory layer for ai apps. persistent, adaptive memory across sessions. the missing layer in every ai app. |

---

## 04 · prompts & evals
> stop guessing. start measuring.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 29 | [dspy](https://github.com/stanfordnlp/dspy) | ★ 22K | program llms instead of prompting. dspy optimizes prompts automatically. from stanford nlp. |
| 30 | [guidance](https://github.com/guidance-ai/guidance) | ★ 20K | control llm output with code. force json schemas, constrain outputs. guaranteed structure. |
| 31 | [outlines](https://github.com/dottxt-ai/outlines) | ★ 11K | structured text generation. valid json, regex patterns — zero prompt engineering needed. |
| 32 | [promptfoo](https://github.com/promptfoo/promptfoo) | ★ 6K | test and eval your prompts. automated tests, model comparisons, regression detection. unit tests for ai. |
| 33 | [braintrust](https://github.com/brainlid/langchain) | ★ 3K | eval framework for llm apps. track quality across model versions, prompts, configs. vibes aren't a metric. |
| 34 | [instructor](https://github.com/instructor-ai/instructor) | ★ 9K | structured outputs from llms via pydantic. define a schema, get back a validated object. works with every major llm. |

---

## 05 · fine-tuning
> make the model yours.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 35 | [unsloth](https://github.com/unslothai/unsloth) | ★ 24K | fine-tune llms 2x faster, 80% less memory. single gpu. llama, mistral, qwen, gemma. |
| 36 | [axolotl](https://github.com/axolotl-org/axolotl) | ★ 8K | streamlined fine-tuning. yaml config, every dataset format, every training technique. |
| 37 | [llama-factory](https://github.com/hiyouga/LLaMA-Factory) | ★ 40K | fine-tune 100+ llms with zero code. web ui, lora, qlora, full fine-tuning. |
| 38 | [trl](https://github.com/huggingface/trl) | ★ 12K | rlhf, dpo, ppo — the techniques used to align gpt-4 and claude. by hugging face. |
| 39 | [torchtune](https://github.com/pytorch/torchtune) | ★ 5K | pytorch-native fine-tuning from meta. simple, hackable, well-documented. |
| 40 | [mergekit](https://github.com/arcee-ai/mergekit) | ★ 4K | merge multiple fine-tuned models into one. slerp, ties, dare — no gpu needed for merging. |

---

## 06 · tools & context
> feed the model what it actually needs.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 41 | [markitdown](https://github.com/microsoft/markitdown) | ★ 38K | convert any file to markdown. pdf, word, excel, powerpoint, images, audio. by microsoft. |
| 42 | [files-to-prompt](https://github.com/simonw/files-to-prompt) | ★ 3K | turn your entire codebase into one prompt. respects .gitignore. by simon willison. |
| 43 | [crawl4ai](https://github.com/unclecode/crawl4ai) | ★ 30K | web scraping for ai. clean markdown from any url, handles js-heavy sites. |
| 44 | [firecrawl](https://github.com/mendableai/firecrawl) | ★ 25K | turn any website into llm-ready data. full site crawling, structured extraction. |
| 45 | [playwright-mcp](https://github.com/microsoft/playwright-mcp) | ★ 31K | give claude a real browser. navigate, click, screenshot, read dynamic content. |
| 46 | [model-context-protocol](https://github.com/anthropics/model-context-protocol) | ★ 11K | the standard for connecting claude to external tools. official anthropic mcp. |
| 47 | [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | ★ 27K | 500+ ready-made mcp servers. github, slack, notion, databases, browsers, finance. |
| 48 | [n8n](https://github.com/n8n-io/n8n) | ★ 47K | self-hosted workflow automation with 400+ integrations. connect llms to any app. replaces $50K/year zapier. |

---

## 07 · deployment
> ship it. then scale it.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 49 | [litellm](https://github.com/BerriAI/litellm) | ★ 16K | one api for 100+ llms. load balancing, fallbacks, cost tracking. openai format everywhere. |
| 50 | [bentoml](https://github.com/bentoml/BentoML) | ★ 7K | build and deploy ai services. from local testing to production kubernetes. no devops team needed. |
| 51 | [ray serve](https://github.com/ray-project/ray) | ★ 34K | distributed ai inference at scale. autoscale, multi-model, millions of requests. used by openai. |
| 52 | [triton inference server](https://github.com/triton-inference-server/server) | ★ 8K | nvidia's production inference server. maximum gpu utilization, dynamic batching. |
| 53 | [lorax](https://github.com/predibase/lorax) | ★ 3K | serve hundreds of lora fine-tuned models on one gpu. 10x cost reduction. |
| 54 | [supabase](https://github.com/supabase/supabase) | ★ 73K | the default backend for ai apps. postgres, auth, storage, edge functions, vector search. replaces firebase + auth0. |

---

## 08 · claude-specific
> if you use claude, these are not optional.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 55 | [obra/superpowers](https://github.com/obra/superpowers) | ★ 160K | adds superpowers to claude code. deep analysis, auto-refactor, project-wide editing. |
| 56 | [claude-code-skills](https://github.com/anthropics/claude-code-skills) | official | official anthropic skills framework. skill.md patterns for documents, automations, workflows. |
| 57 | [free-claude-code](https://github.com/Alishahryar1/free-claude-code) | ★ 2K | run claude code completely free via github models api. $0. forever. |
| 58 | [claude-mem](https://github.com/thedotmack/claude-mem) | ★ 1K | persistent memory for claude. remembers who you are and what you're working on across sessions. |

---

## 09 · data prep
> garbage in, garbage out. fix the input.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 59 | [unstructured](https://github.com/Unstructured-IO/unstructured) | ★ 10K | extract and transform unstructured data for llms. pdfs, html, word, images, emails. |
| 60 | [datatrove](https://github.com/huggingface/datatrove) | ★ 3K | large-scale data processing for llm training. terabytes of text, deduplication, quality filtering. by hugging face. |
| 61 | [trafilatura](https://github.com/adbar/trafilatura) | ★ 3K | web content extraction. strips boilerplate, keeps content, outputs clean text or markdown. |
| 62 | [semchunk](https://github.com/umarbutler/semchunk) | ★ 1K | semantic text chunking for rag. splits at natural boundaries. better chunks = better retrieval = better answers. |
| 63 | [datachain](https://github.com/iterative/datachain) | ★ 2K | ai-native dataset management. version and transform multimodal datasets. images, video, text, embeddings. |

---

## 10 · vision & multimodal
> beyond text.

| # | repo | stars | what it does |
|---|------|-------|--------------|
| 64 | [moondream](https://github.com/vikhyat/moondream) | ★ 10K | tiny vision language model. 1.6B params. describe images, answer visual questions. runs on a raspberry pi. |
| 65 | [internvl](https://github.com/OpenGVLab/InternVL) | ★ 7K | state of the art open-source vision model. matches gpt-4v on most benchmarks. |
| 66 | [whisper](https://github.com/openai/whisper) | ★ 74K | open-source speech recognition by openai. 99 languages. runs locally. handles accents, background noise. |
| 67 | [insanely-fast-whisper](https://github.com/Vaibhavs10/insanely-fast-whisper) | ★ 8K | whisper but 10-20x faster. transcribe a 2-hour podcast in 2 minutes on consumer hardware. |
| 68 | [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | ★ 143K | browser interface for stable diffusion. 143K stars. generate, edit, upscale. runs on your gpu. |

---

<div align="center">

**68 open-source repos · $0/month**

follow [@seelffff](https://x.com/seelffff) on x for more

*star what you use. save what you'll need.*

</div>
