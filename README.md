## Hassan Touayouch

AI engineering student, final year. I build machine learning systems end to end, from data and training to evaluation and deployment, across natural language processing, large language models, computer vision and AI agents.

I care about results that can be checked: each project documents its method, compares itself with existing approaches, and keeps the code and data needed to reproduce it.

### Selected projects

| Project | Description | Release |
|---|---|---|
| [chunkpoint](https://github.com/Touayouch/chunkpoint) | Semantic text chunking for retrieval in 10 languages. A 140M-parameter token classifier finds paragraph and topic breaks from the words alone, so it also works on PDF extracts and transcripts. Python package, int8 ONNX model | [Model](https://huggingface.co/Hassan-touayouch/chunkpoint-small) · [Demo](https://huggingface.co/spaces/Hassan-touayouch/chunkpoint) |
| [Hyperglot](https://github.com/Touayouch/hyperglot) | EAGLE-3 draft models adapted to French and German for speculative decoding with vLLM. On Qwen3-4B in French: ×1.91 speed-up, against ×1.47 for the best public drafter | [Models](https://huggingface.co/Hassan-touayouch/hyperglot) |
| [QUANT-FR](https://github.com/Touayouch/quant-fr) | 4-bit GPTQ versions of Qwen3-4B, Qwen3-8B and Ministral-3-8B, calibrated on French and English chat data, with a self-hosted vLLM server (OpenAI-compatible API, Prometheus, Grafana) | [Models](https://huggingface.co/Hassan-touayouch/QUANT-FR) |
| [AgentDojo-Ask](https://github.com/Touayouch/agentdojo-ask) | Code and raw results of *Asking Under Attack*: confirmation fatigue and flooding attacks against LLM agents that ask users to confirm their actions, and guards against them. Preprint forthcoming | [Logs](https://huggingface.co/datasets/Hassan-touayouch/agentdojo-ask-logs) |
| [MLOps pipeline](https://github.com/Touayouch/mlops-pipeline-end-to-end) | End-to-end pipeline: experiment tracking with MLflow, model selection, REST API with FastAPI, Docker, and CI that retrains and tests on every push | |
| [DocuChat RAG](https://github.com/Touayouch/docuchat-rag) | Local question answering over PDF, Word and text documents, with reranking and cited sources (FAISS or ChromaDB, Ollama) | |

### Tools

Python · PyTorch · Hugging Face Transformers · vLLM · llm-compressor · ONNX Runtime · FastAPI · MLflow · Docker · GitHub Actions

### Contact

[Hugging Face](https://huggingface.co/Hassan-touayouch) · Languages: French, English
