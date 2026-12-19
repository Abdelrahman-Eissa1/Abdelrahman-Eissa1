# Hi, I'm Abdelrahman Eissa

AI student at **JKU Linz** (BSc Artificial Intelligence, graduating 2027), based in Linz, Austria.
I work on LLM evaluation, machine learning and Android apps, and I'm looking for an **AI or software internship for 2027**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdelrahmaneissa)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:abdelrahmanabdelazeem.e@gmail.com)

---

## Projects

### [Linz Compass: keeping a student guide accurate with AI](https://github.com/Abdelrahman-Eissa1/linz-compass)
AI Lead (volunteer, since November 2026) for [linz-compass.at](https://www.linz-compass.at), an English-language guide for international students in Linz.
- Built a watcher that reads the guide's 62 pages, monitors about 150 official sources every two weeks, and sends the team one digest with the exact text to update.
- Two-layer change detection: a free text comparison first, an LLM API only for real changes. A rule-based check with no AI caught 4 out-of-date facts on the live site.
- Source code private; the write-up and architecture are in the linked repository.
- `Python` `GitHub Actions` `LLM APIs` `TypeScript` `Cloudflare Workers`

### [The newer, the better? LLM generations as recommenders](https://github.com/Abdelrahman-Eissa1/llm-recsys-generations)
Bachelor practical work at JKU (Institute of Computational Perception, 2026). A controlled study of six open LLMs (Qwen 2.5 / 3 / 3.5, Gemma 3 / 4, Llama 3.2) as zero-shot recommenders on the Amazon Reviews Electronics dataset.
- Measures accuracy (NDCG@10, HR@k), popularity bias, position bias, prompt sensitivity and run-to-run consistency, with paired significance tests.
- Qwen2.5 → Qwen3 raised NDCG@10 from 0.28 to 0.49. No LLM beat the Popularity and ItemKNN baselines overall, but newer LLMs found niche products far more often.
- `Python` `LangChain` `llama.cpp` `pandas` `SciPy`

### [PreBlock: block distracting apps before they are installed](https://github.com/Abdelrahman-Eissa1/PreBlock)
Android app in Kotlin, preparing for release on Google Play.
- Blocks chosen apps in the Play Store before installation, when they are opened, and on their websites (Accessibility Service, Device Admin API).
- Timed commitment locks, PIN and opt-in strict mode. Fully offline, with no internet permission.
- English, German and Arabic (right-to-left).
- `Kotlin` `Android SDK` `Accessibility Service`

### [Sound event detection for smart homes](https://github.com/Abdelrahman-Eissa1/Domestic-SED-Pipeline)
JKU course project in a team of two: detecting 15 domestic sound classes (doors, water, appliances...) with their onsets and offsets.
- Annotator agreement audit, label derivation, Random Forest vs MLP, and median filtering of predictions.
- Final macro F1 of 0.47, about 50% above the course baseline.
- `Python` `scikit-learn` `NumPy` `audio features`

### [Hateful meme detection from text](https://github.com/Abdelrahman-Eissa1/nlp-hateful-memes-text)
JKU NLP course project, done by two students. Classical NLP built step by step on the Hateful Memes texts.
- Preprocessing, tf-idf and BM25, PPMI and fastText vectors, a neural network in NumPy, and n-gram language models.
- `Python` `NumPy` `scikit-learn` `NLTK`

### Machine learning from scratch
NumPy implementations and experiments from my JKU machine learning courses:
- [Supervised](https://github.com/Abdelrahman-Eissa1/Machine-Learning-Supervised-Techniques): logistic regression, k-NN, Gaussian discriminant analysis, SVM kernels, decision trees, ensembles, bias-variance analysis.
- [Unsupervised](https://github.com/Abdelrahman-Eissa1/Machine-Learning-Unsupervised-Techniques): maximum likelihood, PCA and kernel PCA, ICA, factor analysis (EM), t-SNE from scratch.

---

## Skills

**Languages:** Python, Kotlin, Java, SQL, C++, basic JavaScript/TypeScript
**ML and data:** PyTorch, scikit-learn, NumPy, pandas, SciPy, Matplotlib, LLM evaluation, NLP
**Tools:** Git and GitHub, GitHub Actions, Linux, Docker (basic), Android Studio, Jupyter

**Languages spoken:** Arabic (native), English (fluent), German (B1)
