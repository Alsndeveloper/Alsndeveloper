# Hi, I'm Alan 👋

Final-year **BSc Computer Science with AI** student at Cardiff Metropolitan University, based in Cardiff, UK.
I'm interested in how large language models can make learning more personal and everyday work more automated.

## 🔭 What I'm working on

**[AgentDesk](https://github.com/Alsndeveloper/agentdesk)** 🚧 *work in progress*
I'm interested in **autonomous workflows**: AI agents that can take a goal and carry out the steps themselves,
while staying safe enough to trust with real work. AgentDesk is my project in that space.
It's a local-first multi-agent assistant built on the Claude Agent SDK. You give it one request, and an
orchestrator agent plans the steps and hands them to specialist agents (researcher, analyst, coder, inbox).
Anything with real consequences, like sending an email or running a command, waits in an approval queue until a
human approves it, and every tool call goes into an audit log. It's planned to include a policy engine,
a web dashboard, and evals that measure success, cost and resistance to prompt injection.

**Adaptive Voice AI Learning Assistant** (dissertation, in research & design)
A voice-activated AI tutor that adapts to each learner. Built on LLMs and retrieval-augmented generation (RAG),
it will track a student's engagement, understanding and confusion from voice and text, then change how it
explains things to suit them.

**LLM workflow automation** (exploring)
Looking at how LLMs can connect workplace tools and take over repetitive tasks.

## 🤖 Past projects

**[ErrandMate](https://github.com/Alsndeveloper/errandmate)** · Errand marketplace web app
Started as a Cardiff Met group project (Tkinter prototype), then rebuilt on my own as a FastAPI + SQLite REST API
with a vanilla-JS web app. Includes rule-based runner matching, fair-price suggestions and natural-language
errand drafting.
- **Data safety:** passwords are salted PBKDF2 hashes, logins use signed, expiring tokens, and secrets come from
  the environment. Public pages never show emails, phone numbers or addresses, and ID numbers are masked before
  they're stored. A privacy test checks every public endpoint for leaked personal data.
- **Validation:** every input is checked with Pydantic schemas (lengths, formats, allowed roles, positive prices),
  every SQL query is parameterised, user text is escaped in the browser, and permission checks guard each step of
  an errand (for example, you can't accept your own errand).
- **Testing:** 22 pytest tests, each on its own temporary database, run in GitHub Actions CI on every push.

**Multi-Modal Robotic Car** · BusinET Programme, Howest University, Bruges (2026)
Represented Cardiff Met and built a Raspberry Pi robotic car, controlled by hand gestures, motion and
brainwave signals, as part of an international team.

## 🛠️ Tech

**Using:** Python · FastAPI · SQLite · pytest · Claude Agent SDK · LLMs · RAG · Raspberry Pi · Zapier · HTML/CSS/JS · Git · GitHub Actions
**Learning:** PyTorch · LangChain · Hugging Face · Whisper (speech-to-text)

## 🌱 Also

I'm a Student Coach at Cardiff Met, helping other students with programming and technical topics.

## 📫 Connect

[LinkedIn](https://www.linkedin.com/in/asunny)

*Open to AI/ML and software internships and graduate roles.*
