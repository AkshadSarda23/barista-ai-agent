☕ Barista AI Agent

An interactive, menu-grounded AI barista assistant built with Google Agent Development Kit (ADK), Gemini, and Streamlit. The agent acts as a friendly coffee shop barista that recommends drinks and pastries strictly from the live menu.json catalog while respecting dietary restrictions, allergens, and customer preferences.

✨ Features

Strict Menu Grounding: Uses a custom ADK tool (get_menu) to read directly from menu.json, ensuring the AI only recommends items that are actually on the menu.

Dietary & Allergen Awareness: Filters and recommends items based on exact menu tags (e.g., dairy-free, vegan, sugar-free, strong, sweet, hot, cold) and allergen lists.

Smart Clarifying Questions: When a customer's request is vague, the barista asks exactly one friendly clarifying question to narrow down their preference.

Interactive Streamlit UI: Features a sticky branded header, a live sidebar displaying the full menu with prices, tags, and allergen warnings, and a stateful chat interface powered by InMemoryRunner.

Flexible Secret Management: Safely loads GOOGLE_API_KEY from either a local .env file or Streamlit Secrets (st.secrets).

🛠️ Tech Stack

AI Framework: Google ADK (google-adk) (LlmAgent, App, InMemoryRunner)

Model: gemini-3.5-flash

Frontend: Streamlit

Configuration: python-dotenv & JSON-based menu store

📁 Project Structure

barista-ai-agent/
├── agent.py            # Defines the ADK LlmAgent, get_menu tool, and App object
├── app.py              # Streamlit web interface and chat runner
├── menu.json           # Coffee shop menu catalog with prices, tags, and allergens
├── requirements.txt    # Python dependencies
└── .env                # Local environment variables (not committed)


🚀 Getting Started

1. Prerequisites

Python 3.10 or higher

A Google AI Studio API Key (GOOGLE_API_KEY)

2. Clone the Repository

git clone https://github.com/AkshadSarda23/barista-ai-agent.git
cd barista-ai-agent


3. Install Dependencies

pip install -r requirements.txt


4. Configure Environment Variables

Create a .env file in the root directory and add your Gemini API key:

GOOGLE_API_KEY=your_google_api_key_here


(If deploying to Streamlit Community Cloud, add GOOGLE_API_KEY in your app's Secrets settings instead.)

5. Run the Application

streamlit run app.py


The app will open in your browser at http://localhost:8501.

💬 Example Prompts

Try asking the barista:

"What dairy-free pastries do you have?"

"I want something cold and strong."

"Can you recommend a sweet, hot drink?"

"Do you have anything vegan?"

📝 Customizing the Menu

You can add, edit, or remove items in menu.json using the following schema:

{
  "name": "Matcha Oat Latte",
  "description": "Ceremonial grade matcha whisked with steamed oat milk.",
  "price": 5.25,
  "tags": ["hot", "dairy-free", "sweet"],
  "allergens": []
}


Both the Streamlit sidebar and the AI barista's get_menu() tool will automatically reflect your updates.
