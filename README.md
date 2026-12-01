# Dialogue Summarization with T5

Fine-tunes T5 to write a short summary of a chat conversation.

## Data

The SAMSum dataset: messenger-style conversations, each with a human-written summary. The train, validation and test splits are included here as CSV files.

## Training

- Model: `t5-small`, trained with the Hugging Face `Trainer`
- Conversations are cut to 512 tokens and summaries to 150
- 6 epochs, batch size 8
- Validation loss went from 0.380 after the first epoch to 0.349 after the last

## Run it

Open `text_summarization_with_HuggingFace_Transformers_cleaned.ipynb` in Google Colab or Jupyter and run the cells in order. The notebook reads the CSV files from `/content/` (Colab's default folder), so upload them there or change the paths.

## Not done yet

The summaries haven't been scored with ROUGE yet, so validation loss is the only measure so far.

## Stack

Python, PyTorch, Hugging Face Transformers, pandas
