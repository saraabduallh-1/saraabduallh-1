# Hi, I'm Sarah Moubrad

I'm an AI engineer in Riyadh working on Arabic NLP. I like taking a problem all the way from the research question to something people actually use, which means building the data, training and testing the models, and getting the result into real products.

Right now I'm doing my COOP training at the **King Salman Global Academy for Arabic Language**, where I build Arabic AI systems. I'm also working on research on Arabic prompting for AI-generated UI with **Dr. Wajdi Al-Jadaani, AI Director at SDAIA**. I'm looking for roles as an **AI Engineer**, **NLP Engineer**, **Applied AI Researcher**, or **Forward Deployed Engineer**.

---

## COOP training at the King Salman Global Academy for Arabic Language

### KASS (خصّص): Arabic terminology layer (in production)
Writers often use general or foreign words where a standard specialized term already exists. KASS finds these words and suggests the right term.

- I built it on my own, from collecting the data to deploying it. It's now used in production at the Academy.
- It covers 22 specialized glossaries with 40,102 terms. I used an LLM drafting and review pipeline to expand them to 87,784 variant forms.
- It reaches 93.8% recall and 86.5% precision.
- I first tried using an LLM as a judge, but it was only 66% accurate, so I dropped it and built a matcher that doesn't need a model at runtime. It uses about 200 MB and handles a sentence in milliseconds.

*Python, EmbeddingGemma, semantic search, REST API, Docker*

### BLG (بلّغ): reporting platform (in production)
The Academy's Arabic platforms needed one place where users could report bugs and send suggestions.

- I built the platform with an AI chatbot for submitting reports, automatic GitHub issues for the engineering team, GitHub sign-in, and an admin panel.
- I also added an MCP server, so AI agents can submit and follow up on reports directly.

*MCP, GitHub API, OAuth*

### Saudi dialect to Standard Arabic (in progress)
This project converts Saudi dialect words in a sentence into Modern Standard Arabic.

- I compared 13 systems, including LLMs with few-shot examples and fine-tuned seq2seq models.
- I fine-tuned ALLaM-7B with QLoRA. It reached 46.9% exact match, compared with 42.3% for Gemma 3 27B, and the difference is statistically significant (p = 0.024).
- I trained a MARBERTv2 model that detects dialect words with 89% F1.
- The system only applies a change automatically when it's confident. That covers 40% of words with 90.3% precision, and the rest are sent to a person to review.
- Along the way I found 249 duplicates leaking into the test set, so I fixed the split and redid the evaluation.
- The next step is adding it to the Academy's Arabic editor.

*ALLaM, QLoRA, MARBERTv2, Gemma, Qwen, PyTorch, Hugging Face*

---

## Other projects

**[Haseen (حصين): Arabic phishing detection](https://github.com/saraabduallh-1/Arabic_Phishing_Detection.GP)**
My graduation project, built with a team of three. I was responsible for the dataset and built it from scratch: 11,543 Arabic emails and SMS messages. After removing duplicates shared between the training and test data, our fine-tuned AraBERT model reached 96.8% accuracy on 871 unseen messages, compared with 91.5% for a TF-IDF + SVM baseline. Combining the two models worked best, at 97.4% accuracy.

**Daleel (دليل): multi-agent training platform**
A finalist project at the agentX Hackathon. It turns long Arabic operating manuals into short lessons for each job role, with AI-generated video and voice.

**Yusra (يسرى): iOS accessibility app**
Built at the Apple Developer Academy. It helps people with mobility disabilities check whether a place is accessible before they go, using image analysis with Core ML.

**[Branded card generator](https://github.com/saraabduallh-1/greeting-link): freelance work**
A tool I customized and delivered to several companies for greeting cards, business cards, and email signatures. Each one was deployed on Vercel for the company's employees to use.

---

## Skills

- **AI and NLP:** fine-tuning (QLoRA), LLM evaluation, few-shot retrieval, embeddings and semantic search, multi-agent systems
- **Models:** ALLaM, Gemma, Qwen, AraBERT, MARBERTv2
- **Engineering:** Python, SQL, REST APIs, MCP, Docker, Git, Swift, React Native, JavaScript
- **Data:** building datasets, cleaning and validating data, designing evaluations, statistical testing

## Certifications

- [NVIDIA-Certified Associate: Accelerated Data Science](https://credential.nvidia.com/498cd464-ca8a-494b-a94b-ec3809c8e680), NVIDIA (Dec 2026, valid until 2028)
- [Fundamentals of Accelerated Computing with CUDA Python](https://learn.nvidia.com/certificates?id=4NyJB2WqQEuxSrzUSBEKww), NVIDIA (2026)
- [Cloud Computing Engineer](certificates/alibaba-cloud-computing-engineer.png), Alibaba Cloud × Tuwaiq Academy (valid until 2027)
- [From Zero to Shipped: AI Skills for Software Development](https://extendacademy.sa/certificates/4b9dff12-48f7-4747-bed5-b75834fa66b4), Extend Academy, 21 hours (2026)
- [AI in UX/UI Design Bootcamp](https://tuwaiq.edu.sa/validate/POp46aE), Tuwaiq Academy, 100 hours (2026)
- [Cloud Computing & AI Program](https://tuwaiq.edu.sa/validate/dvEGpkm), Tuwaiq Academy, 30 hours (2025)
- [Apple Foundation Program](certificates/apple-foundation-program.png), Apple Developer Academy × Tuwaiq Academy (2025)

---

You can reach me on [LinkedIn](https://linkedin.com/in/sarah-moubrad) or at saraabdulh7@gmail.com.
