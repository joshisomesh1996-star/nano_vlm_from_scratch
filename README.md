# 🧠 Nano-VLM  
*A Minimal Vision–Language Model*

---

## ✨ Overview

Nano-VLM is a lightweight **Vision–Language Model** inspired by **CLIP**, designed to learn a shared embedding space between images and text using **contrastive learning**. It is implemented entirely from scratch to clearly demonstrate the core ideas behind multimodal alignment—without relying on large datasets or pretrained models.

---

## 🧩 Synthetic Dataset

The project uses a **fully synthetic dataset** composed of colored geometric shapes paired with natural-language captions describing their **color**, **shape**, and **spatial position**. Since the data is generated programmatically, Nano-VLM has **no external data dependencies** and is **fully reproducible**.

---

## 🖼️ Image Encoder

Images are encoded using a compact **convolutional neural network (CNN)** that extracts spatial features and projects them into a **normalized embedding space**. This encoder is intentionally lightweight to keep the architecture simple and interpretable.

---

## 📝 Text Encoder

Text is encoded using **token embeddings** combined with **positional embeddings**, followed by **multi-head self-attention** and **CLS-token pooling**. This Transformer-style encoder produces a single sentence-level representation aligned with the image embedding space.

---

## 🔗 Contrastive Learning

Both the image and text encoders are trained jointly using a **symmetric contrastive loss**, similar to CLIP. The objective encourages high similarity between matching image–text pairs while pushing apart mismatched pairs, effectively aligning both modalities within a shared embedding space.

---

## 🔁 Cross-Modal Retrieval

After training, Nano-VLM supports **bidirectional retrieval**:

- 🖼️ **Image → Text**: retrieve the most relevant captions for a given image  
- 📝 **Text → Image**: retrieve the most relevant images for a given text query  

Retrieved results are visually highlighted using **colored outlines**, making it easy to distinguish query samples from matched outputs.

---

## 🎓 Purpose

Nano-VLM is intended primarily for **educational and experimental use**. It serves as a concise, readable, and fully self-contained reference for understanding:

- CLIP-style architectures  
- Contrastive learning  
- Self-attention mechanisms  
- Vision–language alignment and retrieval  

—all without the complexity of large-scale vision–language systems.

---

