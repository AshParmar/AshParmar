<div align="center">

# Ashiish Parmar
### Multimodal Medical AI Researcher · AI Systems Engineer · Co-Founder @ Cynaura

*B.Tech in Artificial Intelligence & Data Science (2023–2027), New Delhi · GATE DA 2026 Qualified*  
<sub>Academic publications appear under my legal name <strong>Ashish Kumar</strong></sub>

<br />

[![Portfolio](https://img.shields.io/badge/Portfolio-ashparmar.github.io-0f4c5c?style=for-the-badge&logo=githubpages&logoColor=white)](https://ashparmar.github.io)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Ashish_Kumar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=S42mSVsAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0195--7033-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-0195-7033)
[![Email](https://img.shields.io/badge/Email-ashiishparmar.devs%40gmail.com-1e293b?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ashiishparmar.devs@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ashparmarr-1e293b?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashparmarr/)
[![Springer](https://img.shields.io/badge/Springer-Published%20Paper-13633c?style=for-the-badge&logo=springer&logoColor=white)](https://link.springer.com/chapter/10.1007/978-3-032-30008-9_36)
[![Synaura Demo](https://img.shields.io/badge/Synaura-Live%20Demo-0f4c5c?style=for-the-badge&logo=vercel&logoColor=white)](https://synaura.vercel.app/)

</div>

---

> [!NOTE]
> **Open to Collaboration (Starting Mid-January 2027):** Looking for **Research Internships / RA roles** (on-site/hybrid in Delhi-NCR or remote) in **Multimodal Medical AI, Medical Imaging & Vision-Language Grounding, Clinical NLP / Medical RAG, and Uncertainty-Aware Clinical Decision Support**.

---

## Research Direction

I work at the intersection of **medical imaging, clinical language models, and uncertainty modeling** — building healthcare AI systems that stay **evidence-grounded**, **spatially aligned**, and **calibrated under ambiguity** rather than acting as overconfident black boxes.

```mermaid
flowchart LR
    A["Medical Imaging & Vision<br/>(Radiographs · Grad-CAM · ResNet/DenseNet)"] --> D["Trustworthy Multimodal<br/>Clinical AI"]
    B["Clinical & Multilingual NLP<br/>(Hybrid BM25+FAISS · Dual-Path RAG · Indic Transformers)"] --> D
    C["Uncertainty Modeling<br/>(Type-2 Fuzzy Intervals · Neutrosophic T/I/F Heads)"] --> D
    D --> E["Grounded Clinical Reports<br/>& Reliable Decision Support"]
```

---

## Publications & Research Manuscripts

<table>
  <thead>
    <tr>
      <th align="left">Work</th>
      <th align="left">Status</th>
      <th align="left">Core Contribution &amp; Results</th>
      <th align="left">Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Synaura</strong><br /><sub><em>First Author</em> · w/ S. Vij, O. Castillo</sub></td>
      <td><code>Accepted · In Press</code><br /><sub>J. Multiple-Valued Logic &amp; Soft Computing</sub></td>
      <td>Multi-stage radiology RAG2 framework combining Grad-CAM spatial grounding, Type-2 Fuzzy confidence intervals, BM25+FAISS hybrid search, and Dual-Path Evidence Retrieval (DER) on MIMIC-CXR. Mitigates the <em>Vanilla RAG Penalty</em>:<br /><strong>CheXbert-F1:</strong> <code>0.406 → 0.521</code> &nbsp;|&nbsp; <strong>Region-F1:</strong> <code>0.460 → 0.720</code> &nbsp;|&nbsp; <strong>MeanSim@1:</strong> <code>0.915 → 0.969</code></td>
      <td><a href="https://github.com/AshParmar/Synaura">Code</a><br /><a href="https://synaura.vercel.app/">Demo</a></td>
    </tr>
    <tr>
      <td><strong>IndiMarathi</strong><br /><sub><em>Co-Author</em> · w/ S. Vij, Jatin, P. Pathak</sub></td>
      <td><code>Published · Springer</code><br /><sub>Springer Nature LNNS (ICICC)</sub></td>
      <td>Systematic benchmark of classical ML, deep learning, and Indic/multilingual transformers (MuRIL, Marathi-BERT, Marathi-ALBERT, XLM-R, mBERT) with soft-voting ensembling on L3Cube MahaSent-MD:<br /><strong>Accuracy:</strong> <code>90.8%</code> with open translated dataset &amp; code</td>
      <td><a href="https://link.springer.com/chapter/10.1007/978-3-032-30008-9_36">Springer DOI</a><br /><a href="https://github.com/AshParmar/IndiMarathi">Code</a></td>
    </tr>
    <tr>
      <td><strong>Knee OA Uncertainty Heads</strong><br /><sub><em>Co-Author</em> · w/ S. Vij, O. Castillo et al.</sub></td>
      <td><code>Manuscript in Prep</code><br /><sub>Controlled Decision-Head Ablation</sub></td>
      <td>Fixed-backbone (ResNet18) comparison of Linear, Takagi–Sugeno, Spherical Fuzzy, and Neutrosophic (T/I/F) heads on imbalanced OAI knee radiographs (5,778 train / 1,656 test; Grade-4 = 3%):<br /><strong>Grade-4 Recall:</strong> <code>64.7% → 88.2%</code> &nbsp;|&nbsp; <strong>Accuracy:</strong> <code>59.06% → 62.20%</code> <em>(T–S &amp; Spherical collapse to 0%)</em></td>
      <td><a href="https://github.com/AshParmar/Knee_schy">Code</a></td>
    </tr>
  </tbody>
</table>

---

## Shipped Products & Engineering Systems

<table>
  <thead>
    <tr>
      <th align="left">System</th>
      <th align="left">Role &amp; Recognition</th>
      <th align="left">Overview</th>
      <th align="left">Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Cynaura Whispers</strong></td>
      <td>Sole Builder · Co-Founder</td>
      <td>Real-time AI chat translator &amp; contextual reply companion published live on the <strong>Microsoft Edge Add-ons Store</strong>.</td>
      <td><a href="https://microsoftedge.microsoft.com/addons/detail/cynaura-whispers-%E2%80%94-ai-cha/fagjdbfpeepjbfkkhojbncligdplnpbb?hl=en-US">Edge Store</a><br /><a href="https://c-whispers.pages.dev">Web</a></td>
    </tr>
    <tr>
      <td><strong>Cynaura Studio</strong></td>
      <td>Co-Founder · Tech Lead</td>
      <td>Local-first browser workspace offering privacy-preserving document, coding, and developer utilities without server uploads.</td>
      <td><a href="https://cynaura.site/">cynaura.site</a></td>
    </tr>
    <tr>
      <td><strong>Horizon</strong></td>
      <td><strong>Best Idea Award</strong><br /><sub>Composio × Chirality Lab, IIT Delhi</sub></td>
      <td>LangGraph + Composio agentic recruitment &amp; resume-screening pipeline with end-to-end automated candidate orchestration.</td>
      <td><a href="https://github.com/AshParmar/horizon">Code</a><br /><a href="https://horizon-seven-woad.vercel.app">Showcase</a></td>
    </tr>
    <tr>
      <td><strong>Emerald</strong></td>
      <td>Full-Stack Voice AI</td>
      <td>Turborepo monorepo combining FastAPI, SQLModel, and Gemini Live / Vertex AI WebSockets for real-time voice interviews &amp; evaluation reports.</td>
      <td><a href="https://github.com/AshParmar/emerald">Code</a></td>
    </tr>
  </tbody>
</table>

---

## Core Tech Stack

**Deep Learning & Multimodal ML**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**NLP, RAG & Evaluation**  
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-0F4C5C?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![BM25](https://img.shields.io/badge/BM25%20Hybrid%20RAG-1E293B?style=flat-square)
![LLM Eval](https://img.shields.io/badge/Automated%20LLM%20Eval-334155?style=flat-square)

**Systems, Backend & Infrastructure**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-334155?style=flat-square&logo=linux&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

---

<div align="center">
<sub>Reach out at <a href="mailto:ashiishparmar.devs@gmail.com">ashiishparmar.devs@gmail.com</a> · New Delhi, India</sub>
</div>
