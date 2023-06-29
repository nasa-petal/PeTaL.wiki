# Prompt Engineering

* Good prompt engineering tips from the creator of ChatGPT in the [State of GPT youtube video](https://www.youtube.com/watch?v=bZQun8Y4L2A&t=1481s)
* [ChatGPT Prompt Engineering Short Course for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)
* [Metaprompt Generator](https://metaprompt.vercel.app/?task=gpt_)
* [LangChain](https://langchain.readthedocs.io/en/latest/)  
* [PromptSource](https://github.com/bigscience-workshop/promptsource)  
* [LMOps](https://github.com/microsoft/LMOps/tree/main/structured_prompting/fairseq-version)
  * Prompting scripts with editable parameters
  * Large language models have exhibited intriguing in-context learning capability, achieving promising zero- and few-shot performance without updating the parameters. However, conventional in-context learning is usually restricted by length constraints, rendering it ineffective to absorb supervision from a large
number of examples.
  * In order to go beyond few shots, we introduce structured prompting that breaks the length limit and scales in-context learning to thousands of examples. Specifically, demonstration examples are separately encoded with well-designed position embeddings, and then they are jointly attended by the test example
using a rescaled attention mechanism. So we can scale the number of exemplars with linear complexity instead of quadratic complexity with respect to length. Experimental results on a diverse set of tasks show that our approach improves end-task performance and reduces evaluation variance over conventional
in-context learning as the number of demonstration examples increases.
* [Open AI examples](https://github.com/openai/openai-cookbook)
* [Prompt engineering 101](https://humanloop.com/blog/prompt-engineering-101)
* [8 insider tips](https://youtu.be/SirW7feTjh0)
* [Learn prompting](https://learnprompting.org)
* [Magic phrases](https://ai.plainenglish.io/chatgpt-prompt-engineering-lets-think-step-by-step-and-other-magic-phrases-f5c6e143a82a)
* [Guide by OpenAI Engineer - Lilian Weng](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)
* [How to write an effective GPT-3 prompt](https://zapier.com/blog/gpt-3-prompt/)
  * Test your prompt
    * Temperature → how creative the AI can be. Temp == 0 means same output for each run.
    * Max len → how long the combined prompt and response should be.
  * Offer Context
    * Basic prompt → "Write about productivity."
    * Better prompt → "Write a blog post about the importance of productivity for small businesses."
    * Basic prompt → "Write about how to house train a dog."
    * Better prompt → "As a professional dog trainer, write an email to a client who has a new 3-month-old Corgi about the activities they should do to house train their puppy."
  * Include helpful information upfront
    * Reid's resume: [paste full resume here]
    * Given the above information, write a witty speaker bio about Reid.
  * Give examples
  * Tell it the length of the response you want
    * Basic prompt: "Summarize this article."
    * Better prompt: "Write a 500-word summary of this article."
  * Define the expected formats
    * [Insert full text of an interview transcript]
    * Output the above interview in HTML.
  * Use some of these handy expressions
    * "Let's think step by step"
      * This makes the AI think logically and can be specifically helpful with math problems.
    * "Thinking backwards"
      * This can help if the AI keeps arriving at inaccurate conclusions.
    * "In the style of [famous person]"
      * This will help match styles really well.
    * "As a [insert profession/role]"
      * This helps frame the bot's knowledge, so it knows what it knows—and what it doesn't.
* [Streamline your GPT-3 prompt engineering workflow with Promptable's advanced tools and features](https://promptable.ai/)
  * Organize prompts
  * Track changes
  * Evaluate prompts
  * Deploy prompts
  * (Uses OpenAI)
* [Promptify](https://github.com/promptslab/Promptify)
  * Make GPT-3 easier to use with python code
  * Easily add one shot, two shot, or few shot examples to the prompt
  * Output always provided as a Python object
* [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
  * exhaustive list of tools, tutorials, datasets, and research papers. Probably too much. Need to sort out which ones are the most relevant to PeTaL.
* [The effects of irrelevant or misleading prompts](https://arxiv.org/pdf/2109.01247.pdf)
* ["Let's think step by step"](https://arxiv.org/abs/2205.11916)
* [Self ask for multi-hop questions](https://arxiv.org/abs/2210.03350)
* [Connecting LLMs with reasoning and external knowledge through MRKL](https://arxiv.org/abs/2205.00445)
* [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
* [Synthetic Prompting: Generating Chain-of-Thought Demonstrations for Large Language Models](https://arxiv.org/pdf/2302.00618.pdf)
# Fine-tuning

* [Open AI QA using Embeddings](https://github.com/openai/openai-cookbook/blob/main/examples/Question_answering_using_embeddings.ipynb)  
* [Fine-tune GPT-3](https://harishgarg.com/writing/how-to-fine-tune-gpt-3-api/)
* [nanoGPT](https://github.com/karpathy/nanoGPT)
  * The simplest, fastest repository for training/finetuning medium-sized GPTs. It is a rewrite of minGPT that prioritizes teeth over education. Still under active development, but currently the file train.py reproduces GPT-2 (124M) on OpenWebText, running on a single 8XA100 40GB node in 38 hours of training.
* [Journal entries from individual loaded into GPT-3 with GPT-index](https://twitter.com/danshipper/status/1615901860786749440)
* [GPT-index](https://github.com/jerryjliu/gpt_index)
  * A big limitation of LLMs is context size (e.g. Davinci's limit is 4096 tokens. Large, but not infinite).
  * GPT Index is a project consisting of a set of data structures designed to make it easier to use large external knowledge bases with LLMs.
* [How to implement Q&A against your documentation with GPT3, embeddings and Datasette](https://simonwillison.net/2023/Jan/13/semantic-search-answers/)
  * SQLite + Datasette + some custom SQL functions (with OpenAI API calls)
  * He refers to this cookbook as well:
    * https://github.com/openai/openai-cookbook/blob/main/examples/Question_answering_using_embeddings.ipynb
* [Fine-tuning with ENNs to calculate the extent of the knowledge of an LLM](https://arxiv.org/pdf/2107.08924.pdf)
* [A high-quality multimodal dataset for basic knowledge in the sciences](https://scienceqa.github.io/)
* [LoRA, a computationally efficient method for full fine-tuning](https://arxiv.org/abs/2106.09685)

# Other tools/research
* [Cohere](https://txt.cohere.ai/introducing-sandbox-coheres-experimental-open-source-initiative/)
* [LLM research to find better model](https://twitter.com/cwolferesearch/status/1604969213189246976)
  * there is more to creating a good language model than size
  * MT-NLG had 530 billion params, but did not necessarily do better than GPT-3
  * Larger pre-training corpus can yield significant improvements (Gopher)
  * Model-size and amount of pretraining data are equally important when scaling a model
  * Chinchila is smaller than GPT-3, but can yield better results with more pre-training
  * Slightly better results with shallower, wider networks
* [Language Models are Changing AI. We Need to Understand Them](https://hai.stanford.edu/news/language-models-are-changing-ai-we-need-understand-them)
  * Many language models exist, but they are not compared on a unified standard, and even when language models are evaluated, the full range of societal considerations (e.g., fairness, robustness, uncertainty estimation, commonsense knowledge, disinformation) have not be addressed in a unified way.
  * They propose a new benchmark HELM to deal with this.
* Take on LLMs from Andrew Ng
  * "Thus search, which can point us to pages from all corners of the web, can answer many questions that an LLM with fixed memory can't.That said, I see significant potential in another technology, retrieval augmented generation. Rather than relying on a fixed LLM to deliver the answer to a query, if we first find relevant documents (online or elsewhere) and then use an LLM to process the query and the documents into an answer, this could provide an alternative to current web search."
* [Catalog of every LLM improvement technique](https://arxiv.org/pdf/2107.13586.pdf)
* [ROUGE metric](https://aclanthology.org/W04-1013.pdf)
* [Smaller multimodal chain-of-thought models can yield high accuracy](https://arxiv.org/pdf/2302.00923.pdf)