# Local AI on Proxmox

A local LLM on a CPU only VM in Proxmox, answering questions from my own notes. No cloud, no GPU.

## The VM

- VM 105 `ai-test`, Debian 13
- 12 GB RAM, 50 GB disk, 12 vCPUs (host has 8 physical cores, so 12 is the sensible ceiling)
- Ollama CPU only, Open WebUI at http://192.168.20.106:8080
- No discrete GPU in the host, only the i9-9900K integrated GPU

## How it answers from notes

- Notes live in TriliumNext on the K3s cluster
- Open WebUI reads them through RAG, with a "Trilium Notes" Knowledge Base
- A script syncs Trilium to Open WebUI every hour: it exports Trilium through the ETAPI, unzips it, runs the cleaner, then uploads only files that changed
- The cleaner turns HTML tables into plain sentences, one fact per line, and strips figure tags, span tags, and styles
- Clean notes matter more than model choice at this size

## Models tested

- Qwen2.5:3b, best for basic retrieval, 10 to 15 seconds per question
- Qwen2.5:4b, best overall for complex questions, slower than the 3b
- Qwen3.5:4b, about 3 minutes per basic question after clean markdown, still too slow
- Llama3.2:3b, failed every question before clean markdown, about 30 seconds after

## Limits

- Good for simple lookups from notes, with a citation
- Not good for complex questions, and not fast
- Does not know live status, only what the notes say

[Blog post](https://sidhantkumar0.github.io/2026-12-03/why-my-homelab-ai-kept-getting-ips-wrong)
