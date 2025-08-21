# Ai-history-from-scratch
Table of Contents

1950 — The Turing Test

1956 — “Artificial Intelligence” is Named (Dartmouth)

1958 — The Perceptron

1969 — Limits of Perceptrons

1986 — Backpropagation (Multi-Layer NNs)

1997 — LSTM (Long-Term Memory for Sequences)

1997 — Deep Blue beats Kasparov

1998 — LeNet-5 (Early CNN for Vision)

2006 — Deep Learning Revival (Deep Belief Nets)

2012 — AlexNet & the ImageNet Breakthrough

2013 — word2vec (Efficient Word Embeddings)

2014 — Sequence-to-Sequence & Attention

2014 — GANs (Generative Adversarial Networks)

2015 — ResNet (Ultra-Deep CNNs)

2016 — AlphaGo (Planning + Deep NN)

2017 — Transformers

2018 — BERT (Bidirectional Pretraining)

2019 — GPT-2 (Generative Pretraining at Scale)

2020 — GPT-3 (Few-shot), RAG, DPR

2021 — CLIP & DALL·E; AlphaFold2

2022 — Diffusion (Stable Diffusion); ChatGPT

2023 — GPT-4; LLaMA; Tools/Function-Calling; Early “Agents”

2024 — Multimodal & Reasoning Focus (o1), Agentic Patterns Mature

2025 — Agentic AI (multi-agent, tool-use, memory, autonomy)

Glossary: CNN, RNN/LSTM, Transformer, LLM, RAG, Agent, Agentic AI

<a id="1950"></a>

1) 1950 — Turing Test

What came first: The idea of testing machine intelligence with human-like conversation.

Definition: Turing proposed an “Imitation Game” to judge whether a machine’s answers are indistinguishable from a human’s.

What was missing: No concrete learning systems or algorithms—only a thought experiment.

What came next & how it helped: Formal research agendas and symbolic AI in the 1950s–60s tried to build such intelligent programs.

Date: October 1950 (paper: Computing Machinery and Intelligence). 
courses.cs.umbc.edu

<a id="1956"></a>

2) 1956 — “Artificial Intelligence” is Named (Dartmouth Workshop)

What came first: A summer workshop that coined “Artificial Intelligence.”

Definition: A research program to make machines “use language, form abstractions and concepts, solve kinds of problems now reserved for humans.”

What was missing: Optimism outran practical methods and compute; early systems lacked learning from data.

Next & fix: Perceptrons introduced trainable models; later statistical learning shifted from hand-coded rules to data-driven learning.

Date: Summer 1956 (Dartmouth proposal). 
jmc.stanford.edu

<a id="1958"></a>

3) 1958 — Perceptron (First Trainable Neural Model)

Definition: A single-layer linear classifier trained from examples.

Missing: Couldn’t learn XOR or handle non-linear separations.

Next & fix: Multi-layer networks with backpropagation (1986) solved non-linear decision boundaries.

Date: 1958 (Rosenblatt).

<a id="1969"></a>

4) 1969 — Perceptrons’ Limitations (AI Winter signal)

Definition: Minsky & Papert proved theoretical limits of single-layer perceptrons (e.g., XOR).

Missing: Depth and a way to train it.

Next & fix: Backprop (1986) for training multi-layer nets re-enabled neural approaches.

Date: 1969 (book Perceptrons). 
Rod Smith

<a id="1986"></a>

5) 1986 — Backpropagation (Train Deep, Non-linear Nets)

Definition: Gradient-based algorithm to train multi-layer neural networks end-to-end.

Missing: Still struggled with long-term dependencies and vanishing gradients in sequences.

Next & fix: LSTM (1997) addressed long-range sequence memory; later ReLU activations improved gradient flow.

Date: 1986 (Rumelhart, Hinton, Williams).

<a id="1997"></a>

6) 1997 — LSTM (Long Short-Term Memory)

Definition: A recurrent neural network unit with gates to preserve/forget information over long spans, tackling vanishing gradients.

Missing: Hard to scale to massive corpora; parallelization was limited.

Next & fix: Transformers (2017) removed recurrence and scaled better via attention.

Date: Nov 1997 (Neural Computation). 
MIT Press Direct
ACM Digital Library

<a id="1997-deepblue"></a>

7) 1997 — IBM Deep Blue beats Garry Kasparov

Definition: Search + heuristics + specialized hardware defeated the world chess champion.

Missing: Narrow, non-learning; not general intelligence.

Next & fix: Deep learning + reinforcement learning (e.g., AlphaGo, 2016) learned policies/value functions, reducing hand-coded eval.

Date: May 1997 match. 
Nature

<a id="1998"></a>

8) 1998 — LeNet-5 (Early CNN for Vision)

Definition: Convolutional neural network for handwritten digit recognition; foundational CNN architecture (conv + pooling + MLP).

Missing: Limited data/compute; couldn’t tackle large-scale image tasks.

Next & fix: AlexNet (2012) scaled CNNs with GPUs, ReLU, and big datasets (ImageNet).

Date: 1998 (LeCun et al., Proc. IEEE). 
Wikipedia

<a id="2006"></a>

9) 2006 — Deep Learning Revival (Deep Belief Networks)

Definition: Layer-wise unsupervised pretraining (DBNs) renewed interest in deep nets.

Missing: Still behind supervised CNNs on big vision tasks; training pipelines needed better non-linearities and data.

Next & fix: ReLU (2010–2011) and big labeled datasets + GPUs enabled modern deep nets; AlexNet sealed it in 2012.

Date: 2006 (Hinton et al., Science).

<a id="2012"></a>

10) 2012 — AlexNet (ImageNet Breakthrough)

Definition: Deep CNN with ReLU, dropout, data augmentation; massive win on ImageNet.

Missing: Vision only; language still relied on RNNs/LSTM.

Next & fix: Seq2Seq + attention (2014) in NLP; later Transformers (2017) unified architecture across modalities.

Date: 2012 (Krizhevsky/Sutskever/Hinton). 
arXiv

<a id="2013"></a>

11) 2013 — word2vec (Efficient Word Embeddings)

Definition: Shallow neural models (CBOW/Skip-gram) producing dense word vectors from large corpora.

Missing: Context-independence (one vector per word sense).

Next & fix: Contextual embeddings via ELMo/BERT; Transformers model token-level context.

Date: 2013. 
NeurIPS Proceedings

<a id="2014-seq2seq"></a>

12) 2014 — Seq2Seq & Attention (Neural MT)

Definition: Encoder-decoder RNNs map sequences to sequences; attention (2014) lets decoders focus on relevant encoder states.

Missing: RNN bottlenecks (sequential compute).

Next & fix: Transformers (2017) use self-attention only; scale efficiently.

Dates: Seq2Seq 2014; Attention 2014. 
NeurIPS Papers
arXiv

<a id="2014-gans"></a>

13) 2014 — GANs (Generative Adversarial Networks)

Definition: A generator and discriminator contest; generator learns to produce realistic samples.

Missing: Training instability; mode collapse.

Next & fix: Improved losses (WGAN), architectures, and later diffusion models surpassed GANs for image fidelity/stability.

Date: 2014 (Goodfellow et al.). 
OpenAI CDN

<a id="2015"></a>

14) 2015 — ResNet (Skip Connections for Very Deep CNNs)

Definition: Residual connections let gradients flow through hundreds of layers.

Missing: Still domain-specific; NLP looked for scalable alternatives to RNNs.

Next & fix: Transformers solved long-range dependencies and parallelization in language (and beyond).

Date: 2015 (He et al.). 
arXiv

<a id="2016"></a>

15) 2016 — AlphaGo (Deep RL + Tree Search)

Definition: Policy/value nets + Monte-Carlo tree search defeated 9-dan Lee Sedol (Go).

Missing: Narrow expertise; heavy compute and self-play regime.

Next & fix: General-purpose Transformers/LLMs learned broad world knowledge from text and tools.

Date: Match March 2016; paper 2016 (Nature). 
OpenAI

<a id="2017"></a>

16) 2017 — Transformers (“Attention Is All You Need”)

Definition: Self-attention replaces recurrence/convolution for sequence modeling; parallelizable and scalable.

Missing: Needed massive pretraining to unleash general reasoning.

Next & fix: BERT (2018) for bidirectional understanding; GPT line for generative capabilities.

Date: June 2017 (arXiv). 
OpenAI

<a id="2018"></a>

17) 2018 — BERT (Masked Language Modeling)

Definition: Bidirectional Transformer pretraining (MLM + NSP) then fine-tune for tasks.

Missing: Generative abilities and long-form synthesis.

Next & fix: GPT-2/3 scaled causal language modeling for open-ended generation.

Date: Oct 2018 (arXiv). 
arXiv

<a id="2019"></a>

18) 2019 — GPT-2 (Large Generative Model)

Definition: Causal Transformer trained to predict next token → coherent long-form text.

Missing: Still smaller scale vs later models; safety concerns limited staged releases.

Next & fix: GPT-3 (2020) scaled to 175B, enabling few-shot prompting.

Date: Initial Feb 2019 blog/paper. 
OpenAI CDN

<a id="2020"></a>

19) 2020 — GPT-3 (Few-Shot), RAG, DPR

Definition:

GPT-3: 175B-parameter LLM exhibiting in-context learning.

RAG (Retrieval-Augmented Generation): Generator consults external documents at inference to ground outputs.

DPR (Dense Passage Retrieval): Dual-encoder retriever for open-domain QA.

Missing: Parametric knowledge staleness, hallucinations, tool-use.

Next & fix: Tool-use/function calling, better retrieval stacks, and agentic patterns (ReAct) to act & verify.

Dates: GPT-3 May 2020 (paper); RAG May 2020; DPR Apr/May 2020. 
Medium
arXiv
ACL Anthology

<a id="2021"></a>

20) 2021 — Multimodal: CLIP & DALL·E; Biology: AlphaFold2

Definition:

CLIP aligns images ↔ text for zero-shot vision.

DALL·E shows text-to-image generation.

AlphaFold2 predicts protein structures with near-experimental accuracy.

Missing: Text-image fidelity & controllability improved later by diffusion; LLM interaction UX needed.

Next & fix: Diffusion models (2022) for images; ChatGPT for accessible dialogue UX.

Dates: 2021 (papers/blogs). 
OpenAI
TechCrunch
arXiv

<a id="2022"></a>

21) 2022 — Diffusion (Stable Diffusion); ChatGPT

Definition:

Latent Diffusion/Stable Diffusion: High-quality, efficient text-to-image generation.

ChatGPT: RLHF-tuned conversational interface to GPT-3.5; exploded mainstream adoption.

Missing: Tool-use, reliability, and domain grounding at scale.

Next & fix: Function calling and Assistants APIs (2023) + agents frameworks; stronger multimodal models.

Dates: Diffusion paper 2022; ChatGPT Nov 30, 2022. 
arXiv
Nature

<a id="2023"></a>

22) 2023 — GPT-4; LLaMA; Tool-Use; Early “Agents”

Definition:

GPT-4: More capable, safer large multimodal model.

LLaMA: Efficient open foundation LLMs from Meta, catalyzing open-source ecosystem.

Function Calling: Structured tool invocation by LLMs.

Assistants API: Orchestrates tools, code-execution, retrieval for app builders.

ReAct: Prompting pattern interleaving Reasoning + Acting.

AutoGPT/BabyAGI/AutoGen: Early autonomous agent frameworks.

Missing: Reliability, cost, long-term memory, safe autonomy.

Next & fix: Agentic AI patterns (planning, tools, memory, multi-agent), RAG pipelines, and improved reasoning models.

Dates: GPT-4 Mar 14, 2023; LLaMA Feb 24, 2023; Function calling Jun 2023; Assistants API Nov 6, 2023; ReAct (paper 2022/2023); AutoGPT Mar 30, 2023; BabyAGI Mar/Apr 2023. 
NeurIPS Proceedings
bioinf.jku.at
arXiv
+2
arXiv
+2
Wikipedia
GitHub

<a id="2024"></a>

23) 2024 — Multimodal & Reasoning Focus (o1), Agentic Patterns Mature

Definition: Newer models emphasize reasoning and tool-use, with richer multimodal inputs/outputs and tighter integrations into apps and desktops; “agentic” scaffolds (planning, reflection, tool-use) become common.

Missing: Verifiable reasoning, persistent memory, robust safety controls.

Next & fix: 2025 systems lean into human-in-the-loop, reliable tool chains, and explicit agent evaluation methodologies.

Dates: OpenAI o1 reasoning line announced 2024.

<a id="2025"></a>

24) 2025 — Agentic AI (Autonomy + Tools + Memory + Multi-Agent)

Definition: Agentic AI = LLMs wrapped with planning, tool use (APIs, code, search, databases), memory (RAG, vector stores, notes), acting (function calls, OS/browser control), reflection/self-critique, and sometimes multi-agent collaboration.

How it fixes previous gaps:

Mitigates hallucinations via RAG/DPR retrieval and tool-verified steps.

Extends capabilities beyond text generation with actions (function calling, tool APIs).

Improves complex task completion with planning, decomposition, and feedback loops (e.g., ReAct, Reflexion).

Leverages multi-agent debate/cooperation (frameworks like AutoGen).

Key references & surveys (2023–2025): Overviews of LLM-based agents and human-agent systems; ReAct pattern. 
arXiv
+2
arXiv
+2
SpringerLink
Google Research

<a id="glossary"></a>

🔎 Glossary (with quick “what → missing → next”)
Convolutional Neural Network (CNN)

What: Uses convolution/pooling for spatial features in images (LeNet-5 → AlexNet → ResNet).

Missing: Sequence/global dependencies; language understanding.

Next: Transformers unified long-range context; vision Transformers & hybrid models. 
Wikipedia
arXiv
+1

Recurrent Neural Network (RNN) / LSTM

What: Sequence models with hidden state; LSTM keeps information over long spans.

Missing: Hard to parallelize; long contexts still tough.

Next: Transformers scale better with self-attention. 
MIT Press Direct

Transformer

What: Self-attention architecture for sequences; parallel and scalable.

Missing: Needs huge data/compute; can hallucinate.

Next: RLHF, RAG, tool-use, and agentic scaffolds increase reliability. 
OpenAI

LLM (Large Language Model)

What: Large Transformer trained on vast text to predict next tokens; emergent skills with scale (GPT-2/3/4, LLaMA).

Missing: Knowledge freshness, tool execution, verifiability.

Next: Function calling, RAG, agents with planning & memory. 
OpenAI CDN
Medium
NeurIPS Proceedings

Diffusion Models

What: Generate images by denoising; Stable Diffusion brings speed/quality via latent space.

Missing: Fine control and safety filtering (improving with better conditioning & editing).

Next: Tool-augmented pipelines, alignment, and editing GUIs. 
arXiv

RAG (Retrieval-Augmented Generation) + DPR

What: Retrieve relevant docs (e.g., with DPR) and condition generation on them to ground answers.

Missing: Retrieval quality, citation faithfulness, latency.

Next: Better retrievers (hybrid dense + BM25), re-ranking, query rewriting, and agent loops that verify with tools.

Dates: RAG May 2020; DPR Apr/May 2020. 
arXiv
ACL Anthology

AI Agent / Agentic AI

What: An LLM that plans, uses tools, remembers, acts, and reflects, often in multi-step or multi-agent loops (ReAct).

Missing: Reliability, cost control, safety guardrails, robust evaluation.

Next: 2025+ focus on human-in-the-loop, verifiable tool chains, sandboxed execution, and standardized benchmarks.

Notable frameworks & launches: ReAct method (2022/2023); Function calling (Jun 2023); Assistants API (Nov 2023); AutoGPT (Mar 30, 2023); BabyAGI (Mar/Apr 2023). 
arXiv
+2
arXiv
+2
Wikipedia
GitHub

📅 Quick Milestones Timeline (Launch/Publication Dates)

1950 — Turing Test. 
courses.cs.umbc.edu

1956 — Dartmouth workshop coins “AI”. 
jmc.stanford.edu

1958 — Perceptron.

1969 — Perceptrons (limits). 
Rod Smith

1986 — Backpropagation.

1997 — LSTM; 1997 — Deep Blue vs Kasparov. 
MIT Press Direct
Nature

1998 — LeNet-5. 
Wikipedia

2006 — Deep Belief Nets.

2012 — AlexNet. 
arXiv

2013 — word2vec. 
NeurIPS Proceedings

2014 — Seq2Seq & Attention; GANs. 
NeurIPS Papers
arXiv
OpenAI CDN

2015 — ResNet. 
arXiv

2016 — AlphaGo. 
OpenAI

2017 — Transformers. 
OpenAI

2018 — BERT. 
arXiv

2019 — GPT-2. 
OpenAI CDN

2020 — GPT-3, RAG, DPR. 
Medium
arXiv
ACL Anthology

2021 — CLIP, DALL·E, AlphaFold2. 
OpenAI
TechCrunch
arXiv

2022 — Stable Diffusion; Nov 30, ChatGPT. 
arXiv
Nature

2023 — GPT-4; LLaMA; Function calling; Assistants API; ReAct; AutoGPT; BabyAGI. 
NeurIPS Proceedings
bioinf.jku.at
arXiv
+2
arXiv
+2
Wikipedia
GitHub

2024 — o1 reasoning line (reasoning-focused).

2025 — Agentic AI becomes mainstream paradigm (surveys & systems). 
arXiv
+1
SpringerLink

🧩 How “each fixed the previous” (one-liners)

Perceptron (1958) brought learning from data → but lacked non-linear capacity → Backprop (1986) trained deep, non-linear nets.

Backprop handled non-linear patterns → but long sequences failed → LSTM (1997) added long-term gates. 
MIT Press Direct

CNNs nailed spatial vision → but lacked sequence/global context → Attention/Transformers (2014–2017) captured long-range dependencies. 
arXiv
OpenAI

Pretrained LMs (BERT/GPT) generalized text → but hallucinated/stale knowledge → RAG/DPR grounded answers with retrieval. 
arXiv
+1
OpenAI CDN
ACL Anthology

LLMs generated plans in text → but couldn’t act → Function calling/Assistants API/ReAct gave tools & action loops → Agentic AI bundles planning+tools+memory+reflection. 
arXiv
+2
arXiv
+2

🛠️ What’s used in today’s era (2025)

Transformers/LLMs (GPT-4-class, LLaMA family) for reasoning & language. 
NeurIPS Proceedings
bioinf.jku.at

RAG stacks (vector DBs + retrievers like DPR) to ground and cite. 
arXiv
ACL Anthology

Diffusion models for images (Stable Diffusion) and editing pipelines. 
arXiv

Agentic scaffolds (ReAct, AutoGen-style multi-agent) + function calling/Assistants API to plan, use tools, and execute tasks. 
arXiv
+2
arXiv
+2

Reasoning-focused models (o1 line, 2024) to improve step-wise problem solving.

License / Attribution

This README summarizes and links to primary papers/blogs. Please check the cited sources for exact methods, dates, and further details.

Sources (selection)

Turing (1950); Dartmouth (1956); Perceptron (1958); Minsky & Papert (1969); Backprop (1986); LSTM (1997); Deep Blue (1997); LeNet-5 (1998); DBNs (2006); AlexNet (2012); word2vec (2013); Seq2Seq & Attention (2014); GANs (2014); ResNet (2015); AlphaGo (2016); Transformers (2017); BERT (2018); GPT-2 (2019); GPT-3 (2020); RAG/DPR (2020); CLIP/DALL·E/AlphaFold2 (2021); Stable Diffusion, ChatGPT (2022); GPT-4, LLaMA, Function Calling, Assistants API, ReAct, AutoGPT, BabyAGI (2023); o1 reasoning line (2024); Agentic AI surveys (2023–2025).
