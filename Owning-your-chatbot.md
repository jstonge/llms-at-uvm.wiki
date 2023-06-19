### Model status

| Component | Description |
| --- | --- |
| architecture | LLaMa |
| size | 7B |
| memory required | 24GB GPU |
| datasets involved | [RedPajama](https://www.together.xyz/blog/redpajama) |
| adapter | [LoRA](https://arxiv.org/abs/2106.09685) (experimental) |
| adapter | [LLM-Adapters](https://arxiv.org/abs/2304.01933) (experimental) |


### Relevant resources to deploy our own large lingual models at UVM:
* [:globe_with_meridians: 2023/05/22 - AlpacaFarm: A Simulation Framework for Methods that Learn from Human Feedback(crfm)](https://crfm.stanford.edu/2023/05/22/alpaca-farm.html)
* [:octocat: 2023-05-14 - How to run Llama 13B with a 6GB graphics card](https://gist.github.com/rain-1/8cc12b4b334052a21af8029aa9c4fafc)

### "Open source" LLMs

see also [HuggingFaceH4/open_llm_leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard) and [sota/sentence-completion-on-hellaswag](https://paperswithcode.com/sota/sentence-completion-on-hellaswag) for updated lists.

* [:hugs: Orca: Progressive Learning from Complex Explanation Traces of GPT-4](https://huggingface.co/papers/2306.02707); They want to show how a 13-billion parameter model can learn to imitate the reasoning process of LFMs (such as GPT4).
* [:globe_with_meridians: May 19, 2023  - How To Finetune GPT Like Large Language Models on a Custom Dataset (Lightning-AI)](https://lightning.ai/pages/blog/how-to-finetune-gpt-like-large-language-models-on-a-custom-dataset/)
  * [:octocat: - Lightning-AI/Lit-Parrot ](https://github.com/Lightning-AI/Lit-Parrot)
* [:octocat: OpenLLaMA: An Open Reproduction of LLaMA](https://github.com/openlm-research/open_llama)
  * [:octocat: s-JoL/Open-Llama](https://github.com/s-JoL/Open-Llama)
    * [:hugs: s-JoL/Open-Llama-V2](https://huggingface.co/s-JoL/Open-Llama-V2)
* [:octocat: 2023-05-03 - imartinez/privateGPT](https://github.com/imartinez/privateGPT); A combination of [LangChain](https://github.com/hwchase17/langchain) and [GPT4All](https://github.com/nomic-ai/gpt4all) and [LlamaCpp](https://github.com/ggerganov/llama.cpp) to run GPT in private.
* [:globe_with_meridians: 2023-05-03 - Training a SOTA Code LLM in 1 week and Quantifying the Vibes (Replit)](https://www.latent.space/p/reza-shabani#details)
  * [:hugs: replit/replit-code-v1-3b](https://huggingface.co/replit/replit-code-v1-3b)
  * [:bird:](https://twitter.com/pirroh/status/1653586734641471490)
* [:octocat: 2023-05-03 - openlm-research/open_llama](https://github.com/openlm-research/open_llama)
* [:globe_with_meridians: 2023-04-28 - Stability AI releases StableVicuna, the AI World’s First Open Source RLHF LLM Chatbot](https://stability.ai/blog/stablevicuna-open-source-rlhf-chatbot)
  * [:hugs: CarperAI/stable-vicuna-13b-delta](https://huggingface.co/CarperAI/stable-vicuna-13b-delta)
  * [:globe_with_meridians: Vicuna: An Open-Source Chatbot Impressing GPT-4 with 90%* ChatGPT Quality](https://vicuna.lmsys.org/)
  * [:octocat: lm-sys/FastChat](https://github.com/lm-sys/FastChat)
* [:globe_with_meridians: 2023-04-19 Stability AI Launches the First of its StableLM Suite of Language Models](https://stability.ai/blog/stability-ai-launches-the-first-of-its-stablelm-suite-of-language-models)
  * [:octocat: stability-AI/stableLM/](https://github.com/stability-AI/stableLM/)
  * [:hugs: stabilityai/stablelm-tuned-alpha-7b](https://huggingface.co/spaces/stabilityai/stablelm-tuned-alpha-chat) 
* [:hugs: 2023-04-15 - OpenAssistant/oasst-sft-1-pythia-12b](https://huggingface.co/OpenAssistant/oasst-sft-1-pythia-12b)
  * [:bird:](https://twitter.com/omarsar0/status/1647339407173664772)
  * [:skull_and_crossbones: paper](https://t.co/t3y2Y2Z5hw)
* [:octocat: 2023-04-12 - nomic-ai/gpt4all](https://github.com/nomic-ai/gpt4all)
  * [:hugs: nomic-ai/gpt4all-j-prompt-generations](https://huggingface.co/datasets/nomic-ai/gpt4all-j-prompt-generations)
  * [:bird: Thread](https://twitter.com/andriy_mulyar/status/1646622168350875655?t=-j7jJqS8LRUTw3VPY3pR5Q&s=19)
* [:globe_with_meridians: 2023-04-12 - what-is-auto-gpt-and-why-do-we-care/](https://autogpt.net/what-is-auto-gpt-and-why-do-we-care/)
  * [:octocat: Significant-Gravitas/Auto-GPT](https://github.com/Significant-Gravitas/Auto-GPT)
* [2023-04-12 - Dolly 2.0](https://www.databricks.com/blog/2023/04/12/dolly-first-open-commercially-viable-instruction-tuned-llm)
  * [:hugs: databricks/dolly-v2-12b](https://huggingface.co/databricks/dolly-v2-12b)
* [:octocat: 2023-04-03 - EleutherAI/pythia](https://github.com/EleutherAI/pythia)
  * [:hugs: EleutherAI/pythia-70m-deduped](https://huggingface.co/EleutherAI/pythia-70m-deduped)
  * [:skull_and_crossbones: paper](https://arxiv.org/pdf/2304.01373.pdf)
* [:globe_with_meridians: 2023-03-24 - Dolly](https://www.databricks.com/blog/2023/03/24/hello-dolly-democratizing-magic-chatgpt-open-models.html)
* [:octocat: 2023-03-14 THUDM/ChatGLM-6B](https://github.com/THUDM/ChatGLM-6B/blob/main/README_en.md)
  * [:bird:](https://twitter.com/thukeg/status/1635669602020601859) 
* [:globe_with_meridians: 2023-03-13 - Alpaca 7B](https://crfm.stanford.edu/2023/03/13/alpaca.html)
  * [:octocat: tatsu-lab/stanford_alpaca](https://github.com/tatsu-lab/stanford_alpaca)
* [:globe_with_meridians: 2023-02-24 - LLaMA](https://ai.facebook.com/blog/large-language-model-llama-meta-ai/)


### LLMs from scratch

* [:globe_with_meridians: Transformers from Scratch](https://e2eml.school/transformers.html)
* [:octocat: minGPT](https://github.com/karpathy/minGPT)
* [:octocat: nanoGPT](https://github.com/karpathy/nanoGPT): rewrite of `minGPT` that prioritizes teeth over education.

### Finetuning strategies

* [:globe_with_meridians: February 01, 2023 The Flan Collection: Advancing open source methods for instruction tuning (Google)](https://ai.googleblog.com/2023/02/the-flan-collection-advancing-open.html)
  * [:skull: The Flan Collection: Designing Data and Methods for Effective Instruction Tuning](https://arxiv.org/abs/2301.13688)


### Datasets

* [:globe_with_meridians: 2023-04-17 - RedPajama, a project to create leading open-source models, starts by reproducing LLaMA training dataset of over 1.2 trillion tokens](https://www.together.xyz/blog/redpajama)
  * [:hugs: togethercomputer/RedPajama-Data-1T](https://huggingface.co/datasets/togethercomputer/RedPajama-Data-1T)
  * [:octocat: togethercomputer/RedPajama-Data](https://github.com/togethercomputer/RedPajama-Data)
  * [Hacker news](https://news.ycombinator.com/item?id=35600860)

### Meta-libraries to facilitate open LLM

* [:octocat: bentoml/OpenLLM](https://github.com/bentoml/OpenLLM)

### Subreddits

* [r/LocalLLaMA/](https://www.reddit.com/r/LocalLLaMA/)