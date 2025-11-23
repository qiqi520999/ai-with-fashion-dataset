# Ai-with-fashion-dataset
# 👗 Fashion Product Search Chatbot

An AI-powered conversational chatbot that helps users find fashion products through natural language queries using CLIP embeddings and RAG (Retrieval-Augmented Generation).

![Python](https://img.shields.io/badge/python-3.9+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

## 🌟 Features

- 🔍 **Semantic Search**: Text-to-image search using CLIP embeddings
- 💬 **Conversational AI**: Natural language interaction with RAG
- 🎨 **Visual Discovery**: Find products by describing what you want
- 🏷️ **Smart Filtering**: Category, price, and style filters
- ⚡ **Fast Retrieval**: Vector similarity search with ChromaDB/Pinecone
- 🖼️ **Beautiful UI**: Modern Gradio interface

## 📊 Dataset

**Fashion Product Images Dataset** (44,000+ products)
- Source: [Kaggle](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-dataset)
- Size: ~15GB
- Products: 44,424 fashion items
- Categories: Apparel, Footwear, Accessories
- License: MIT

## 🚀 Quick Start (Google Colab)

**No local setup required! Run entirely in Google Colab:**

### 1. Open in Colab
Click the badges below to open notebooks directly in Google Colab:

- [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/fashion-chatbot-rag/blob/main/notebooks/01_download_data.ipynb) **Download Dataset**
- [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/fashion-chatbot-rag/blob/main/notebooks/02_create_sample.ipynb) **Create Sample**
- [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/fashion-chatbot-rag/blob/main/notebooks/03_generate_embeddings.ipynb) **Generate Embeddings**
- [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/fashion-chatbot-rag/blob/main/notebooks/04_build_chatbot.ipynb) **Build Chatbot**

### 2. Setup Kaggle API
- Get API token: [Kaggle Settings](https://www.kaggle.com/settings)
- Upload `kaggle.json` when prompted in notebook

### 3. Run Notebooks
Run notebooks in order (01 → 02 → 03 → 04)

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **AI Model** | OpenAI CLIP (ViT-B/32) |
| **Embeddings** | Sentence Transformers |
| **Vector DB** | ChromaDB / Pinecone |
| **LLM** | GPT-4 / Claude |
| **Backend** | Python, FastAPI |
| **Frontend** | Gradio |
| **Deployment** | Hugging Face Spaces |

## 📖 How It Works

```
User Query: "black evening dress under $100"
    ↓
1. CLIP encodes text query → embedding vector
    ↓
2. Search vector database for similar images
    ↓
3. Retrieve top matching products (with filters)
    ↓
4. RAG system generates conversational response
    ↓
5. Display: Images + Natural language description
```

## 🎯 Project Structure

```
fashion-chatbot-rag/
├── notebooks/           # Google Colab notebooks
│   ├── 01_download_data.ipynb
│   ├── 02_create_sample.ipynb
│   ├── 03_generate_embeddings.ipynb
│   └── 04_build_chatbot.ipynb
├── src/                 # Source code
│   ├── data_processor.py
│   ├── clip_embeddings.py
│   ├── vector_db.py
│   └── rag_pipeline.py
├── app/                 # Gradio application
│   └── gradio_app.py
├── config/              # Configuration files
└── requirements.txt
```

## 💻 Local Setup (Optional)

If you want to run locally:

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/fashion-chatbot-rag.git
cd fashion-chatbot-rag

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup Kaggle credentials
mkdir ~/.kaggle
cp kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json

# Run Gradio app
python app/gradio_app.py
```

## 🌐 Demo

Try the live demo: [Coming Soon]

## 📸 Screenshots

[Add screenshots of your Gradio interface here]

## 🔬 Technical Details

### Vector Search
- **Model**: CLIP ViT-B/32 (512-dimensional embeddings)
- **Similarity**: Cosine similarity
- **Indexing**: HNSW algorithm
- **Search Speed**: <100ms for 44K products

### RAG Pipeline
1. **Retrieval**: Vector similarity search
2. **Context**: Product metadata (name, price, category)
3. **Generation**: LLM produces natural response
4. **Citations**: Links results to specific products

## 🚧 Roadmap

- [x] Basic text-to-image search
- [x] RAG conversational interface
- [x] Category and price filters
- [ ] Image-to-image search
- [ ] Outfit recommendations
- [ ] User preference learning
- [ ] Multi-language support

## 🤝 Contributing

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file.

## 🙏 Acknowledgments

- Dataset: [Fashion Product Images](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-dataset)
- CLIP Model: [OpenAI](https://github.com/openai/CLIP)
- Gradio: [Gradio](https://gradio.app)

## 📧 Contact

Your Name - [@your_twitter](https://twitter.com/your_twitter)

Project Link: [https://github.com/YOUR_USERNAME/fashion-chatbot-rag](https://github.com/YOUR_USERNAME/fashion-chatbot-rag)

---

⭐ Star this repo if you find it helpful!
