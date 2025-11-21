what is the talk about?
Title: Building Production AI Systems at Scale: Lessons from Processing 120K Clinical Documents

What does it take to build a production-ready AI system that processes 120,000+ complex documents at ~$2 per document? This talk shares hard-won lessons from building an AI engine that digitizes and structures unstructured clinical trial data at enterprise scale.

We'll dive into the technical challenges and solutions across:
- Layout preservation and document structure analysis – maintaining semantic integrity while extracting data from complex PDFs
- Table detection and extraction – handling nested tables, merged cells, and domain-specific formatting
- Chain-of-thought reasoning and citation tracking – ensuring model outputs are traceable and verifiable for high-stakes decisions
- Running inference at scale – optimizing for high RPM/TPM on AWS Bedrock while managing costs (half a million dollars spent on research and infrastructure)

Beyond the technical wins, we'll discuss the trade-offs: when to prioritize accuracy over speed, how to balance custom models vs. foundation models, and the operational realities of deploying AI in regulated environments where "good enough" isn't good enough.

This is a practitioner's perspective on taking AI from prototype to production—complete with the messy parts nobody talks about.


We need to take inspiration from below:
```
Speaker

Vlad Dyanchenko

Platform Engineer | OSS Contributor

Briefly speaking, let's look at the current landscape of programming languages and imagine what a next-generation language designed for both humans and machines would look like.

The software development landscape is undergoing a seismic shift. Three years after ChatGPT's debut, AI coding assistants have moved from novelty to necessity. But here's the paradox: while AI can write code in any language, the choice of language dramatically affects the quality, cost, and reliability of AI-generated code. This talk raises a fundamental question: What characteristics define the perfect programming language for the AI era?

In this talk, we'll explore the evolution of programming languages in the age of AI: how expressiveness, safety, and performance converge to form a new paradigm of communication between humans and intelligent systems. We'll compare modern statically and dynamically typed languages such as Rust, Python, Go, and Ruby, and draw lessons from their strengths and limitations. We'll discuss the economics of "cheap tokens" versus "expensive correctness," how compilers become feedback systems for agents, and why traits, macros, and extensibility matter more than ever.
```