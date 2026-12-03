<!-- Profile README for github.com/ishahzaibarshad. Visual assets live in /assets and are original SVGs. -->

<p align="center">
  <img src="profile-readme/assets/hero-banner.svg" width="100%" alt="Shahzaib Arshad, AI Engineer. Building intelligent AI systems with GenAI, RAG, AI agents and Voice AI." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shahzaib-arshad-butt/"><img src="profile-readme/assets/btn-linkedin.svg" height="44" alt="LinkedIn" /></a>&nbsp;
  <a href="https://github.com/ishahzaibarshad?tab=repositories"><img src="profile-readme/assets/btn-github.svg" height="44" alt="GitHub repositories" /></a>&nbsp;
  <a href="https://shahzaibarshad.base44.app"><img src="profile-readme/assets/btn-portfolio.svg" height="44" alt="Portfolio" /></a>
</p>

<h3 align="center">Building Intelligent AI Systems &nbsp;|&nbsp; GenAI · RAG · AI Agents · Voice AI</h3>

<p align="center">
  AI Engineer with 2 years of hands-on experience shipping LLM applications, retrieval pipelines
  and real-time voice agents in Python, from prototype to Dockerized service.
</p>

<p align="center"><img src="profile-readme/assets/divider.svg" width="100%" alt="" /></p>

<h2><img src="profile-readme/assets/icons/about.svg" width="22" height="22" alt="" />&nbsp; About</h2>

I build AI systems that have to work outside a notebook: voice agents that hold a phone conversation, RAG services that answer from a company's own documents and cite where the answer came from, and backends that expose all of it through clean APIs.

My work sits where **LLMs meet software engineering**. I care about the parts that decide whether an AI feature is usable: grounded answers instead of confident guesses, explicit handling of missing or conflicting information, latency in voice pipelines, input validation, tests and honest documentation of what is and is not done.

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Focus</b><br/>
      Generative AI · RAG · AI agents · real-time Voice AI · LLM automation
    </td>
    <td width="50%" valign="top">
      <b>Core stack</b><br/>
      Python · FastAPI · LangChain · LiveKit · OpenAI / Groq / Gemini · Docker
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Currently</b><br/>
      AI Engineer at Bin Amir Technologies, Rawalpindi
    </td>
    <td width="50%" valign="top">
      <b>Education</b><br/>
      B.S. Software Engineering, NUML Islamabad
    </td>
  </tr>
</table>

<h2><img src="profile-readme/assets/icons/stack.svg" width="22" height="22" alt="" />&nbsp; Technical Expertise</h2>

<p align="center">
  <img src="profile-readme/assets/tech-stack.svg" width="100%" alt="Technical stack. Generative AI: LLM applications, RAG, AI agents, agentic workflows, tool calling, prompt engineering, conversational AI. LLM frameworks and providers: LangChain, OpenAI, Groq, Gemini, Hugging Face. Voice AI: LiveKit Agents, Twilio, Deepgram, Whisper STT, Cartesia TTS, ElevenLabs, Silero VAD, Vapi. Python and backend: Python, FastAPI, Flask, REST APIs, WebSockets, Streamlit. Data, retrieval and ML: PostgreSQL with pgvector, FAISS, MySQL, SQLite, PyTorch, scikit-learn, pandas, NumPy. Deploy and automation: Docker, AWS ECS, GitHub Actions, Git, Make.com, n8n." />
</p>

<h2><img src="profile-readme/assets/icons/projects.svg" width="22" height="22" alt="" />&nbsp; Featured Projects</h2>

<p>Public repositories, each with a README that states what is implemented and what is not. Status labels are taken from the repositories themselves.</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ishahzaibarshad/rag"><img src="profile-readme/assets/project-rag.svg" width="100%" alt="Document RAG Assistant project card" /></a>
      <p><b>Problem:</b> answer questions from private documents without the model inventing facts.</p>
      <p><b>Built:</b> PDF/TXT loading, overlapping chunking, OpenAI embeddings, a persisted NumPy vector index and cosine retrieval. Answers return chunk IDs, file names and PDF pages as sources. Served through a <b>FastAPI</b> <code>POST /query</code> endpoint with input validation, a Streamlit chat UI and a CLI. Retrieved text is treated as untrusted to limit prompt injection. Unit tests run in GitHub Actions.</p>
      <p><a href="https://github.com/ishahzaibarshad/rag"><b>View repository →</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ishahzaibarshad/real-estate-ai-assessment"><img src="profile-readme/assets/project-sales-intel.svg" width="100%" alt="Real Estate Sales Intelligence project card" /></a>
      <p><b>Problem:</b> a technical assessment for a real estate sales team: answer buyer questions from project documents, clean CRM data and rank which leads to call first.</p>
      <p><b>Built:</b> grounded TF-IDF RAG that stacks price premiums correctly and <b>flags conflicting documents</b> (2% vs 2.5% transfer fee) instead of picking one, and refuses to invent unpublished figures. SQL schema that deduplicates a 9,160 row CRM dump. Leakage-aware logistic regression scored with Average Precision on a 6.9% positive class. Flask UI and tests.</p>
      <p><a href="https://github.com/ishahzaibarshad/real-estate-ai-assessment"><b>View repository →</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ishahzaibarshad/livekit-final-expense-agent"><img src="profile-readme/assets/project-voice-agent.svg" width="100%" alt="Final Expense Voice Agent project card" /></a>
      <p><b>Problem:</b> qualify inbound callers by voice and hand qualified leads to a licensed human agent.</p>
      <p><b>Built:</b> a <b>LiveKit</b> agent with Groq Whisper (<code>whisper-large-v3-turbo</code>) for speech recognition, Cartesia <code>sonic-3</code> for speech and Silero VAD for turn detection. A deterministic flow collects age, name and interest, then optionally transfers the call over SIP. Includes Asterisk and LiveKit SIP configs, a local token server and config tests in CI.</p>
      <p><a href="https://github.com/ishahzaibarshad/livekit-final-expense-agent"><b>View repository →</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ishahzaibarshad/livekit-room-voice-assistant"><img src="profile-readme/assets/project-room-assistant.svg" width="100%" alt="LiveKit Room Voice Assistant project card" /></a>
      <p><b>Problem:</b> a conversational voice assistant that keeps working when one model provider is unavailable.</p>
      <p><b>Built:</b> a LiveKit Agents worker that selects its LLM and speech-to-text path from available keys (OpenAI GPT-4.1 or Groq, Groq Whisper or OpenAI transcription), with Cartesia TTS, Silero VAD and live transcription. Ships with a Docker Compose LiveKit dev server and tests for provider selection.</p>
      <p><a href="https://github.com/ishahzaibarshad/livekit-room-voice-assistant"><b>View repository →</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ishahzaibarshad/synthetic-speech-detection"><img src="profile-readme/assets/project-speech-detection.svg" width="100%" alt="Synthetic Speech Detection project card" /></a>
      <p><b>Problem:</b> tell real human speech apart from AI generated voices.</p>
      <p><b>Built:</b> fine-tuned <code>facebook/wav2vec2-base</code> for binary classification on 50,000 preprocessed clips (40k / 5k / 5k split), reaching <b>99.88% validation accuracy</b> in-distribution. Flask upload app with librosa resampling. NUML final year project in a team of 3; I owned the model and backend.</p>
      <p><a href="https://github.com/ishahzaibarshad/synthetic-speech-detection"><b>View repository →</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ishahzaibarshad/livekit-twilio-call-management"><img src="profile-readme/assets/project-call-platform.svg" width="100%" alt="Voice Agent Call Management Platform project card" /></a>
      <p><b>Problem:</b> run outbound voice agent campaigns with contacts, call tracking and meeting bookings in one place.</p>
      <p><b>Built:</b> a <b>FastAPI</b> backend with routes for outbound calls, Twilio webhooks, status callbacks and media streams, a scripted LiveKit agent for qualification and scheduling, SQLite models for contacts, agents, calls and bookings, plus HTML and Streamlit dashboards. The Twilio to LiveKit audio bridge is still in progress.</p>
      <p><a href="https://github.com/ishahzaibarshad/livekit-twilio-call-management"><b>View repository →</b></a></p>
    </td>
  </tr>
</table>

<details>
  <summary><b>More builds</b></summary>
  <br/>

| Project | What it does | Stack | Status |
|:--|:--|:--|:--|
| [Nurse Call System](https://github.com/ishahzaibarshad/nurse-call-management-system) | Receives L7700 device events over UDP, decodes and stores them, pushes live updates to a dashboard and streams optional RTSP cameras | FastAPI · SQLAlchemy · SQLite · WebSockets · OpenCV | Prototype |
| [Twilio LiveKit Outbound Agent](https://github.com/ishahzaibarshad/twilio-livekit-outbound-agent) | Outbound call API with Twilio webhooks, Media Streams handling and a scripted LiveKit voice worker | FastAPI · Twilio · LiveKit · Deepgram · ElevenLabs | Prototype |

</details>

<h2><img src="profile-readme/assets/icons/arch.svg" width="22" height="22" alt="" />&nbsp; How I Build AI Systems</h2>

<p align="center">
  <img src="profile-readme/assets/ai-architecture.svg" width="100%" alt="Reference architecture: user input from voice, chat or REST flows through speech-to-text (Whisper, Deepgram) and a FastAPI backend into an agent orchestrator with tool calling. The agent pulls context from a RAG pipeline (documents, chunking, embeddings, vector search with pgvector or FAISS) and calls an LLM (OpenAI, Groq, Gemini). Responses return as cited text, synthesized speech (Cartesia, ElevenLabs) or automation actions (Make.com, n8n, Twilio)." />
</p>

<p align="center"><sub>A reference view of the components my projects combine. Each repository above implements a part of this flow.</sub></p>

<h2><img src="profile-readme/assets/icons/exp.svg" width="22" height="22" alt="" />&nbsp; Experience</h2>

<table>
  <tr>
    <td width="30%" valign="top"><b>AI Engineer</b><br/><sub>Bin Amir Technologies · Rawalpindi<br/>Jan 2026 – Present</sub></td>
    <td valign="top">Voice AI agents, RAG pipelines, FastAPI services and AI automation, deployed with Docker on AWS ECS.</td>
  </tr>
  <tr>
    <td width="30%" valign="top"><b>Junior Machine Learning Engineer</b><br/><sub>IDRAK AI · Islamabad<br/>Dec 2024 – Jan 2026</sub></td>
    <td valign="top">AI chatbots, ML pipelines for preprocessing, training and evaluation, and FastAPI model serving.</td>
  </tr>
  <tr>
    <td width="30%" valign="top"><b>B.S. Software Engineering</b><br/><sub>National University of Modern Languages · Islamabad<br/>2021 – 2025</sub></td>
    <td valign="top">Final year project: synthetic speech detection with a fine-tuned Wav2Vec2 model.<br/><sub>Certifications: Machine Learning Specialization (DeepLearning.AI) · Prompt Engineering (DeepLearning.AI)</sub></td>
  </tr>
</table>

<h2><img src="profile-readme/assets/icons/now.svg" width="22" height="22" alt="" />&nbsp; Currently Building &amp; Exploring</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Building</b>
      <ul>
        <li>RAG pipelines that hold up in production: retrieval quality, source citations and conflict handling</li>
        <li>Real-time voice agents on LiveKit with telephony (SIP, Twilio)</li>
        <li>LLM services on FastAPI, containerized with Docker</li>
        <li>LLM-powered automation with Make.com and n8n</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>Exploring</b>
      <ul>
        <li>Agentic AI: tool calling, multi-step workflows and guardrails</li>
        <li>Evaluation of RAG answers beyond similarity scores</li>
        <li>Lower latency speech pipelines</li>
        <li>Scalable architecture for AI backends</li>
      </ul>
    </td>
  </tr>
</table>

**Open to conversations about** AI Engineer, Generative AI Engineer, RAG Engineer, AI Agent Developer and Voice AI Engineer roles, remote or hybrid.

<h2><img src="profile-readme/assets/icons/stats.svg" width="22" height="22" alt="" />&nbsp; GitHub Activity</h2>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ishahzaibarshad&show_icons=true&hide_border=true&rank_icon=github&bg_color=0c1222&title_color=22d3ee&icon_color=a78bfa&text_color=c9d1d9&ring_color=22d3ee" height="170" alt="GitHub stats for ishahzaibarshad" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ishahzaibarshad&layout=compact&langs_count=6&hide_border=true&exclude_repo=nurse-call-management-system&bg_color=0c1222&title_color=22d3ee&text_color=c9d1d9" height="170" alt="Most used languages for ishahzaibarshad" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=ishahzaibarshad&hide_border=true&background=0c1222&stroke=1c2740&ring=22d3ee&fire=a78bfa&currStreakNum=e6edf3&sideNums=e6edf3&currStreakLabel=22d3ee&sideLabels=94a3b8&dates=5b6b84" height="170" alt="GitHub contribution streak for ishahzaibarshad" />
</p>

<h2><img src="profile-readme/assets/icons/connect.svg" width="22" height="22" alt="" />&nbsp; Connect</h2>

<p align="center">
  <img src="profile-readme/assets/footer.svg" width="100%" alt="Interested in building intelligent solutions together? Let's connect." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shahzaib-arshad-butt/"><img src="profile-readme/assets/btn-linkedin.svg" height="44" alt="LinkedIn" /></a>&nbsp;
  <a href="https://github.com/ishahzaibarshad"><img src="profile-readme/assets/btn-github.svg" height="44" alt="GitHub" /></a>&nbsp;
  <a href="https://shahzaibarshad.base44.app"><img src="profile-readme/assets/btn-portfolio.svg" height="44" alt="Portfolio" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ishahzaibarshad&style=flat-square&color=22d3ee&label=profile+views" alt="Profile views" />
</p>
