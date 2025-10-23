🧠 Fine-Tuning LLM with Unsloth & Hugging Face Transformers

This repository contains a Jupyter Notebook demonstrating how to fine-tune a Large Language Model (LLM) using Unsloth
, Hugging Face Transformers
, and TRL
.
The project focuses on efficient fine-tuning techniques such as LoRA and quantization-aware training using bitsandbytes.

🚀 Features

✅ Parameter-efficient fine-tuning (PEFT)

✅ Integration with Hugging Face Transformers

✅ Lightweight model training with Unsloth optimization

✅ Supports 4-bit and 8-bit quantized models

✅ Easy deployment and inference pipeline

🧩 Installation

Clone the repository and install dependencies:

git clone https://github.com/yourusername/Fine-Tuning-LLM.git
cd Fine-Tuning-LLM
pip install -r requirements.txt


Alternatively, if using Google Colab or Jupyter, the notebook will automatically install dependencies using uv:

!pip install --upgrade -qq uv
!uv pip install -qq torch torchvision bitsandbytes transformers trl unsloth unsloth_zoo

📘 Notebook Overview
Step	Description
Step 1	Install all required packages
Step 2	Load and configure pre-trained LLM (e.g., Mistral, LLaMA, Falcon)
Step 3	Prepare dataset for fine-tuning
Step 4	Apply PEFT (LoRA) adapters
Step 5	Train and evaluate the model
Step 6	Save and export fine-tuned weights
🧠 Example Usage

After running the notebook:

from transformers import pipeline

model = pipeline("text-generation", model="./fine_tuned_model")
response = model("What is LoRA fine-tuning?")
print(response[0]['generated_text'])

🧾 Requirements

Python 3.10+

PyTorch ≥ 2.1

Transformers ≥ 4.56

TRL ≥ 0.22

Unsloth ≥ 0.1

BitsAndBytes

To reproduce the same environment:

pip install torch torchvision bitsandbytes transformers==4.56.2 trl==0.22.2 unsloth unsloth_zoo

📊 Training Configuration

You can customize:

Model name

Dataset path

Training hyperparameters (learning rate, epochs, batch size)

LoRA rank and alpha

These options are editable within the notebook cells.

💾 Output

The fine-tuned model and tokenizer will be saved automatically in:

/content/fine_tuned_model/

📈 Results

Depending on the dataset and base model, fine-tuning improves domain-specific performance while maintaining low memory usage (using LoRA + quantization).

🧰 Troubleshooting

If you face CUDA or version issues, reinstall dependencies with:

!pip install --force-reinstall torch torchvision transformers bitsandbytes

📜 License

This project is licensed under the MIT License.
