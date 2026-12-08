<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:6C63FF,100:1a1a2e&height=180&section=header&text=Faizan%20Munsaf&fontSize=42&fontColor=fff&animation=fadeIn&fontAlignY=35&desc=Python%20AI%20Engineer%20%C2%B7%20LLMs%2C%20RAG%2C%20agents&descAlignY=56&descSize=15&descColor=ffffff"/>

<a href="https://github.com/FaizanMunsaf"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=6C63FF&center=true&vCenter=true&repeat=true&width=600&height=40&lines=Python+AI+Engineer;LLMs+%C2%B7+RAG+%C2%B7+Agents;Real-time+Voice+AI;FastAPI+%C2%B7+AWS+%C2%B7+Azure" alt="Typing SVG" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faizan-munsaf-generative-ai/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-6C63FF?style=for-the-badge&logo=vercel&logoColor=white)](https://faizanmunsaf-github-io.vercel.app/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:faizanmunsaf@gmail.com)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/FaizanMunsaf)

</div>

---

## <img src="https://api.iconify.design/lucide/hand.svg?color=%236C63FF&height=24" height="24" align="top"/> Hi, I'm Faizan

I'm a Python AI engineer in Lahore with 4+ years of experience. Most of my work is backend-heavy AI: RAG systems, LLM agents and real-time voice pipelines, usually taken from the first prototype to a deployment on AWS, Azure or a client's own servers.

What I spend most of my time on:

- **RAG** over FAISS, Pinecone, Azure AI Search and pgvector, with citations, multilingual answers and latency tuning
- **Agents** with LangGraph and LangChain tools, plus n8n for automation
- **Voice AI**: speech-to-text, LLM and text-to-speech in one loop, voice cloning (ElevenLabs, Cartesia) and end-to-end latency measurement
- **Self-hosted LLMs**: serving Llama 3.1 70B with Ollama on AWS GPUs, and QLoRA fine-tuning of Llama-2 7B
- **Python backends**: FastAPI, PostgreSQL, MongoDB, RabbitMQ, Celery, Docker, CI/CD

---

## <img src="https://api.iconify.design/lucide/briefcase.svg?color=%236C63FF&height=24" height="24" align="top"/> Selected work

| Project | What I did | Stack |
|:--|:--|:--|
| **Multilingual Islamic RAG assistant** (AllahuAlam, a client in Denmark) · *in production* | Led it from the first client meeting to production. RAG over Quran, hadith and tafsir texts in 9 languages including Arabic, Urdu and Danish. Benchmarked 12+ LLMs and 12 embedding models, then served Llama 3.1 70B with Ollama on an AWS g5.12xlarge. | FastAPI, LangChain, FAISS, Ollama, MongoDB, SeamlessM4T, WebSockets |
| **Healthcare RAG and AI coaching** (two healthcare apps at Transdata) · *in production* | Built the RAG pipeline for a clinical / physiotherapy platform (streaming answers, per-organization data isolation) and the backend of an AI wellbeing-coaching iOS app with per-coach retrieval and cloned coach voices. Measured latency from speech-to-text to the first audio chunk. | FastAPI, LangChain, LlamaIndex, GPT-4o, Azure AI Search, Pinecone, RabbitMQ, Celery, ElevenLabs |
| **Real-time voice sales agent** (Gtek, a US-based product company) | Built and deployed a spoken sales agent on LangGraph with local Qwen speech-to-text and text-to-speech. It reads emotion from the camera and the voice and changes the reply voice style to match. | LangGraph, Qwen STT/TTS, DeepFace, FastAPI |
| **AI interview platform** (contract project) | Resume parsing with OCR fallback and parallel LLM extraction, and a live voice interview bot with real-time answer scoring. | Pipecat, Daily (WebRTC), Whisper, Kokoro, GPT-4o-mini, RabbitMQ, Redis |
| **MONAL Paris** ([monalparis.fr](https://monalparis.fr)) · *live* | Solo full-stack and DevOps for a restaurant ordering platform: delivery radius checks, a 14-module admin app with push notifications, 16 languages, near-zero-downtime deploys. | Next.js, Express, TypeScript, Prisma, PostgreSQL, AWS EC2 + RDS, Cloudflare |
| **AmanahKit** · *on Google Play* | Offline ledger app: loans with monthly interest, reminders that survive a reboot, PDF receipts with signature, 4 languages including right-to-left Urdu. | Kotlin, Jetpack Compose, Room |

---

## <img src="https://api.iconify.design/lucide/git-branch.svg?color=%236C63FF&height=24" height="24" align="top"/> Featured projects

| Repo | What it is |
|:--|:--|
| [**alix-workspace**](https://github.com/FaizanMunsaf/alix-workspace) | AI contract workspace: import a DOCX, edit it, ask questions answered with clause citations, and review AI redlines with version history. FastAPI, pgvector, Gemini, React + TipTap. |
| [**AgentMesh**](https://github.com/FaizanMunsaf/AgentMesh) | Hackathon team project: four agents process an insurance claim together, and a policy "firewall" agent decides which personal fields each agent may see. FastAPI, LangGraph, Chroma, Next.js. |
| [**Marketing-Agent**](https://github.com/FaizanMunsaf/Marketing-Agent) | LangGraph agent that finds and scores sales leads from the web and drafts outreach emails, running on local models through Ollama. Work in progress. |
| [**Code-Mentor**](https://github.com/FaizanMunsaf/Code-Mentor) | RAG Python tutor: answers from your own course files, adapts to the learner's level and generates quizzes from the conversation. FAISS, Gemini, FastAPI, Streamlit. |
| [**Audio-To-Audio**](https://github.com/FaizanMunsaf/Audio-To-Audio) | Speech-to-speech assistant: Whisper, then Gemini, then Kokoro TTS, in a Streamlit app. |
| [**AutoQuiz**](https://github.com/FaizanMunsaf/Mechanized-Objective-Response--NLP) | University team project: generates MCQs, true/false, fill-in-the-blank and matching questions from text. Includes the T5 model I fine-tuned on SQuAD. |
| [**LLama-2-7b-finetune**](https://github.com/FaizanMunsaf/LLama-2-7b-finetune) | QLoRA fine-tuning of Llama-2-7B-chat on a single Colab T4 (4-bit NF4, PEFT, TRL). |
| [**MicrosoftFoundry**](https://github.com/FaizanMunsaf/MicrosoftFoundry) | Study notebooks for Microsoft Foundry agents: Agent Service tools, Agent Framework workflows, A2A and MCP. |

### <img src="https://api.iconify.design/simple-icons/huggingface.svg?color=%236C63FF&height=24" height="24" align="top"/> Hugging Face models

| Model | Type | Description |
|:--|:--:|:--|
| [t5-squad-v1](https://huggingface.co/FaizanMunsaf/t5-squad-v1) | Question generation | T5-base fine-tuned on SQuAD; powers AutoQuiz |
| [llama2-qlora-finetuned-Quote](https://huggingface.co/FaizanMunsaf/llama2-qlora-finetuned-Quote) | LLM | Llama 2 fine-tuned with QLoRA to generate quotes |
| [llama2-qlora-finetuned-french](https://huggingface.co/FaizanMunsaf/llama2-qlora-finetuned-french) | LLM | Llama 2 fine-tuned with QLoRA for French |

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%236C63FF&height=24" height="24" align="top"/> Stack

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=python,typescript,javascript,kotlin&theme=dark"/>

**LLMs, RAG and agents**<br/>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-6C63FF?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI_%2F_Azure_OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![PEFT/QLoRA](https://img.shields.io/badge/PEFT%20%2F%20QLoRA-FF6F00?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

**Vector search**<br/>
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![Azure AI Search](https://img.shields.io/badge/Azure_AI_Search-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Voice and vision**<br/>
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square)
![Cartesia](https://img.shields.io/badge/Cartesia-333333?style=flat-square)
![Pipecat](https://img.shields.io/badge/Pipecat-555555?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=flat-square)

**Backend and data**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Cloud and DevOps**<br/>
![AWS](https://img.shields.io/badge/AWS_(EC2·S3·RDS)-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_(AI_Foundry·ACR·Blob)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Heroku](https://img.shields.io/badge/Heroku-430098?style=flat-square&logo=heroku&logoColor=white)

---

## <img src="https://api.iconify.design/lucide/milestone.svg?color=%236C63FF&height=24" height="24" align="top"/> Experience

- **Senior AI/ML Engineer (part-time)**, Devfied · *Nov 2025 – present*
- **ML/AI Engineer**, Gtek · *Sep 2025 – Apr 2026*
- **Senior ML/AI Engineer & Backend Developer**, Transdata · *Sep 2024 – Sep 2025*
- **ML Engineer & Backend Developer**, Software Alliance · *Oct 2022 – Mar 2025* (part-time from Sep 2024)

**B.Sc. Computer Science**, The Superior University, Lahore (CGPA 3.56)<br/>
Generative AI with LLMs (DeepLearning.AI & AWS) · Machine Learning with Python (IBM) · Prompt Engineering for ChatGPT (Vanderbilt)

---

<div align="center">

## <img src="https://api.iconify.design/lucide/activity.svg?color=%236C63FF&height=24" height="24" align="top"/> GitHub activity

<img src="https://github-stats-extended.vercel.app/api?username=FaizanMunsaf&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" height="165"/>
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=FaizanMunsaf&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" height="165"/>

<img width="70%" src="https://github-readme-streak-stats-eight.vercel.app?user=FaizanMunsaf&theme=tokyonight&hide_border=true"/>

<img alt="Contribution snake" src="https://raw.githubusercontent.com/FaizanMunsaf/FaizanMunsaf/output/github-contribution-grid-snake-dark.svg"/>

</div>

---

<div align="center">

### <img src="https://api.iconify.design/lucide/mail.svg?color=%236C63FF&height=24" height="24" align="top"/> Contact

The easiest way to reach me is LinkedIn or email. I'm looking for full-time roles and also take freelance work on agents, RAG and voice.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-faizan--munsaf--generative--ai-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faizan-munsaf-generative-ai/)
[![Email](https://img.shields.io/badge/faizanmunsaf@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:faizanmunsaf@gmail.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-faizanmunsaf-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/faizanmunsaf)
[![X](https://img.shields.io/badge/X-@FaizanMunsaf-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/FaizanMunsaf)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:6C63FF,100:1a1a2e&height=100&section=footer"/>

</div>
