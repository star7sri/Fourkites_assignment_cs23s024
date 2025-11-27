🌟 ## HALO: Hallucination Analysis via Likelihood & Oversight ##

A Lightweight Multi-Signal Framework for Detecting Hallucinations in LLM Outputs

🚀 ## Overview ##

HALO is a compact, self-contained Python demonstration that shows how hallucinations in LLM-generated content can be detected using intrinsic model signals, consistency checks, and lightweight plausibility rules—all without requiring ground-truth datasets or external knowledge bases.

This demo implements the core principles of the HALO framework:

✔ Claim Extraction

✔ Self-Consistency Checks

✔ Cross-Model Voting

✔ Plausibility Heuristics

✔ Weighted Hallucination Scoring

✔ Global Risk Aggregation

The entire system is designed for clarity, extensibility, and hackathon-friendly experimentation.

🧠 What is HALO?

HALO = Hallucination Analysis via Likelihood & Oversight

HALO uses a tri-signal strategy to evaluate each factual claim in an LLM’s output:

Intrinsic signals
– How consistent is the model with itself?

Cross-model signals
– Do other models agree?

Plausibility signals
– Does the claim violate basic world structure?

These signals feed into a clear, interpretable score:

Higher score → higher hallucination risk

🧩 Features Implemented in the Demo
✔ Claim Extraction

Breaks the model’s response into atomic factual claims.

✔ Self-Consistency

Repeats the question “Is this fact correct?” to the model
and collects:

YES probability

NO probability

UNSURE probability

✔ Cross-Model Voting

Multiple LLMs independently evaluate each claim.

✔ Plausibility Scoring

A simple rule-based checker flags:

impossible dates

illogical numeric ranges

physically incorrect statements

✔ Weighted Hallucination Score

Uses a tunable formula combining all three signals.

✔ Global Hallucination Score

Aggregates claim-level risk for the entire LLM response.

🔧 How To Run
1. Clone the repo
git clone https://github.com/<your-username>/Fourkites_assignment_cs23s024.git
cd Fourkites_assignment_cs23s024

2. Run the demo
python Hallucination_detection_framework_demo.py


Expected example output:

--- Claim 1 ---
Text: Marie Curie won the Nobel Prize in Chemistry in 1911.
Hallucination score: 0.03

--- Claim 2 ---
Text: Marie Curie discovered penicillin.
Hallucination score: 0.89

Global hallucination score: 0.89



🤖 Using a Real LLM (GPT-4, LLaMA, Mistral)

You can replace the dummy model with a real one by implementing:

class OpenAILLMClient(BaseLLMClient):
    def generate(self, prompt, temperature=0.0):
        response = openai.chat.completions.create(
            model="gpt-4.1-mini",
            messages=[{"role": "user", "content": prompt}],
            temperature=temperature
        )
        return response.choices[0].message.content


Then update the main block:

model1 = OpenAILLMClient()
model2 = OpenAILLMClient()
models = [model1, model2]

📊 HALO Pipeline
LLM Output
    ↓
Claim Extraction
    ↓
Intrinsic Evaluation  
    ↙       ↓        ↘
Self      Cross      Plausibility
Consistency  Model      Heuristics
    ↓         ↓          ↓
     Weighted Combination → H(c)
                ↓
     Global HALO Score

🎯 Use Cases

Detect hallucinations in generated reports or analyses

Filter risky content in enterprise AI workflows

Provide trust layers around conversational agents

Score factual reliability in QA systems

Prototype hallucination detection in hackathons and research projects

🏁 Why HALO Matters

HALO shows that hallucination detection can be:

✔ Efficient

✔ Ground-truth-free

✔ Interpretable

✔ Modular

✔ Applicable to any LLM

It establishes a simple yet powerful reliability layer that can be scaled up into production-grade systems.

⭐ Contributors

Srividhya Sethuraman – Design & Implementation


📜 License

MIT License — feel free to use and extend.
