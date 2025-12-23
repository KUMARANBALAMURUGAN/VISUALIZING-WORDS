
## 🛠️ Modules Description

### Module 1 – Data Preparation
- Dataset: Flickr30k
- Caption cleaning and normalization
- Image–caption mapping
- Dataset subsampling for efficient computation

### Module 2 – Text Encoding
- CLIP tokenizer and transformer-based text encoder
- Semantic embedding generation
- Batched inference on GPU

### Module 3 – Cross-Modal Understanding
- CLIP image encoder
- Image embedding extraction
- Cosine similarity for text–image alignment validation

### Module 4 – Image Generation
- Pretrained Stable Diffusion pipeline
- Text-conditioned latent diffusion
- Mixed-precision GPU inference
- Performance optimizations (attention slicing, warm-up)

### Module 5 – Final System & Evaluation
- Interactive user prompt interface
- Reproducibility using random seeds
- Qualitative evaluation of generated images
- Output storage and result analysis

---

## ⚙️ Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Diffusers
- CLIP
- Stable Diffusion
- Kaggle GPU Environment

---

## 📈 Evaluation Strategy

As text-to-image generation lacks a standard accuracy metric, evaluation is performed qualitatively based on:
- Prompt adherence
- Semantic correctness
- Visual realism
- Diversity of outputs

---

## 🚧 Limitations

- High computational requirements
- Pretrained model used without fine-tuning
- No quantitative evaluation metrics
- Occasional visual artifacts

---

## 🔮 Future Improvements

- Lightweight fine-tuning using LoRA
- Domain-specific image generation
- Multilingual prompt support
- Deployment as a web application (Streamlit / FastAPI)

---

## 👤 Author

**KUMARAN**  
M.E 