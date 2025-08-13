<div align="center">

# 👾 The Living Dungeon 👾

**An experimental 2D Dungeon Crawler where the world, its story, and its inhabitants are generated in real-time by a multi-agent AI system.**

</div>

<p align="center">
  <img src="https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExb2owdXBpamZ1YTloY3l6cWtveXVzN25renk5N3cycTZtdmhqN2d0MSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/KeaxABr5QKlfa4ZHca/giphy.gif" alt="Gameplay Demo"/>
</p>

<p align="center">
    <img src="https://img.shields.io/badge/python-3.11+-blue.svg" alt="Python Version">
    <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
    <img src="https://img.shields.io/badge/status-in%20development-orange.svg" alt="Project Status">
</p>

---

Welcome to **The Agent Lab's** first experiment! "The Living Dungeon" isn't just a game—it's a world brought to life by an AI Dungeon Master that crafts a unique, emergent narrative for every single playthrough. Forget pre-scripted encounters; every step you take is a new story waiting to be told.

### ✨ What Makes It Live?

* **An AI Dungeon Master:** A multi-tiered agentic system acts as the creative director, planner, and executor of your adventure.
* **Emergent Narrative:** The story, monsters, and loot are generated dynamically based on your actions and the AI's secret narrative goals.
* **Persistent Memory:** The AI remembers key events, weaving your past actions into future descriptions for a truly cohesive story.
* **Immersive Egyptian Theme:** A moody, pixel-art inspired frontend that pulls you into the world of a lost tomb.

---

### 🏛️ Inside the Machine: The Agentic Architecture

"The Living Dungeon" runs on a three-tiered hierarchy of collaborating AI agents, allowing for complex, goal-oriented behavior to emerge.

1.  **The Director (The Planner):** Sets the secret, high-level narrative goal for the entire adventure.
2.  **The Dungeon Master (The Orchestrator):** Executes the Director's plan, manages game state, and holds the long-term memory.
3.  **The Specialists (The Executors):** A team of agents for specific creative tasks: a **World-Builder**, a **Storyteller**, and a **Monster-Designer**.

---

### 🛠️ Tech Stack

This project is built with a **full-stack Python** philosophy for seamless integration and rapid development.

* **Backend Server:** **FastAPI**
* **Agentic Framework:** **LangChain**
* **LLM Provider:** **Groq**
* **Vector Database:** **ChromaDB**
* **Frontend UI:** **NiceGUI**

---

### 🚀 Your First Adventure: Getting Started

Ready to explore? Get the dungeon running on your local machine in 5 steps.

**1. Clone the Repository**
```bash
git clone [https://github.com/your-username/the-living-dungeon.git](https://github.com/your-username/the-living-dungeon.git)
cd the-living-dungeon
```

**2. Set Up the Environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

**3. Install Dependencies**
```bash
pip install -r requirements.txt
```

**4. Configure API Keys**
Create a `.env` file and add your Groq API key:
```
GROQ_API_KEY="your-groq-api-key-here"
```

**5. Run the Application**
```bash
cd app
uvicorn main:app --reload
```
Navigate to `http://127.0.0.1:8000` and begin your journey!

---

### 🎮 Your First Command

The game is controlled via simple text commands. Try this one to start:

`look around`

The AI Dungeon Master will interpret your command and describe what you see. Good luck, adventurer.

---

### 🔮 Join the Adventure: Future Roadmap & Contributions

"The Living Dungeon" is an ongoing experiment. Future versions will explore:

* **The "2.0" Upgrade:** Implementing more sophisticated sub-agents (e.g., a "Puzzle Designer").
* **Improved Frontend:** Moving to a more advanced, tile-based SVG canvas.
* **Persistent Player State:** Adding a database to save and load games.

This is an open-source project, and contributions are welcome! Feel free to open an issue or submit a pull request.

---

### License

This project is licensed under the **MIT License**.
