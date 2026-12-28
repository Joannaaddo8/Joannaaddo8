# Hi, I'm Joanna Addo 👋

### AI & Backend Developer · Python · FastAPI · TensorFlow/Keras · PostgreSQL

I train AI models, build the APIs behind them, and test everything so it works in the real world. I'm in my final semester of Software Engineering Technology – Artificial Intelligence at Centennial College in Toronto, and I'm an ISTQB® Certified Tester (CTFL).

🌐 **Portfolio: [joanna-addo-portfolio.netlify.app](https://joanna-addo-portfolio.netlify.app)**

**Open to backend and AI developer roles anywhere in Canada or remote.**

## 🔭 What I'm doing now
- **Full Stack Developer, Teamwork Global Associates** (Jan 2026 – present): I designed, built and deployed their site and workforce management platform (see below).
- **Backend Lead (co-op placement), Budtenders Association** (Oct 2026 – present): backend for a training platform, with a focus on security, data integrity and automated testing (TypeScript, Node.js, Next.js, Payload CMS, PostgreSQL, Vitest).

## 🌱 Currently learning
- Data structures & algorithms in Python
- Building MCP servers with FastMCP

## 🛠️ Tech I work with
**Backend & APIs**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)

**AI / ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A50)
![RAG](https://img.shields.io/badge/RAG-555555)

**Testing, DevOps & Cloud**

![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_Lightsail-232F3E?logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

## 🚀 Three projects I'm proud of
Each one has a demo, write-up and diagrams on my [portfolio](https://joanna-addo-portfolio.netlify.app/projects). The code for all three is private (client and school work), so the portfolio is the place to see them.

### 🏗️ Site and workforce management platform
**Client work · Teamwork Global Associates · 2026**

The client had sites in several regions and no day-to-day view of who was on site or which site needed attention. I gathered the requirements from their managers, then designed, built and deployed the platform.
- GPS and selfie check-in, with late or out-of-area check-ins flagged
- Daily photo reports that managers approve or send back, and a live site map
- Role-based access for admins, managers and site staff
- Deployed with Docker to the client's staging environment on AWS Lightsail over HTTPS, with CI/CD in GitHub Actions and nightly backups

`React + TypeScript` `FastAPI` `PostgreSQL` `Docker on AWS Lightsail` `GitHub Actions`

<img src="images/projects/tga-architecture.png" alt="Workforce platform architecture: phones and laptops reach a Caddy HTTPS front door on AWS Lightsail, which runs production and staging web and API containers backed by PostgreSQL with nightly backups. GitHub Actions tests every pull request and deploys." width="800">

### ♻️ Smart Recycling Sorter
**AI · School project · I led a team of 6 · Centennial College, Fall 2026**

Snap a photo of your trash and the app tells you which Toronto bin it goes in. I shared out the work and built the AI behind it.
- Chose the data source and finished the data transformation
- Built and trained the image model (MobileNetV2, transfer learning): **83.4% accuracy and macro F1 0.815 on 379 unseen photos**
- Built the chatbot: RAG on Toronto's waste rules, with a neural-network router (86% on test questions) that turns away off-topic questions
- Set up CI/CD in GitHub Actions that retests the model and the API on every pull request

Teammates built the backend, the front end and the data extraction.

`TensorFlow/Keras` `MobileNetV2` `FastAPI` `LangGraph` `RAG` `GitHub Actions`

<img src="images/projects/srs-architecture.png" alt="Smart Recycling Sorter architecture: a React front end calls a FastAPI back end with the image model, Gemini disposal tips and a LangGraph assistant with a neural-network router. Parts I built are marked." width="800">

### ✨ Glowpost 🚧 in progress
**AI · Personal project**

An AI assistant for content creators, on iPhone and the web. I wrote the requirements and 181 test cases first, then designed a FastAPI backend with CrewAI agents and a RAG memory in Supabase.
- Built so far: the Growth Strategist agent behind the Ask Glowpost chat, a Caption Writer agent, and two offline graders that check answer quality
- Next: the other planned agents, a live app and a demo video

`FastAPI` `CrewAI` `RAG · pgvector` `Supabase` `React Native`

<img src="images/glowpost/glowpost-system-architecture.png" alt="Glowpost system architecture: iPhone and web apps, a FastAPI back end with a CrewAI team, OpenAI and Tavily, and Supabase Postgres with pgvector." width="800">

More Glowpost designs: [AI agent architecture](images/glowpost/glowpost-ai-agent-architecture.png) · [data model](images/glowpost/glowpost-data-model.png)

## 📂 More projects
| Project | What it is | Stack |
| --- | --- | --- |
| [TransitWatch AI](https://github.com/Joannaaddo8/TransitWatch-AI) | Transit reliability analytics API and dashboard, tested with pytest and GitHub Actions | Python, FastAPI, pandas, React |
| **SmartBudget AI** (in progress) | Personal finance API: transactions, savings goals and Dockerized PostgreSQL | Python, FastAPI, PostgreSQL, Docker, Alembic |
| [Portfolio site](https://joanna-addo-portfolio.netlify.app) ([code](https://github.com/Joannaaddo8/joanaddo-portfolio)) | My portfolio website, live on Netlify | React, Vite |

## 📫 Connect
[Portfolio](https://joanna-addo-portfolio.netlify.app) · [LinkedIn](https://www.linkedin.com/in/joanna-addo) · jaddo8@my.centennialcollege.ca
