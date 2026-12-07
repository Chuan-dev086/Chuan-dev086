<div align="center">

# Hi, I'm Han Chuan 👋

**Software Engineering Student · Full-Stack & Android Developer**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=500&lines=Quietly+coding%2C+loudly+loving." alt="Quietly coding, loudly loving." />

</div>

---

## About Me

I'm a third-semester Software Engineering student at **Forward College**, focused on full-stack web development and Android development. I enjoy turning ideas into clean, functional software and learning new technologies along the way.

- Currently building **Local AI Chat**, a fully local chatbot with RAG, powered by Ollama
- Learning **Android development with Kotlin** and Jetpack Compose
- Exploring **game development with Unity and C#**
- Interested in backend architecture, containerization and open source
- Reach me at **choon3406@gmail.com**

---

## Tech Stack

**Languages**
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Frontend & Mobile**
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)

**Backend & Database**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)

**Tools**
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

### Tech Summary

| Category | Technologies |
|----------|--------------|
| **Languages** | Kotlin, JavaScript, C#, Python, PHP, HTML5, CSS3 |
| **Game Dev** | Unity 6, URP (2D), 2D Tilemap |
| **Web Frontend** | React, Vite, Material UI, Bootstrap |
| **Mobile** | Jetpack Compose, Material 3, Coroutines |
| **Backend** | Node.js, Express.js, REST APIs, JWT authentication |
| **Database** | MongoDB (Mongoose), MySQL, Qdrant (vector DB) |
| **AI / LLM** | Ollama, RAG, embeddings, vision models |
| **DevOps & Tools** | Docker, Git, Postman, Axios, Ollama |
| **IDEs** | Android Studio, IntelliJ IDEA, VS Code |

---

## Featured Projects

### Local AI Chat
A fully local, private AI chat app with RAG over your own documents. Chats, embeddings and model inference never leave your machine, with no cloud APIs or API keys.

**Stack:** React 19 · Vite · Material UI · Node.js · Express 5 · MongoDB (Mongoose) · Qdrant · Ollama · Docker

- **Real-time streaming** over NDJSON, with stop, regenerate and message editing
- **RAG knowledge base**: upload PDF, Markdown, TXT or CSV files, embedded with `nomic-embed-text` into Qdrant, with cited sources shown under each answer
- **Project workspaces** with their own instructions, files and project-scoped retrieval
- **Vision support**: image uploads are routed automatically to a vision model (`qwen2.5vl` / `llava`)
- **Per-chat model selection** from installed Ollama models, with automatic fallback
- **MongoDB persistence** for sessions and messages, plus pinning, search and Markdown export
- Custom system prompt templates, tunable generation parameters, and backend/frontend tests

[View Repository →](https://github.com/Chuan-dev086/Local-AI-chat)

### Idol Vote Hub
A full-stack K-pop fan voting platform built with the MERN stack, where fans earn hearts and spend them voting for idols in time-limited polls.

**Stack:** React 19 · Vite · Material UI · React Router · Node.js · Express 5 · MongoDB (Mongoose) · JWT · bcryptjs

- **JWT authentication** with bcrypt-hashed passwords and protected routes
- **Heart economy**: daily check-in rewards (+50 hearts every 24h), spent to vote in polls
- **Time-limited polls** with status handling and vote transaction records
- **Admin dashboard** to manage idols, agencies, polls and users
- **Role-based access control** separating admin and user actions

[View Repository →](https://github.com/Chuan-dev086/K-pop-idol-voting-platform)

### UnityFirstGame *(in progress)*
A 2D top-down shooter prototype built with Unity 6: clear a procedurally generated room of enemies, collect coins, then step through the portal to the next room.

**Stack:** Unity 6 · C# · Universal Render Pipeline (2D) · 2D Tilemap · TextMesh Pro

- **Player control**: physics-based WASD movement, mouse aiming and shooting
- **Two enemy types**: a melee chaser with knockback and hit flash, and a ranged mage that keeps its distance and fires projectiles
- **Procedural room generation** with walls and randomly placed obstacles
- **Game loop**: enemy spawner, portal that opens once the room is cleared, magnetized coin pickups
- **Game feel**: health bar, screen shake on damage, follow camera with map bounds

[View Repository →](https://github.com/Chuan-dev086/UnityFirstGame)

[View all projects →](https://github.com/Chuan-dev086?tab=repositories)

---

## Learning Goals (Q1 2027)

- **Kotlin fundamentals in depth:** null safety, data classes, extension functions and coroutines / Flow
- **Jetpack Compose beyond the basics:** navigation, theming and reusable components
- **App architecture:** MVVM with ViewModel and state hoisting
- **Local storage & networking:** Room database and REST API calls with Retrofit

---

## Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/han-chuan-ooi-bb93023a5)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Chuan-dev086)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/ooihanchuan/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:choon3406@gmail.com)

I'm open to collaboration and always happy to learn from experienced developers — feel free to reach out.

<sub>Last updated: December 2026</sub>

</div>
