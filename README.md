# 🌟 HALO: Hallucination Analysis via Likelihood & Oversight  
*A Lightweight Multi-Signal Framework for Detecting Hallucinations in LLM Outputs*

---

## 🚀 Overview

**HALO** is a compact, self-contained Python demonstration that detects hallucinations in LLM-generated content using:

- intrinsic model signals  
- multi-sample self-consistency  
- cross-model agreement  
- lightweight plausibility heuristics  

All **without requiring ground-truth datasets or external knowledge bases**.

The demo implements the core components of the HALO pipeline:

- ✔ Claim Extraction  
- ✔ Self-Consistency Checks  
- ✔ Cross-Model Voting  
- ✔ Plausibility Scoring  
- ✔ Weighted Hallucination Scoring  
- ✔ Global Risk Aggregation  

HALO is designed to be simple, hackathon-ready, and easily extensible.

---

## 🧠 What is HALO?

> **HALO = Hallucination Analysis via Likelihood & Oversight**

HALO evaluates each factual claim in an LLM-generated output using **three signals**:

1. **Intrinsic signals**  
   - repeated YES/NO/UNSURE validation  
   - measures internal model uncertainty  

2. **Cross-model signals**  
   - multiple models vote on the claim  
   - disagreement indicates hallucination  

3. **Plausibility signals**  
   - simple structural checks (dates, numeric ranges, physics)  

These feed into a single interpretable hallucination score:

> **Higher score → higher hallucination risk**

---

## 🧩 Features Implemented in the Demo

### ✔ Claim Extraction  
Splits long answers into atomic factual statements.

### ✔ Self-Consistency  
Repeats the question *"Is this fact correct?"* across `K` evaluations.

### ✔ Cross-Model Voting  
Multiple LLMs independently evaluate each claim.

### ✔ Plausibility Checking  
Flags impossible world facts using cheap heuristics.

### ✔ Weighted Hallucination Score  
Combines the three signals using a simple formula.

### ✔ Global Score  
Aggregates claim-level scores to assess entire outputs.

## 🤖 Switching to a Real LLM (OpenAI, LLaMA, Mistral)

To plug in a real LLM, replace the dummy model with your preferred API:

class OpenAILLMClient(BaseLLMClient):
    def generate(self, prompt, temperature=0.0):
        response = openai.chat.completions.create(
            model="gpt-4.1-mini",
            messages=[{"role": "user", "content": prompt}],
            temperature=temperature
        )
        return response.choices[0].message.content


Then use:

model1 = OpenAILLMClient()
model2 = OpenAILLMClient()
models = [model1, model2]

## How to run?
You can directly clone this github repo - run the ipynb in a jupyter notebook or run the script file that ends with .py extension

## Contributors
Srividhya Sethuraman


