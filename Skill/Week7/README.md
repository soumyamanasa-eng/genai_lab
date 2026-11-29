# Week 7 – Next Token Probability Analysis

## Objective
To explore how a language model predicts the next token in a sequence
and calculates probabilities for possible next tokens.

## Description
This project uses a pretrained language model and tokenizer to analyze
different text prompts. It converts the input prompts into token IDs
and calculates the probabilities of the next possible tokens.

For each prompt, the program displays the top 5 next-token candidates
along with their probabilities.

## Prompts Used
- The cat is
- Artificial intelligence is
- India is a
- Machine learning helps

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers

## How to Run

1. Activate the virtual environment.
2. Install the required dependencies.
3. Run the program using:

   python main.py

## Output
For each prompt, the program displays:
- Input Token IDs
- Top 5 Next-Token Candidates
- Probability of each candidate token

The results are also saved in:

week7_probability_results.csv

## Result
The program successfully generated next-token candidates and their
probabilities for all four prompts and saved the results to a CSV file.