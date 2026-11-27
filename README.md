<h1 align="center">Hi, I'm Aryaman 👋</h1>

<p align="center">
  <b>AI / ML engineer in the making.</b> I build systems that actually run end to end:<br>
  models evaluated honestly, agents that test software, and automation that works without me.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/B.Tech_CSE_(Data_Science)-BPIT,_GGSIPU-1f6feb?style=flat-square" />
  <img src="https://img.shields.io/badge/Class_of-2028-444?style=flat-square" />
  <img src="https://img.shields.io/badge/Open_to-AI%2FML_internships-2ea043?style=flat-square" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aryaman-parashar-btech/"><img src="https://img.shields.io/badge/LinkedIn-Aryaman_Parashar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:parashararyaman18@gmail.com"><img src="https://img.shields.io/badge/Email-parashararyaman18%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
</p>

---

## 🚀 What I'm working on

I'm a third-year student who likes taking an idea all the way to something running in production: data, model, evaluation, deployment, and the boring reliability work in between. Recently I spent two months at **DAStek Softwares** (Jun to Jul 2026) building an AI test-automation agent.

## ⭐ Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🫀 [ECG Arrhythmia Detection](https://github.com/AadiP9/ecg-arrhythmia-cnn)
A PyTorch 1D CNN that classifies heartbeats from the MIT-BIH database, **evaluated only on patients it has never seen**.

- Patient-level (inter-patient) split, so the model can't just memorise individuals
- Waveform + RR-interval timing features lifted **ROC AUC from 0.887 to 0.974** on 22 unseen test patients
- Decision threshold tuned on validation patients, never on the test set
- Reports limitations openly (single lead, single split)

`PyTorch` `NumPy` `scikit-learn` `Signal processing`

</td>
<td width="50%" valign="top">

### 🧪 [AI Test Agent](https://github.com/AadiP9/psychictells-ai-test-agent)
An agent that **crawls a web app, has Gemini write executable test cases from the live DOM, runs them in a real browser** and produces an HTML report.

- Typed step schema, so LLM output runs directly with no code generation
- Self-healing selectors and resilient clicks (new tabs, fallback events)
- Site profiles in JSON, so pointing it at a new site needs no Python edits
- Built during my internship at DAStek; runs in GitHub Actions

`Python` `Playwright` `Gemini API` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎬 [MysteryStudio](https://github.com/AadiP9/MysteryStudio)
A **fully automated video studio on free tools**. Researches real cases from Wikipedia, writes and fact-checks scripts, narrates, renders and publishes Shorts on a schedule, replies to comments and emails me on errors.

- Writer → deterministic fact-check → critic → editor loop, with every claim tied to a source quote
- Custom OpenCV/FFmpeg renderer, synthesized score, word-highlight captions, automatic QC
- Real Wikimedia photos plus FLUX AI images matched to each scene
- Runs unattended on GitHub Actions, with quota, outage and retry handling

`Python` `Gemini` `FFmpeg` `OpenCV` `YouTube API` `Meta Graph API`

</td>
<td width="50%" valign="top">

### 🗣️ [DevPulse](https://github.com/AadiP9/Devpulse)
A self-hosted **MCP server that lets you ask Alexa+ about your CI**: "Who broke main?" and get a spoken answer in seconds.

- Five tools over GitHub Actions, PRs and test results
- `trace_breakage` finds the green-to-red transition, lists the commits between, and asks an LLM for the likely culprit
- FastAPI + Streamable HTTP MCP, AWS Bedrock, Dockerised

`Python` `FastAPI` `MCP` `AWS Bedrock` `Docker`

</td>
</tr>
</table>

## 🧰 Tech I work with

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS_Bedrock-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini_API-4285F4?style=flat-square&logo=googlegemini&logoColor=white" />
</p>

**Machine learning:** CNNs, time-series / signal data, leakage-aware evaluation, threshold selection
**LLM engineering:** structured output, fact-checking loops, MCP servers, agents and tool use
**Automation:** CI/CD pipelines, scheduled jobs, API integrations, error alerting
**Web / backend:** React, Next.js, REST APIs; deployed on Render and Vercel

## 🎯 What I care about

- **Honest evaluation.** A number only means something if the test is fair (see the ECG project).
- **Reliability.** Things should fail loudly, retry sensibly and recover on their own.
- **Shipping.** Every project above runs from a clean checkout and has a README that says how.

## 📫 Let's talk

I'm looking for **AI/ML internships and projects** where I can build and own real systems.
Reach me on [LinkedIn](https://www.linkedin.com/in/aryaman-parashar-btech/) or at parashararyaman18@gmail.com.
