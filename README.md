# FairytaleQA – Fine-Tuning T5-small for Story Question Answering

## Project Overview

This project focuses on fine-tuning a pretrained **T5-small language model** using the FairytaleQA dataset to answer questions based on fairy-tale stories.

The model takes a story and a question as input and generates a relevant answer using its learned language understanding capabilities.

## Objectives

- Understand the process of fine-tuning a pretrained language model.
- Prepare and preprocess a question-answering dataset.
- Fine-tune T5-small using the FairytaleQA dataset.
- Evaluate the model's performance.
- Generate answers for new story-based questions.

## Technologies Used

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- T5-small

## Dataset

**FairytaleQA Dataset:** https://huggingface.co/datasets/GEM/FairytaleQA

The dataset contains stories, questions, and corresponding answers.

| Dataset Split | Number of Examples |
|---|---:|
| Training | 8,548 |
| Validation | 1,025 |
| Testing | 1,007 |

## Model Architecture

**T5-small (Text-to-Text Transfer Transformer)**

The model was fine-tuned to perform story-based question answering.

Input format:
```text
answer question: [Question] context: [Story]
```

Output:
```text
[Generated Answer]
```

## Training Configuration

| Parameter | Value |
|---|---|
| Model | T5-small |
| Learning Rate | 0.0002 |
| Batch Size | 4 |
| Epochs | 3 |
| Weight Decay | 0.01 |
| Input Maximum Length | 512 |
| Output Maximum Length | 128 |

## Evaluation Results

The model was evaluated using evaluation loss.

| Metric | Result |
|---|---:|
| Training Loss | 0.655504 |
| Validation Loss | 0.701752 |
| Test Loss (reported) | 0.701752 |

A lower loss generally indicates better prediction performance.

*Note: The test loss is reported exactly as obtained from the evaluation output. No accuracy or ROUGE score was calculated.*

## Sample Prediction

**Story:** Lily found an injured bird near her garden. She took it home, gave it food and water, and cared for it until it became healthy.

**Question:** What did Lily do when she found the injured bird?

**Expected Answer:** She cared for the bird by giving it food and water until it recovered.

The fine-tuned model successfully generated a relevant answer.

## Project Structure

```text
FairytaleQA-LLM-FineTuning/
│
├── FairytaleQA_FineTuning.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Open the notebook using Google Colab.
2. Install the required libraries.
3. Load the FairytaleQA dataset.
4. Load the pretrained T5-small model.
5. Preprocess the stories and questions.
6. Fine-tune the model.
7. Evaluate the model.
8. Test it with a new story and question.

## Conclusion

This project demonstrates how a pretrained language model can be fine-tuned for story-based question answering. By training T5-small on FairytaleQA, the model learned to generate answers based on story context.

## References

- [FairytaleQA Dataset](https://huggingface.co/datasets/GEM/FairytaleQA)
- [T5-small Model](https://huggingface.co/google-t5/t5-small)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers)
- [Google Colab](https://colab.research.google.com/)
