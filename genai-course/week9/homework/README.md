# Week 9 Homework - QLoRA Llama 3 8B (compound site triage)
**Domain:** geospatial triage of candidate organized-crime scam-compound sites in Southeast Asia, with a time component, to find which measured signals separate compounds from look-alikes and which signals appear first for early detection.

- Adapter on HF Hub: https://huggingface.co/ja-26/llama3-8b-compound-triage
- Gradio demo (share=True, 72 h): https://5fff758a7b2f199acf.gradio.live/
- Base model: meta-llama/Meta-Llama-3-8B, 4-bit NF4 + double quantization
- LoRA: r=16, alpha=32, q_proj + v_proj | 3 epochs, lr 2e-4, batch size 2 (Unsloth, no packing)
- Dataset: 527 examples (449 train / 78 validation)
- Final training loss: 0.0086 | Final validation loss: 0.0747
- Trainable parameters: 6,815,744
- Rating Table:
<img width="1046" height="424" alt="Screenshot 2026-11-30 at 1 21 38 PM" src="https://github.com/user-attachments/assets/3d539253-1f53-4e45-8fdf-6392c2c8780c" />

- Loss Curve:

- <img width="633" height="503" alt="Screenshot 2026-11-30 at 1 20 54 PM" src="https://github.com/user-attachments/assets/5136b904-a28d-43f4-90d1-8c3e0ce69b7b" />

- Screenshot of the running Gradio interface:
<img width="1258" height="730" alt="Screenshot 2026-11-30 at 1 25 02 PM" src="https://github.com/user-attachments/assets/3126e007-37a5-4799-86cf-cf460fede4f7" />
