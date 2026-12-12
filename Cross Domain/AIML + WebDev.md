# Beyond the Keywords

**Domains:** AI/ML × Web Development  
**Difficulty:** Medium–Hard

Develop a web application that uses machine learning to understand information beyond simple keyword matching.

> Choose **either Option A or Option B**. Completing both is not compulsory.

## Option A — The Bias Lens

Different news sources may describe the same event using different language, emphasis and perspectives. Build a web application that compares news articles and uses NLP to help readers identify these differences, without deciding which source is objectively right.

### Minimum Requirements

- Allow users to submit at least two articles covering the same event, using pasted text or URLs.
- Analyse sentiment and highlight potentially subjective or emotionally charged language.
- Use text similarity or sentence embeddings to identify shared information and differences in coverage.
- Present the articles side by side with interactive highlights, summaries and visualisations.
- Demonstrate the system on multiple events and explain the limitations of its analysis. Sentiment scores alone must not be treated as proof of bias or factual accuracy.

### Bonus Features

- Automatic article discovery.
- Topic modelling and multilingual analysis.
- Headline comparison and analysis history.
- Evidence-linked comparison summaries.

### Resources and Inspiration

- [Ground News](https://ground.news/)
- [AllSides](https://www.allsides.com/)
- [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/)
- [Sentence Transformers](https://www.sbert.net/)
- [Scikit-learn](https://scikit-learn.org/)

## Option B — Beyond Pixels

Traditional image search relies heavily on keywords and tags. Build an intelligent stock image search engine that retrieves photographs based on the meaning of natural-language queries. For example, searching for “a peaceful rainy evening” should return relevant images even if those exact words are absent from their metadata.

### Minimum Requirements

- Create a searchable collection of at least 1,000 images using a suitable public dataset.
- Generate image and text embeddings using a model such as CLIP, and rank images by semantic similarity.
- Implement traditional keyword search as a baseline for comparison.
- Develop a functional web application with a search interface, ranked image gallery, previews and source or licence information.
- Allow new images to be indexed and compare semantic and keyword search results using test queries.
- Respect dataset terms and image licensing; do not scrape restricted stock libraries.

### Bonus Features

- Reverse image search and combined text and image queries.
- Hybrid search.
- Colour or composition filters.
- Similar-image recommendations and relevance feedback.

### Resources and Inspiration

**Image libraries and datasets:**

- [Unsplash Dataset](https://unsplash.com/data)
- [Flickr30k](https://huggingface.co/datasets/AminDehnavi/flickr30k)
- [MS COCO](https://cocodataset.org/)
- [Wikimedia Commons](https://commons.wikimedia.org/)
- [Openverse](https://openverse.org/)

**ML resources:**

- [CLIP](https://github.com/openai/CLIP)
- [FAISS](https://github.com/facebookresearch/faiss)

## General Guidelines

- Any suitable programming language, framework or ML model is allowed.
- Pre-trained models and AI-assisted development are permitted; training from scratch is not compulsory.
- The ML component must be demonstrable and not merely a chatbot API wrapper.
- Deploy the complete web application, including its ML functionality. Free-tier hosting is acceptable; paid hosting is not required.

## Submission

Submit a GitHub repository containing:

- Complete source code.
- Setup instructions.
- Model and dataset details.
- A publicly accessible, working URL of the deployed web application.

Evaluation will focus on ML implementation, quality of comparisons or search results, web functionality, usability, clarity and creativity.
