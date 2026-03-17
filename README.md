AI Negotiation Agent (Buyer-Side)
An autonomous negotiation system that combines Llama3 (via Ollama) for natural language processing with a deterministic pricing engine to simulate professional, value-driven procurement.

This agent isn't just a chatbot; it’s a strategic negotiator designed to anchor prices, manage concessions, and reach a "fair deal" while respecting strict budgetary constraints.

🚀 Key Features
🧠 Hybrid Strategy Engine: Merges a deterministic concession logic (for financial safety) with Llama3-powered messaging (for human-like persuasion).

⚖️ Adaptive Concession Curves: Dynamically adjusts offers based on the seller's behavior, time pressure, and market benchmarks.

📜 Memory-Augmented (Optional): Leveraging a Concordia-inspired memory system to recall past seller interactions and adjust tactics based on historical reliability or aggression.

🎭 Personality-Driven: Operates with an "Analytical Professional" persona—calm, data-focused, and polite, yet firm on reservation prices.

🧪 Built-in Test Harness: Includes a benchmarking suite to test the agent against Easy, Medium, and Hard mock sellers to measure success rates and average savings.

🛠 Technical Architecture
The agent operates on a four-stage logic loop:

Market Calibration: Calculates target and reservation prices based on quality grades and market data.

Anchoring: Initiates the deal with a calculated low-ball offer (68–80% of market) to set the negotiation floor.

Reciprocity Loop: Analyzes seller counter-offers. If the seller concedes, the agent rewards them with a proportional concession; if the seller is rigid, the agent holds firm.

The "Walk-Away" Protocol: As the round limit approaches, the agent executes a final "best and final" offer or terminates the session to avoid overpaying.

📦 Installation & Setup
1. Clone the Repository
Bash
git clone https://github.com/yourname/ai-negotiation-agent.git
cd ai-negotiation-agent
2. Install Dependencies
Bash
pip install -r requirements.txt
3. Configure Ollama
Ensure you have Ollama installed and the Llama3 model pulled:

Bash
ollama serve
ollama pull llama3
🏃 Usage
To run the standard benchmarking suite and see the agent in action against different seller personalities:

Bash
python negotiation_agent.py
Example Interaction:
Agent: "I’ve reviewed the quality specs. Based on current market value, I can offer $450. I’m focused on value, not just price—let’s land on a fair number."

Seller: "That's too low. I can do $550."

Agent: "I appreciate the movement. Given the immediate payment terms, I can come up to $485. Happy to close if we’re both comfortable."
