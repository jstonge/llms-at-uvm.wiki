### Pedagogical materials

* [meta's get started with llama2 guide](https://llama.meta.com/get-started/)
* [openai's gpt-best-practices](https://platform.openai.com/docs/guides/gpt-best-practices)
* [:globe_with_meridians: 2023-05-03 - The Full Story of Large Language Models and RLHF (assemblyAI)](https://www.assemblyai.com/blog/the-full-story-of-large-language-models-and-rlhf/)
* [:book: :zero: Pretrain's Pretrain, Prompt, Predict](http://pretrain.nlpedia.ai/)
* [:book: :zero: DAIR's Prompt Engineering Guide](https://www.promptingguide.ai/)
* [:book: 2023-06-30 Attention Mechanisms and Transformers](https://www.d2l.ai/chapter_attention-mechanisms-and-transformers/index.html)
* [:globe_with_meridians:  2018-06-27  - illustrated-transformer](https://jalammar.github.io/illustrated-transformer/)

### List of lists and lit review

* [openai/openai-cookbook#prompting-guides](https://github.com/openai/openai-cookbook#prompting-guides)
* [:globe_with_meridians: Apr 16, 2023 - Understanding Large Language Models A Cross-Section of the Most Relevant Literature To Get Up to Speed](https://magazine.sebastianraschka.com/p/understanding-large-language-models)
* [All the transformers](https://github.com/huggingface/transformers#model--architectures)
* [2023-02-12 - Transformer models: an introduction and catalog](https://arxiv.org/abs/2302.07730)
  * [:globe_with_meridians: Transformer models: an introduction and catalog — 2023 Edition](https://amatriain.net/blog/transformer-models-an-introduction-and-catalog-2d1e9039f376/)
* [promptingguide.ai models' collection](https://www.promptingguide.ai/models/collection)
* [:octocat: Mooler0410/LLMsPracticalGuide](https://github.com/Mooler0410/LLMsPracticalGuide)

### Relevant threads and articles
* [:newspaper: 2023-04-19 - Auto-GPT, BabyAGI, and AgentGPT: How to use AI agents](https://mashable.com/article/autogpt-ai-agents-how-to-get-access)
* [:bird: 2023-04-17 - Three most notable model releases during following the release of LLaMA,](https://twitter.com/cwolferesearch/status/1647990311547797504)
* [:globe_with_meridians: 2023-03-15 - First-Mile vs. Last-Mile AI Systems in the Era of Foundation Models (Hazyresearch)](https://hazyresearch.stanford.edu/blog/2023-03-15-firstmile-lastmile-fm)
* [:globe_with_meridians: 2023-03-14 - openAI's GPT-4 announcement](https://openai.com/research/gpt-4)
* [:globe_with_meridians: :mortar_board: 2022-11-17 - Language Models are Changing AI: The Need for Holistic Evaluation (Stanford)](https://crfm.stanford.edu/2022/11/17/helm.html)


### Books:

* [Howard et al. (2020-08-25) Deep Learning for Coders with Fastai and PyTorch: AI Applications Without a PhD](https://course.fast.ai/Resources/book.html)
* [:octocat: Lewis et al. (2022-07-05) Natural Language Processing with Transformers, Revised Edition](https://github.com/nlp-with-transformers)
* [Jurafsky & Martin (2023-01-07) Speech and Language Processing (3rd ed. draft)](https://web.stanford.edu/~jurafsky/slp3/)

### Papers

#### Models

* [Submitted on 27 Feb 2023 - LLaMA: Open and Efficient Foundation Language Models](https://arxiv.org/abs/2302.13971)

#### To classify

* [Submitted on 23 May 2023 - QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314)
* [Submitted on 4 Apr 2023 - LLM-Adapters: An Adapter Family for Parameter-Efficient Fine-Tuning of Large Language Models](https://arxiv.org/abs/2304.01933)
* [2023-04-07 - Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)
* [2022-03-22 - Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155)
  * [:movie_camera: OpenAI InstructGPT: Training language models to follow instructions with human feedback ](https://www.youtube.com/watch?v=EWM9wT3z2kY)
* [2022-03-15 - The Ghost in the Machine has an American accent: value conflict in GPT-3](https://arxiv.org/abs/2203.07785)
* [2020-05-28 - Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165); Original paper from OpenAI that introduced gpt3 without releasing it because it was too powerful.
* [2017-07-12 - Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741)
  * [:globe_with_meridians: Learning from human preferences](https://openai.com/research/learning-from-human-preferences)
* [Submitted on 17 Jun 2021 - LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
* [2021-02-19 - Calibrate Before Use: Improving Few-Shot Performance of Language Models(Zhao et. al)](https://arxiv.org/abs/2102.09690)
* [2020-09-02 - Learning to summarize from human feedback](https://arxiv.org/abs/2009.01325)

<details><summary>Denis' pick on tokenization</summary>

There are only a few papers to read to be up to speed on how subword tokenization works if you want a solid grasp of what's happening under the hood.

* [Neural Machine Translation of Rare Words with Subword Units](https://arxiv.org/pdf/1508.07909v5.pdf) introduced the concept of Byte-Pair Encoding (BPE) to language encoding in 2016.
* The name is a little misleading, as text tokenization can be done at the character or byte level, and this technique can be applied at either level. The reason for the name is that it based on a data compression algorithm of the same name from 1994, proposed in the paper [A New Algorithm for Data Compression](https://www.derczynski.com/papers/archive/BPE_Gage.pdf)
* Almost immediately after the introduction of BPE, WordPiece was brought to people's attention in Google’s [Neural Machine Translation System: Bridging the Gap between Human and Machine Translation](https://arxiv.org/pdf/1609.08144.pdf)
* This algorithm had actually been developed in 2012 in the previously obscure paper [Japanese and Korean Voice Search](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/37842.pdf) as a technique not central to the paper that nobody noticed the incredible value of.
* Then in 2017, [Attention is All You Need](https://arxiv.org/pdf/1706.03762.pdf) introduced transformers, and used WordPiece as it's tokenization method and all transformers since have used subword encoding. Everybody pays attention to the impact of transformers, but subword encoding algorithms were just as important in the natural language revolution, and it would have been impossible without them. They just weren't noticed in the transformer excitement.
* The third major development in subword encoding was introduced in [SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing](https://arxiv.org/pdf/1808.06226.pdf). SentencePiece introduced the inclusion of larger-than-word structure into the process of subword creation, while being compatible with both BPE and WordPiece techniques.
* All of these algorithms are meant to address the "rare word" problem in language encoding, and they do so definitively, rendering a slew of other approaches completely obsolete.
* BPE is based on the frequency of occurrence of elements in training material, and WordPiece takes an entropy minimization approach. Both have similar results. They can also both work on either the byte or character level. There are advantages and disadvantages to both algorithms, and to character level vs byte level encoding. My impression at present is that neither is a clear winner, and that other factors dominate in model performance.
* GPT appears to use BPE at the byte level, rather than the character level, whereas elsewhere SentencePiece is the dominant algorithm, using an entropy minimization WordPiece-like approach, usually at the character level and occasionally at the byte level. Byte-level encoding is more dominant in tokenizers meant to span multiple languages, where they have clear advantages.

</details>

### MOOCS

* [Generative AI learning path](https://www.cloudskillsboost.google/paths/118)

### talks and playlist

* [:movie_camera: Stanford CS330: Deep Multi-Task and Meta Learning](https://www.youtube.com/playlist?list=PLoROMvodv4rNjRoawgt72BBNwL2V7doGI)
* [:movie_camera: :mortar_board: ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/); short MOOC with Andrew NG and openAI's employee to teach how to do prompt engineering.
  * [:notebook: deeplearningAI-l2-guidelines](https://github.com/jstonge/llms-at-uvm/blob/main/deeplearningAI-l2-guidelines.md)
  * [:notebook: deeplearningAI-l3-iterative-prompt-development](https://github.com/jstonge/llms-at-uvm/blob/main/deeplearningAI-l3-iterative-prompt-development.md)
  * [:notebook: deeplearningAI-l4-summarizing](https://github.com/jstonge/llms-at-uvm/blob/main/deeplearningAI-l4-summarizing.md)
  * [:notebook: deeplearningAI-l5-inferring](https://github.com/jstonge/llms-at-uvm/blob/main/deeplearningAI-l5-inferring.md)
  * [:notebook: deeplearningAI-l6-transforming](https://github.com/jstonge/llms-at-uvm/blob/main/deeplearningAI-l6-transforming.md)
  * [:notebook: deeplearningAI-l7-expanding](https://github.com/jstonge/llms-at-uvm/blob/main/deeplearningAI-l7-expanding.md)
  * [:notebook: deeplearningAI-l8-chatbot](https://github.com/jstonge/llms-at-uvm/blob/main/deeplearningAI-l8-chatbot.md)