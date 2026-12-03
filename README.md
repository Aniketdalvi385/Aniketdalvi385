### Aniket Dalvi

Applied AI engineer in Mumbai, open to Bengaluru, Pune, Hyderabad or remote. I ship LLM and RAG systems to enterprise clients end to end, and I measure whether they work.

**[GiTrust](https://github.com/Aniketdalvi385/gitrust)**: natural-language Git on a local model, on an 8 GB laptop.
- A fine-tuned, temperature-calibrated 0.8B decision model scores **95.6%** on 338 blind-written requests (ECE 0.08) and answers in 0.5 s, 7x faster than a 3B LLM.
- Every destructive action sits behind deterministic gates the model never reaches.
- I found a context-truncation bug in my own published baseline and [corrected it publicly](https://aniket-dalvi.netlify.app/writing/when-the-llm-is-the-weak-link).
- [Model](https://huggingface.co/AniketDalvi385/gitrust-kev-0.8b) · [eval suite](https://github.com/Aniketdalvi385/GiTrust-test-repo) · [write-up](https://aniket-dalvi.netlify.app/writing/wrong-shape-not-wrong-size)

**Voice AI Ordering Agent** (personal project, FMCG distribution use case): a Hinglish voice agent on AWS (Transcribe, Bedrock, Polly) that takes phone orders through 10 server-validated tools. 2.4-2.7 s heard latency, 32/32 on a golden scenario set, 25 concurrent calls with 0 errors.

**At work** (AGR Knowledge Services, SDE 2; client code is private):
- A production RAG platform on Azure AI Search for an enterprise mining and metals client, about 200-300 pages ingested a day.
- A tool-calling analytics agent, with MCP servers for MongoDB, Redis and Valkey, that cut ad-hoc data requests by 80%.
- Publishing automation for 58 newsletters with 5,000+ daily subscribers, cutting per-pod effort from about 2 hours to 10-15 minutes.

Python · FastAPI · RAG · Tool-calling agents · Voice agents · AWS Bedrock · Azure AI Search · LoRA fine-tuning · LLM evaluation

[Portfolio](https://aniket-dalvi.netlify.app) · [LinkedIn](https://linkedin.com/in/aniket-dalvi385)
