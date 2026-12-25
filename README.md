![Cloth account book cover with white stitching. It reads: Giddaluru Damodhar, Backend and AI Engineer, network engineering enthusiast. The stitching joins five stops: browser, edge, service, database and agent.](assets/header.svg)

I'm a final-year Computer Science student at Lovely Professional University, Punjab, India, graduating in 2027. I build payment systems in Java and AI systems in Python. [Try my three newest projects in your browser](#newest-projects).

<p>
<a href="https://www.linkedin.com/in/giddaluru-damodhar06/"><img src="assets/linkedin.svg" width="32%" alt="LinkedIn"></a>
<a href="https://www.kaggle.com/giddadamodar"><img src="assets/kaggle.svg" width="32%" alt="Kaggle"></a>
<a href="mailto:giddalurudamodhar6@gmail.com"><img src="assets/email.svg" width="32%" alt="Email"></a>
</p>

## Certifications

Click a card to see the certificate.

<p>
<a href="https://learn.microsoft.com/api/credentials/share/en-us/GIDDALURUDAMODHAR-6819/458FC7FED8981EEF"><img src="assets/cert-azure.svg" width="32%" alt="Microsoft Certified: Azure Administrator Associate"></a>
<a href="https://www.credly.com/badges/8ed34535-bfb6-4a59-8ef6-cd3c3cda9dfb"><img src="assets/cert-aws.svg" width="32%" alt="AWS Certified Cloud Practitioner"></a>
<a href="https://drive.google.com/file/d/1bSs94riycJwF4T4dkFxV8bztVVlkBc3d/view"><img src="assets/cert-oracle.svg" width="32%" alt="Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate"></a>
<a href="https://www.coursera.org/account/accomplishments/specialization/SVM2I1T7XJVP"><img src="assets/cert-deep-learning.svg" width="32%" alt="Deep Learning Specialization, DeepLearning.AI"></a>
<a href="https://www.coursera.org/account/accomplishments/specialization/BV0H02EC1DC0"><img src="assets/cert-machine-learning.svg" width="32%" alt="Machine Learning Specialization, Stanford Online and DeepLearning.AI"></a>
<a href="https://academy.claude.com/verify/faab449e41092618de15f068106e2880"><img src="assets/cert-claude-code.svg" width="32%" alt="Claude Code 101, Claude Academy by Anthropic"></a>
</p>

## Tech stack

Every key is a tool I use. Watch the keyboard type: its screen names the public project where I used the tool, if there is one. The grey keys are the groups.

![A keyboard with 49 tools as keys, grouped by browser, edge, service, database, models, agent, AI coding, test and ship. The same tools are listed as text below.](assets/tech-keys.svg)

<details>
<summary>Read the tech stack as text</summary>

| Group | Tools |
| :--- | :--- |
| **Browser** | React, TypeScript, JavaScript, Vite, HTML, CSS, Streamlit |
| **Edge** | Nginx |
| **Service** | Java, Spring Boot, Python, FastAPI, Flask, Kafka |
| **Database** | PostgreSQL, MySQL, SQLite, Redis, Supabase, SQLAlchemy |
| **Models** | Gemini, Groq, Llama, OpenAI SDK, Ollama |
| **Agent** | MCP, RAG, LangChain, LangGraph, Sentence Transformers, PyTorch, scikit-learn, OpenCV, MediaPipe, spaCy, NumPy, pandas |
| **AI coding** | Claude Code, Cursor, Codex, GitHub Copilot |
| **Test** | pytest, JUnit 5, Vitest |
| **Ship** | Docker, GitHub Actions, Kubernetes, Terraform, AWS |

</details>

## Newest projects

Click a picture to try the project in your browser. There is nothing to install and no account to make.

<p>
<a href="https://fraudshield-two-theta.vercel.app/desk.html"><img src="assets/card-fraudshield.png" width="32%" alt="FraudShield: the receipt of a payment of ₹85,500 at night is stamped Stopped, with a 90% chance of fraud"></a>
<a href="https://gaugewitness.vercel.app/room.html"><img src="assets/card-gaugewitness.png" width="32%" alt="GaugeWitness: the camera reads 1.19 bar on the gauge, the hacked screen shows 0.90 bar, and the alarm says the control screen is wrong"></a>
<a href="https://policy-rag-assistant-topaz.vercel.app/try.html"><img src="assets/card-policy-rag.png" width="32%" alt="Policy RAG Assistant: an answer about keeping bank records, beside the page with the exact sentence marked"></a>
</p>

| Project | What it does |
| :--- | :--- |
| **FraudShield**<br>[Website](https://fraudshield-two-theta.vercel.app) · [Code](https://github.com/damodharg6/fraudshield) | Decides on a card payment while it happens: approve it, stop it or ask a person. It always says why.<br>Built with Java, Spring Boot, Kafka, Redis, PostgreSQL, PyTorch. |
| **GaugeWitness**<br>[Website](https://gaugewitness.vercel.app) · [Code](https://github.com/damodharg6/gaugewitness) | Points a camera at the real gauge in a plant, so a hacked control screen cannot hide the true pressure.<br>Built with a vision transformer, PyTorch, OpenCV, RAG, FastAPI. |
| **Policy RAG Assistant**<br>[Website](https://policy-rag-assistant-topaz.vercel.app) · [Code](https://github.com/damodharg6/policy-rag-assistant) | Answers questions about Reserve Bank of India rules and shows the exact page for every sentence.<br>Built with Python, FastAPI, PostgreSQL, Ollama, React. |

## My ledger

In double-entry bookkeeping, nothing counts until both sides agree. I keep my projects the same way: every claim has its proof beside it.

| Claim | Proof |
| :--- | :--- |
| **[FraudShield](https://github.com/damodharg6/fraudshield)** finds the fraud and leaves honest customers alone. | It found 95.0% of the fraud and stopped 0.64 of every 1,000 honest payments, on 269,100 simulated payments it had never seen. [See the results](https://github.com/damodharg6/fraudshield#results) |
| **FraudShield** does not lose a payment when a part of it dies. | The model, the decision service, Redis and Kafka were killed while payments kept coming. All 24,008 accepted payments got their decision. [See the method](https://github.com/damodharg6/fraudshield/blob/main/docs/results.md) |
| **[GaugeWitness](https://github.com/damodharg6/gaugewitness)** notices when a control screen lies. | It found 252 of 252 simulated lies, half of them within 5 seconds. [See the table](https://github.com/damodharg6/gaugewitness#how-well-it-works) |
| **[Policy RAG Assistant](https://github.com/damodharg6/policy-rag-assistant)** shows no sentence without a real source. | Code checks every sentence before you see it. The fact and the page were both right for 22 of 26 test questions. [Read every answer, also the wrong ones](https://github.com/damodharg6/policy-rag-assistant/blob/main/docs/answers-dev.md) |
| **[PayLedger](https://github.com/damodharg6/payledger)** charges a customer only once, even if the same payment is sent 50 times at the same moment. | One payment, one bank charge and one ledger entry. [See the tests](https://github.com/damodharg6/payledger#measured-not-claimed) |
| **PayLedger** does not lose money when the bank fails. | 1,000 test payments with failures and timeouts switched on. All 116 failed debits were returned, and the books balanced. [See the results](https://github.com/damodharg6/payledger#measured-not-claimed) |
| **[OpsPilot](https://github.com/damodharg6/opspilot)** finds out why a service broke. | Correct cause in 4 out of 4 staged incidents. [Watch the replays](https://opspilot-showcase.netlify.app) |
| **OpsPilot** does not make up evidence. | Its own check removed 3 statements it could not prove. [See the evaluation](https://github.com/damodharg6/opspilot#evaluation) |
| **[VisionPilot](https://github.com/damodharg6/VisionPilot-AI-Driver-Monitoring-Emergency-ADAS-System)** pulls the car over when the driver falls asleep. | Screenshots of an alert driver and of the emergency stop. [See them](https://github.com/damodharg6/VisionPilot-AI-Driver-Monitoring-Emergency-ADAS-System#-system-in-action) |

**Still open**

- FraudShield has only seen simulated payments. Real thieves change what they do, so real fraud is harder to find.
- GaugeWitness has never run in a real plant. Its camera pictures are drawn from real sensor recordings, and when a real attack hides behind the lie it names the liar in only 39 of 84 cases.
- Policy RAG Assistant can cite the right page and still get the fact wrong. Its test questions were drafted with an AI tool and used to improve it, so new questions are next. The browser version uses practice documents.
- PayLedger uses a simulated bank and moves no real money.
- OpsPilot has run live on 4 of its 8 test scenarios so far.
- VisionPilot drives a simulated car, not a real one.

## Also on the shelf

- [ATS Resume Scorer](https://github.com/damodharg6/ATS-Resume-Scorer) scores a resume against a job description and suggests what to improve.
- [SnapClass](https://github.com/damodharg6/SnapClass-AI-Powered-Attendance-System) takes class attendance by face and voice.
- [Neural Style Transfer](https://github.com/damodharg6/AI-Neural-Style-Transfer) repaints a photo in the style of another picture.
