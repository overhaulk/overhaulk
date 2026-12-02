![Harsh Vardhan — Applied AI Engineering](https://raw.githubusercontent.com/overhaulk/overhaulk/main/docs/art/profile-heading.svg)

## About me

I build AI applications and the Python services behind them. I enjoy the whole engineering cycle, from choosing a simple baseline to serving a model through an API and testing it on unfamiliar data. I’m especially interested in how language models find evidence, choose tools, and act within a user’s permissions.

**Core skills** &nbsp; Machine learning · Deep learning · Generative AI · LLM applications · RAG · Agentic AI · MCP · Python backend engineering

**Core tools** &nbsp; Python · PyTorch · scikit-learn · NumPy · FastAPI · Pydantic · SQLite · FAISS · ONNX Runtime · Docker · GitHub Actions

| Area | How I work |
| --- | --- |
| **Retrieval-augmented generation (RAG)** | I compare lexical and embedding-based search, trace retrieved passages to their sources, and measure whether the right evidence appears in the top results. |
| **Agentic AI and MCP** | I connect assistants to typed tools through the Model Context Protocol. I design workflows with scoped permissions, human approval for sensitive actions, and an audit trail that explains each decision. |
| **Machine learning and deep learning** | I work with anomaly detection, transformer text classifiers, and object detection. I compare models with simple baselines and examine false alarms, missed cases, and overlap between training and test data. |
| **Python backend and ML deployment** | I build authenticated APIs, validate inputs, serve local inference, and package services with Docker. I use integration tests to check the full path from a request to its recorded outcome. |

## Featured engineering projects

[![SentinelAI — see the policy gateway](https://raw.githubusercontent.com/overhaulk/overhaulk/main/docs/art/SentinelAI.svg)](https://overhaulk.github.io/overhaulk/#SentinelAI)

<details>
<summary><strong>Trace a blocked send</strong></summary>

A support agent can read an assigned order and still be denied permission to send its contents. SentinelAI checks the recipient and proposed action, then records the rule and decision. The demo uses a simulated Gmail outbox.

[Run the walkthrough](https://github.com/overhaulk/SentinelAI#quick-start) · [Connect a client](https://github.com/overhaulk/SentinelAI/blob/main/docs/clients.md) · [Repository](https://github.com/overhaulk/SentinelAI)

</details>

[![rex-ai — compare the shipping boundary](https://raw.githubusercontent.com/overhaulk/overhaulk/main/docs/art/rex-ai.svg)](https://overhaulk.github.io/overhaulk/#rex-ai)

<details>
<summary><strong>Inspect the boundary case</strong></summary>

In the bundled fixture, $49.99 incurs a $5.99 shipping fee and $50.00 ships free. The Windows CLI checks the inferred rule against measured program output. The browser demo lets you switch between the underlying observations.

[Open evidence explorer](https://overhaulk.github.io/rex-ai/) · [Read sample report](https://github.com/overhaulk/rex-ai/blob/main/examples/shipping-v2/report.md) · [Repository](https://github.com/overhaulk/rex-ai)

</details>

[![rag-aiml-assistant-evals — inspect the retrieval benchmark](https://raw.githubusercontent.com/overhaulk/overhaulk/main/docs/art/rag-aiml-assistant-evals.svg)](https://overhaulk.github.io/overhaulk/#rag-aiml-assistant-evals)

<details>
<summary><strong>Explore a retrieval result</strong></summary>

The lexical baseline retrieves the expected source in its top three for 10 of 12 labeled questions. Each result links to a paragraph, so you can inspect both successful matches and the two misses.

[Explore the 12 questions](https://overhaulk.github.io/rag-aiml-assistant-evals/) · [Read evaluation notes](https://github.com/overhaulk/rag-aiml-assistant-evals/blob/main/EVALUATION.md) · [Repository](https://github.com/overhaulk/rag-aiml-assistant-evals)

</details>

[![road-damage-detection-mlops — compare the two evaluations](https://raw.githubusercontent.com/overhaulk/overhaulk/main/docs/art/road-damage-detection-mlops.svg)](https://overhaulk.github.io/overhaulk/#road-damage-detection-mlops)

<details>
<summary><strong>Compare the evaluation settings</strong></summary>

The historical notebook reports 0.8141 mAP50 on its test split. A separately trained, small model scored 0 on 22 external frames. Training conditions and image sources differ, so the gap cannot be attributed to a single cause.

[Inspect the evaluation](https://overhaulk.github.io/road-damage-detection-mlops/) · [Read the split audit](https://github.com/overhaulk/road-damage-detection-mlops/blob/main/evaluation/visual-overlap.json) · [Repository](https://github.com/overhaulk/road-damage-detection-mlops)

</details>

## More work

[Fingerprint attendance and risk modelling](https://github.com/overhaulk/attendance-risk-iot) · [Case study: what 112 deepfake test frames represent](https://github.com/overhaulk/deepfake-detector-pytorch)
