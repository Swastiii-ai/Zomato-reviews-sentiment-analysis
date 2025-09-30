# Zomato Reviews Sentiment Analysis

## Overview

This project aims to analyze customer reviews from Zomato, a popular restaurant discovery platform, and determine the sentiment (positive, negative, or neutral) expressed in each review. By leveraging Natural Language Processing (NLP) techniques and machine learning models, the project provides insights into customer satisfaction and helps businesses understand their strengths and areas for improvement.

## Features

- Data cleaning and preprocessing of raw Zomato review data
- Exploratory Data Analysis (EDA) for review trends and insights
- Sentiment labeling using NLP techniques
- Training and evaluation of sentiment classification models
- Visualization of sentiment distribution and top keywords
- Easy-to-use interface or notebook for testing new reviews

## Project Structure

```
├── data/
│   └── zomato_reviews.csv
├── notebooks/
│   └── sentiment_analysis.ipynb
├── src/
│   ├── data_preprocessing.py
│   ├── model_training.py
│   └── sentiment_predictor.py
├── requirements.txt
├── README.md
└── LICENSE
```

## Getting Started

### Prerequisites

- Python 3.7+
- pip

### Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com/Swastiii-ai/Zomato-reviews-sentiment-analysis.git
   cd Zomato-reviews-sentiment-analysis
   ```

2. **Install the required packages:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download the Zomato reviews dataset:**
   - Place your `zomato_reviews.csv` file in the `data/` directory.

### Usage

- **Jupyter Notebook:**
  - Open and run through `notebooks/sentiment_analysis.ipynb` for a step-by-step walkthrough.

- **Command Line Example:**
  - (If you provide a script interface)
  ```bash
  python src/sentiment_predictor.py --review "The food was amazing and service was prompt!"
  ```

### Model Training

You can retrain the sentiment analysis model by running:
```bash
python src/model_training.py
```

### Example Output

| Review                                            | Sentiment |
|---------------------------------------------------|-----------|
| "The ambience was wonderful and food was great!"  | Positive  |
| "Poor service and the food was cold."             | Negative  |
| "Average experience, nothing special."            | Neutral   |

### Visualization

Sample visualizations include sentiment distribution pie charts, word clouds for positive/negative reviews, and trend plots over time.

## Technologies Used

- Python (pandas, numpy, scikit-learn, nltk/spacy, matplotlib/seaborn)
- Jupyter Notebook
- [Optional] Streamlit/Flask for web app interface

## Contributing

Contributions are welcome! Please open issues or submit pull requests.

## License

This project is licensed under the MIT License.

## Acknowledgements

- Zomato for the dataset
- scikit-learn and NLP community

---
Feel free to customize this README with more specific project details or links to demo notebooks, sample datasets, or web app deployments!
