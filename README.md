<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:6C63FF,100:1a1a2e&height=180&section=header&text=Faizan%20Munsaf&fontSize=42&fontColor=fff&animation=fadeIn&fontAlignY=35&desc=Senior%20AI%2FML%20Engineer%20%C2%B7%20LLM%20Agents%20%C2%B7%20RAG%20%C2%B7%20Voice%20AI%20%C2%B7%20Computer%20Vision&descAlignY=56&descSize=15&descColor=ffffff"/>

<a href="https://github.com/FaizanMunsaf"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=6C63FF&center=true&vCenter=true&repeat=true&width=600&height=40&lines=Senior+AI%2FML+Engineer;LLM+Agents+%26+RAG+Systems;Real-time+Voice+AI;Computer+Vision+%26+Face+Recognition;FastAPI+%C2%B7+AWS+%C2%B7+Azure" alt="Typing SVG" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faizan-munsaf-generative-ai/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-6C63FF?style=for-the-badge&logo=vercel&logoColor=white)](https://faizanmunsaf-github-io.vercel.app/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:faizanmunsaf@gmail.com)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/FaizanMunsaf)

<img src="https://api.iconify.design/lucide/circle-dot.svg?color=%2322C55E&height=14" height="14"/> Building production LLM systems. Say hi: official.faizanmunsaf@gmail.com

</div>

---

## <img src="https://api.iconify.design/lucide/hand.svg?color=%236C63FF&height=24" height="24" align="top"/> Hi, I'm Faizan

I'm an AI/ML engineer based in Lahore with a bit over four years of work behind me. Most of it has been backend-heavy AI work: RAG systems, LLM agents, voice pipelines and computer vision, usually taking a project from a first prototype through to a deployment on AWS, Azure or a client's own servers.

Things I've spent the most time on:

- Agents with LangGraph and MCP, plus n8n for the automation glue
- RAG over Pinecone, FAISS, Azure AI Search and pgvector
- Real-time voice (STT, LLM, TTS) including voice cloning with ElevenLabs and Cartesia, and a lot of latency work
- Face recognition (InsightFace, then AWS Rekognition in production), YOLOv8, OCR and plate reading, GAN/diffusion image enhancement
- Fine-tuning Llama-2 7B with QLoRA, and serving Llama 3.1 70B with Ollama on EC2 GPUs

---

## <img src="https://api.iconify.design/lucide/briefcase.svg?color=%236C63FF&height=24" height="24" align="top"/> Selected work

| Project | What I built | Stack |
|:--|:--|:--|
| **AI health-coaching platform** | A coaching backend that stays grounded in coach material through RAG, and a pluggable voice-clone layer so each coach speaks in their own voice. I instrumented latency end to end (STT, first LLM token, first TTS chunk). | FastAPI, LlamaIndex, Pinecone, ElevenLabs, Cartesia, Heroku |
| **Clinical / physiotherapy care platform** | Multi-role clinical APIs, RAG chat over clinical documents, and async summarization workers. Deployed with Docker and GitLab CI to Azure. | FastAPI, LangChain, GPT-4o, Azure AI Search, RabbitMQ, Celery |
| **In-store voice sales agent** | A real-time voice sales agent that reads emotion from the face (DeepFace) and from audio, then adapts the TTS voice style to match. | LangGraph, Qwen STT/TTS, DeepFace |
| **Face-verified chat app** | Face enrollment and verification, prototyped on local InsightFace and moved to AWS Rekognition for production. | InsightFace, AWS Rekognition, FastAPI |
| **Religious-text Q&A assistant** | RAG over Quran and Hadith with a self-hosted Llama 3.1 70B served by Ollama on an EC2 g5.12xlarge, plus a Next.js chat frontend over WebSockets. | LangChain, FAISS, Ollama, MongoDB, S3, Next.js |
| **AI interview platform** | Bulk resume parsing (OCR routing, then Bedrock structured extraction with quality checks) and a voice agent that runs the interview. | Bedrock, Tesseract, RabbitMQ, Redis, Daily |

---

## <img src="https://api.iconify.design/lucide/git-branch.svg?color=%236C63FF&height=24" height="24" align="top"/> Open-source projects

| Repo | Description |
|:--|:--|
| [**AgentMesh**](https://github.com/FaizanMunsaf/AgentMesh) | A four-agent insurance-claims pipeline (Intake → Firewall → Assessment ⇄ Payout) whose agents talk agent-to-agent. Built for the LabLab hackathon. |
| [**alix-workspace**](https://github.com/FaizanMunsaf/alix-workspace) | An AI-native contract workspace: DOCX editing, grounded Q&A, scoped AI edits and version history. Built on FastAPI, pgvector and React. |
| [**Audio-To-Audio**](https://github.com/FaizanMunsaf/Audio-To-Audio) | A local voice assistant: Whisper → Qwen3 (Ollama) → Kokoro TTS. |
| [**face-recognition**](https://github.com/FaizanMunsaf/face-recognition) | Stores face embeddings and recognizes multiple faces in an image. |
| [**LLama-2-7b-finetune**](https://github.com/FaizanMunsaf/LLama-2-7b-finetune) | QLoRA/PEFT fine-tuning of Llama-2-7B (4-bit NF4, TRL SFTTrainer). |
| [**Marketing-Agent**](https://github.com/FaizanMunsaf/Marketing-Agent) | A marketing agent built on LangGraph and Ollama. |
| [**LangGraph**](https://github.com/FaizanMunsaf/LangGraph) | LangGraph patterns and agent implementations. |
| [**ControlNet-Basics**](https://github.com/FaizanMunsaf/ControlNet-Basics) | Controllable image generation with ControlNet and diffusion models. |

### <img src="https://api.iconify.design/simple-icons/huggingface.svg?color=%236C63FF&height=24" height="24" align="top"/> Hugging Face models

| Model | Type | Description |
|:--|:--:|:--|
| [t5-squad-v1](https://huggingface.co/FaizanMunsaf/t5-squad-v1) | QA | T5 fine-tuned on SQuAD for question generation and answering. It powers AutoQuiz, my project that turns uploaded books into MCQs for teachers |
| [llama2-qlora-finetunined-Quote](https://huggingface.co/FaizanMunsaf/llama2-qlora-finetunined-Quote) | LLM | LLaMA 2 fine-tuned with QLoRA to generate quotes |
| [llama2-qlora-finetunined-french](https://huggingface.co/FaizanMunsaf/llama2-qlora-finetunined-french) | LLM | LLaMA 2 fine-tuned with QLoRA for French |

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%236C63FF&height=24" height="24" align="top"/> Stack

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=python,typescript,javascript&theme=dark"/>

**AI / LLM**<br/>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-6C63FF?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-555555?style=flat-square)
![PEFT/QLoRA](https://img.shields.io/badge/PEFT%20%2F%20QLoRA-FF6F00?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

**Voice / CV / ML**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=flat-square)
![InsightFace](https://img.shields.io/badge/InsightFace-333333?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square)
![Whisper](https://img.shields.io/badge/Whisper_STT-412991?style=flat-square&logo=openai&logoColor=white)

**Backend & data**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white)

**Cloud & DevOps**<br/>
![AWS](https://img.shields.io/badge/AWS_(EC2·S3·Bedrock·Rekognition)-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_(AI_Foundry·ACR·AI_Search)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Heroku](https://img.shields.io/badge/Heroku-430098?style=flat-square&logo=heroku&logoColor=white)

---

## <img src="https://api.iconify.design/lucide/milestone.svg?color=%236C63FF&height=24" height="24" align="top"/> Experience

- **Senior AI/ML Engineer (part-time)**, Devfied · *Nov 2025 – present*
- **ML/AI Engineer**, Gtek · *Sep 2025 – Apr 2026*
- **Senior ML/AI Engineer & Backend Developer**, Transdata · *Sep 2024 – Sep 2025*
- **ML Engineer & Backend Developer**, Software Alliance · *Oct 2022 – Sep 2024*

**B.Sc. Computer Science**, The Superior University, Lahore (CGPA 3.56)<br/>
Generative AI (Coursera) · Deep Learning (NVIDIA) · Prompt Engineering · Machine Learning with Python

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

[![LinkedIn](https://img.shields.io/badge/LinkedIn-faizan--munsaf-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faizan-munsaf-generative-ai/)
[![Email](https://img.shields.io/badge/faizanmunsaf@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:faizanmunsaf@gmail.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-faizanmunsaf-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/faizanmunsaf)
[![X](https://img.shields.io/badge/X-@FaizanMunsaf-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/FaizanMunsaf)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:6C63FF,100:1a1a2e&height=100&section=footer"/>

</div>
