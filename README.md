# Product Review Sentiment Analysis

## Project Overview

This project is a simple Natural Language Processing (NLP) application that analyzes customer product reviews and identifies whether the review expresses a Positive, Negative, or Neutral sentiment.

It uses Python and TextBlob to calculate sentiment polarity and subjectivity from customer review text.

## Features

- Enter the product name.
- Enter a customer review.
- Analyze customer opinions automatically.
- Calculate sentiment polarity.
- Calculate subjectivity.
- Classify reviews as Positive, Negative, or Neutral.
- Display the sentiment analysis result.

## Technologies Used

- Python
- Natural Language Processing (NLP)
- TextBlob
- Hugging Face Spaces

## How It Works

1. The user enters a product name.
2. The user provides a customer review.
3. TextBlob processes the review.
4. The program calculates polarity and subjectivity.
5. Based on the polarity score, the review is classified.

## Sentiment Classification

| Polarity Score | Sentiment |
|---|---|
| Greater than 0 | Positive |
| Less than 0 | Negative |
| Equal to 0 | Neutral |

## Example

**Product:** Headphones

**Customer Review:** The sound quality is excellent and the battery life is amazing.

**Result:** Positive Sentiment

## Installation

Install the required library:

```bash
pip install textblob
```

Run the Python program:

```bash
python product_review.py
```

## Live Demo

Try the application here:

https://huggingface.co/spaces/Kamalikannan/Product_reviews

## Applications

- Understanding customer feedback.
- Analyzing product opinions.
- Identifying customer satisfaction.
- Supporting product improvement decisions.

## Author

**Kamali K**

GitHub: https://github.com/kamali171
