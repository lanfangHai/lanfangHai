# Lanfang Hai

I build tools to test language models and AI agents. My recent projects examine which passages help a model answer scientific questions and whether an agent actually makes the changes it reports.

I’m a Master of Information Systems Management student at Carnegie Mellon University, graduating in May 2027. I previously worked on developer tools at Tesla and image analysis at the Morgridge Institute for Research.

[LinkedIn](https://www.linkedin.com/in/lanfang-hai/)

## Selected engineering work

### [Whose Evidence Helps?](https://github.com/RodyXie/generative-ai-project)

**Python · PyTorch · QLoRA · AWS EC2**

I fine-tuned Qwen2.5-7B-Instruct on 4,450 examples and built the generation and scoring pipeline. I also wrote checks to verify the frozen test inputs and recompute scores from saved predictions.

Our team compared two passage selectors on 1,451 scientific questions using the same generator. The selector trained on generator feedback scored **1.60 points higher on Answer-F1** and **1.32 points lower on Evidence-F1** than the selector trained on human labels.

[Training code](https://github.com/RodyXie/generative-ai-project/blob/aac14fa4bd176d4a28db52df3ea0ce5118506b27/code/c_qlora_sft.py) · [My verification work](https://github.com/RodyXie/generative-ai-project/commit/ad8ffad9f126af84c15bb84181848642fbe7c6f7) · [Test results](https://github.com/RodyXie/generative-ai-project/blob/aac14fa4bd176d4a28db52df3ea0ce5118506b27/reports/test_results.md)

### [Universal Agent Benchmark](https://github.com/cmu-universal-agent/universal-agent-benchmark)

**Python · OpenAI Agents SDK · LangGraph · CrewAI**

I implemented the OpenAI Agents SDK integration for a 16-tool retail environment. I registered the tools, connected the asynchronous runner and wrote offline tests to check the recorded tool calls. The benchmark checks the final records against the requested action, even when the agent’s reply sounds correct.

Our team ran **180 main evaluations and 48 targeted repeats** across three frameworks. I also documented the stress tests and helped define how to classify failures.

[My SDK implementation](https://github.com/cmu-universal-agent/universal-agent-benchmark/commit/cd6a694515ba74fbfecc7d0429f2ffb0f0fbc959) · [Offline tests](https://github.com/cmu-universal-agent/universal-agent-benchmark/blob/main/tests/openai_agents_sdk/test_retail_wrapper_evidence.py) · [Stress tests](https://github.com/cmu-universal-agent/universal-agent-benchmark/commit/8ff1c97f2845c18978db402c5f72d116057eed1f)

### [Cell Painting evaluation at Caicedo Lab](https://github.com/CaicedoLab/cell-painting-devbench)

**Python · PyTorch · NumPy · SciPy**

I contributed code for batching microscopy image channels during feature extraction and normalizing the resulting profiles. I also worked on notebooks for aggregating profiles by well and aligning them with CellProfiler features.

[Batch processing](https://github.com/CaicedoLab/cell-painting-devbench/commit/5af66827a6ea644bacaa62dd19b69febd83f241a) · [Profile normalization](https://github.com/CaicedoLab/cell-painting-devbench/commit/2c299cd383c736447422c47a232d0108989b2042) · [Notebook contributions](https://github.com/CaicedoLab/cell-painting-devbench/commit/82f165aedb2a5abb15634aed4dd91e21f0cc5322)

## More projects

- [Shared Living](https://github.com/lanfangHai/shared-living-app) — I revised a team-built React app for assigning chores, splitting bills and tracking repayments. Supabase manages sign-in and household roles. [Screenshots and setup](https://github.com/lanfangHai/shared-living-app#readme)
- [Amazon review analysis](https://github.com/lanfangHai/Group6PRoject) — Our team used R to compare rating distributions, word frequencies and topics across product categories.
- [Yoga Buddy](https://lanfanghai.github.io/yoga-buddy-mockups/) — Try a staff workflow for registering a customer, checking age-based pricing and confirming a sample pass sale. [Source](https://github.com/lanfangHai/yoga-buddy-mockups)
