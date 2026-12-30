<div align="center">

# Nikhil Sai Madala

### Computer Science Undergraduate | Full-Stack Development • AI/ML • Software Engineering • Cybersecurity • Systems Security

Building practical software systems across full-stack engineering, applied machine learning, climate data, and security.

[![GitHub](https://img.shields.io/badge/GitHub-NIKHCODE-181717?style=for-the-badge&logo=github)](https://github.com/NIKHCODE)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/nikhil-sai-madala-29bba3281/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:madalanikhilsai@gmail.com)

</div>

---

## About Me

- 🎓 B.Tech Computer Science student at **PES University**.
- 💻 Interested in full-stack development, applied AI/ML, software engineering, cybersecurity, and systems security.
- 🔬 Research experience in an AI-assisted childhood trauma screening project using speech and language technologies.
- 🌱 Interested in applying data science and software engineering to climate and sustainability challenges.
- 🤝 Open to software engineering and AI/ML internships, research opportunities, and technical collaborations.

## Technical Skills

| Category | Technologies |
|---|---|
| Programming Languages | Python, C, JavaScript, TypeScript, SQL |
| Frontend | React, Next.js, HTML, CSS, Tailwind CSS |
| Backend & APIs | FastAPI, Node.js, Express.js, REST APIs |
| AI / Machine Learning | PyTorch, scikit-learn, XGBoost, NLP, BERT, Whisper, Vision Transformers, CNNs, SHAP |
| Data Processing | pandas, NumPy, SciPy, OpenCV, pdfplumber, python-docx |
| Databases & Graphs | MySQL, SQLite, MongoDB, Redis, NetworkX |
| Security & Networking | Applied Cryptography, TLS 1.3, OpenSSL, Post-Quantum Cryptography, Ed25519, OpenFlow, SDN, Linux networking |
| Tools & Platforms | Git, GitHub, Docker, Docker Compose, Mininet, Open vSwitch, POX, Google Colab, Streamlit, Gradio, Pytest, Jira |

## Projects

### Full-Stack Development

#### Capstone Team Management Portal
A full-stack academic coordination application designed to manage capstone team registration, student membership, mentor assignment, and coordinator oversight at PES University. Students can register and form teams, while the coordinator can review registrations, manage membership, assign mentors, and monitor completion status. The application supports incomplete and complete registrations, enforces the rule that a student can belong to only one team, and provides dashboards for registration and department-level summaries. MySQL is the primary relational data store, while Redis caches frequently accessed team information with expiry and invalidation logic. The application also issues application-specific registration certificates by hashing canonical registration data with SHA-256 and signing the digest using Ed25519, enabling later integrity verification. The project aims to reduce manual coordination while adding auditable verification to important registration records. **Tech stack:** Next.js, React, TypeScript, Node.js API routes, MySQL 8.0, Redis 7, Tailwind CSS, bcryptjs, Node.js Crypto, SHA-256, Ed25519, and Docker.

[Repository: Capstone Team Management Portal](https://github.com/NIKHCODE/capstone-team-management-portal)

### AI / Machine Learning

#### AION — AI Intelligence Observatory
AION is an AI-assisted intelligence investigation platform that converts natural-language research questions and unstructured web information into structured, evidence-backed reports and knowledge graphs. Its pipeline discovers sources through Tavily, processes retrieved content, and uses Google Gemini to extract entities, descriptions, and relationships. An entity-resolution stage consolidates duplicate or equivalent references before NetworkX constructs a graph of the entities and their connections. Source titles, URLs, and supporting evidence are retained so findings can be traced back to the material used in the investigation. A report-generation service organizes the results into summaries, key findings, entities, relationships, and source references. SQLite persists investigations, graph data, and generated reports so users can retrieve previous work through investigation history. **Tech stack:** Python, FastAPI, Pydantic, Google Gemini API, Tavily, NetworkX, SQLite, Next.js, React, TypeScript, Tailwind CSS, React Flow, Pytest, and HTTPX.

[Repository: AION — AI Intelligence Observatory](https://github.com/NIKHCODE/AION-AI-Intelligence-Observatory)

#### Pathology AI — Histopathology Image Classification
A computer-vision project that applies deep learning to classify histopathology image patches and identify patterns associated with cancerous tissue. The model uses transfer learning with the ViT-Small/16 Vision Transformer architecture, implemented in PyTorch with the timm library. The training and evaluation workflow combines PCam, BreakHis, and Camelyon16 image patches, with dedicated preprocessing and dataset-merging scripts. Grad-CAM heatmaps visualize image regions that contribute to model predictions, helping users inspect model attention rather than relying only on a predicted label. A Gradio interface supports image uploads, batch analysis, patient and slide identifiers, analysis history, and downloadable PDF reports. The repository reports 99% accuracy and 0.9993 AUC-ROC for its evaluation setup; these are repository-reported metrics and should be interpreted in the context of its dataset split and evaluation methodology. **Tech stack:** Python, PyTorch, timm, ViT-Small/16, OpenCV, Grad-CAM, Gradio, scikit-learn, and ReportLab.

[Repository: Pathology AI](https://github.com/NIKHCODE/pathology-ai)

#### Image Super-Resolution using CNNs
An image-restoration project that investigates how convolutional neural networks can reconstruct high-resolution images from low-resolution inputs. We implemented a Super-Resolution Convolutional Neural Network (SRCNN) in PyTorch and trained it using paired low- and high-resolution image data, including DIV2K. The workflow includes image preparation, model training, validation, and comparison against a conventional bilinear interpolation baseline. Peak Signal-to-Noise Ratio (PSNR) is used to quantify reconstruction quality against the reference high-resolution images. In the reported final test evaluation, SRCNN achieved an average PSNR of 25.147 dB, compared with 25.527 dB for bilinear interpolation, providing a baseline for further architecture and training improvements. Training was carried out in Google Colab using GPU acceleration on an NVIDIA Tesla T4. **Tech stack:** Python, PyTorch, CNNs, SRCNN, NumPy, image processing, Google Colab, and NVIDIA Tesla T4 GPU.

#### Climate Signal Lab
Climate Signal Lab is a data-science project that investigates long-term climate and environmental patterns using public datasets, statistical methods, and machine-learning models. The analysis includes roughly 145 years of NASA GISS global temperature observations, CO₂ emissions data from Our World in Data, and renewable-energy capacity data from IRENA. Time-series analysis uses rolling statistics and PELT change-point detection to study trend shifts, while exponential and logistic growth models explore solar-capacity adoption. Random Forest models and SHAP analysis examine factors associated with national CO₂ emissions and species extinction risk, with an Isolation Forest used to identify anomalous ecological profiles. A separate LSTM forecasting experiment explores temperature trajectories under alternative scenarios, while a CNN trained on EuroSAT satellite image patches studies forest-cover classification for deforestation monitoring. Interactive visualizations accompany the analyses to make data, model behavior, and limitations easier to inspect. **Tech stack and methods:** Python, Plotly, PELT change-point detection, exponential and logistic growth models, Random Forest, SHAP, Isolation Forest, LSTM, CNNs, PyTorch, NASA GISS, Our World in Data, IRENA, IUCN Red List, and EuroSAT.

[Repository: Climate Signal Lab](https://github.com/NIKHCODE/climate-signal-lab) · [Project site](https://nikhcode.github.io/climate-signal-lab/)

### Software Engineering

#### Digital Campus Library Reservation Gateway
A software-engineering project that models a campus library system for students and the head librarian, covering catalogue search, reservation requests, FIFO waiting queues, loans and returns, notifications, and fine tracking. The work begins with requirements engineering: identifying system actors, defining functional and non-functional requirements, writing use-case flows, and producing UML use-case diagrams. A layered architecture was designed to separate the presentation, application, and data responsibilities, with components for catalogue search, reservations, notifications, loan management, and fines. Jira Kanban and Scrum boards were used to organize and track project work. The associated lab work also covers static code analysis with Pylint and Bandit, automated testing with pytest, line and branch coverage, and property-based fuzz testing with Hypothesis. The project demonstrates the software lifecycle from requirements and architecture through quality analysis and systematic testing, rather than claiming that every designed library feature is already deployed as a production application. **Tech stack and tools:** Python, UML, Draw.io, Jira, Pylint, Bandit, Pytest, Coverage.py, Hypothesis, Git, and GitHub.

[Repository: Digital Campus Library Reservation Gateway](https://github.com/NIKHCODE/MyProject_Campus-Library-Reservation)

#### Willows Health Pilot — Digital MRV Pipeline
An industry internship project developed during work with **Cleteco Energies Limited**, focused on a digital Measurement, Reporting and Verification (dMRV) workflow. The pipeline processes PDF and Word documents and extracts relevant information into structured data for downstream analysis. Python modules coordinate document ingestion, extraction, transformation, and validation, while pandas supports tabular data processing and SciPy supports analytical operations. pdfplumber and python-docx handle the source documents, and Streamlit provides an interactive interface for the pilot workflow. The project applies software and data-engineering practices to improve the organization and usability of information used in climate and sustainability reporting. **Tech stack:** Python, pandas, pdfplumber, python-docx, SciPy, and Streamlit.

Repository link to be added after confirming public repository access.

### Cybersecurity

#### SDN Host Discovery Service
A Software-Defined Networking project that automatically discovers and tracks hosts connected to a programmable network. A custom POX controller module listens for OpenFlow `packet_in` events triggered when a switch receives traffic without a matching flow rule. It extracts host information such as MAC address, IP address, switch datapath ID, and ingress port, then maintains a live host database and detects host movement between ports. The controller reactively installs match-action forwarding rules so that subsequent traffic can be forwarded directly by the switch. The project is demonstrated using a Mininet topology and Open vSwitch, with connectivity, flow-table, packet-capture, and port-statistics checks. It provides a practical foundation for network visibility and monitoring, which are useful building blocks for security-oriented network administration. **Tech stack:** Python, POX Controller, OpenFlow 1.0, Mininet, Open vSwitch, Linux, tcpdump, and `ovs-ofctl`.

[Repository: Host Discovery SDN](https://github.com/NIKHCODE/Host-Discovery-SDN)

### Systems Security

#### Post-Quantum Cryptography Migration Readiness Toolkit
A systems-security toolkit that investigates the practical performance and migration implications of transitioning TLS infrastructure toward post-quantum cryptography. Its testbed compares classical, hybrid, and post-quantum TLS 1.3 configurations by measuring handshake time, transmitted bytes, and packet-loss exposure under emulated network conditions. Docker-based test environments and Linux traffic emulation with `tc netem` support repeatable tests across different network profiles. A TLS endpoint scanner probes authorized targets and exports a CycloneDX 1.6 Cryptographic Bill of Materials (CBOM), while a migration-reporting component uses measured overheads and configurable data-lifetime assumptions to help prioritize systems. The toolkit examines configurations including X25519, X25519MLKEM768, ECDSA, and ML-DSA-65, highlighting operational trade-offs such as larger certificates and additional handshake data. The project is an early-stage student toolkit: its measurements are preliminary, its samples are limited, and its README documents important modelling and measurement constraints. **Tech stack:** Python, OpenSSL 3.5, TLS 1.3, Docker, Docker Compose, Linux, `tc netem`, pandas, Wireshark/tshark, CycloneDX CBOM, ML-KEM, and ML-DSA.

[Repository: PQC Migration Readiness Toolkit](https://github.com/NIKHCODE/pqc-migration-toolkit)

## Research & Experience

- **Cleteco Energies Limited — Internship:** Contributed to the Willows Health Pilot digital MRV document and data-processing workflow.
- **SafeSpeak — Research Internship:** Worked on an AI-assisted childhood trauma screening project combining speech transcription with language-based analysis using OpenAI Whisper and BERT.
- **PES MUN Society — Editor-in-Chief:** Lead editorial responsibilities, article development, and content publishing.

## Areas of Interest

- Applied AI, machine learning, and computer vision
- Full-stack application development and software architecture
- Software quality, testing, and maintainable system design
- Cybersecurity, cryptography, and post-quantum migration
- Systems security and software-defined networking
- Data engineering and climate technology

## GitHub Activity

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=NIKHCODE&show_icons=true&hide_border=true&rank_icon=github)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=NIKHCODE&layout=compact&hide_border=true)

![GitHub Streak](https://streak-stats.demolab.com?user=NIKHCODE&hide_border=true)

</div>

---

<div align="center">

Thanks for visiting my profile. Feel free to explore my work or reach out to discuss internships, research, and collaborations.

</div>
