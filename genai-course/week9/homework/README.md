# Week 9 Homework - QLoRA Llama 3 8B (compound site triage)

- Adapter on HF Hub: https://huggingface.co/ja-26/llama3-8b-compound-triage
- Gradio demo (share=True, 72 h): https://5fff758a7b2f199acf.gradio.live/
- Base model: meta-llama/Meta-Llama-3-8B, 4-bit NF4 + double quantization
- LoRA: r=16, alpha=32, q_proj + v_proj | 3 epochs, lr 2e-4, batch size 2 (Unsloth, no packing)
- Dataset: 527 examples (449 train / 78 validation)
- Final training loss: 0.0086 | Final validation loss: 0.0747
- Trainable parameters: 6,815,744