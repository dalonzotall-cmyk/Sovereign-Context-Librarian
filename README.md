# The Sovereign Context Librarian

## The Problem: Single-Pass Inference & Context Drift
Open-weights models (like Gemma 3) hallucinate over long contexts because they are forced to process massive data blocks in a single pass. When an AI "bites off more than it can chew," its attention mechanism degrades, resulting in context drift and fabricated outputs. 

## The Solution: Dual-Node Pacing
The Sovereign Context Librarian physically prevents hallucination by stripping the execution model of its burden to remember everything. It splits the workload into two distinct entities:

1. **The Context Librarian (The Manager):** Ingests the full prompt, generalizes the overarching goal, and chunks the required context into isolated, bite-sized blocks.
2. **The AI Worker (The Executor):** Receives the general goal, but is only fed *one bite-sized block at a time*. 

### The Execution Loop
Before generating any final output, the AI Worker must propose a step-by-step plan to the Librarian based *only* on the current block. Once the Librarian approves, the AI executes. The verified output is appended to an immutable Project Folder. 

By artificially constraining the AI's context window to single, verifiable tasks, the hallucination rate drops to near zero. 

