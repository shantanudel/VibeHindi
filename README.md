# VibeHindi — Hindi Text Processing & Sentiment Analysis Toolkit

VibeHindi is a lightweight Python toolkit designed for preprocessing Hindi text and performing basic sentiment analysis. It simplifies common NLP tasks such as stopword filtering and sentiment scoring, making it useful for developers and researchers working with Indic language data.

The library is modular and flexible, allowing users to customize stopword sets and sentiment lexicons according to their specific use cases.

---

## 🚀 Key Features

- **Stopword Filtering** — Eliminates frequently used Hindi words that do not contribute much meaning to text analysis.  
- **Custom Vocabulary Support** — Allows users to define their own stopword lists for domain-specific tasks.  
- **Sentiment Evaluation** — Identifies positive and negative words to generate a simple sentiment score.  
- **Text Noise Estimation** — Measures the proportion of stopwords to understand text quality.  
- **Modular Components** — Use preprocessing and sentiment analysis independently or together.  
- **Easy Integration** — Designed to plug into larger NLP or ML pipelines seamlessly.  

---

## 📦 Setup Instructions

### Clone the repository

```bash
git clone https://github.com/shantanudel/VibeHindi.git
cd VibeHindi
---
## Example : Analyzing Hindi Text
````
from VibeHindi.processor import Analyzer

sample_text = "यह एक बहुत अच्छा दिन है लेकिन थोड़ी परेशानी भी थी।"

positive_words = ["अच्छा", "शानदार"]
negative_words = ["परेशानी", "खराब"]

tool = Analyzer(method="default", positive_words=positive_words, negative_words=negative_words)

output = tool.analyze(sample_text)

print(output)
````

## Output

````
{
 { "cleaned": "अच्छा दिन थोड़ी परेशानी थी।",
  "coverage": 0.5,
  "sentiment": {
    "Score": 0.5,
    "Label": "neutral",
    "Positive Count": 1,
    "Negative Count": 1
  }
}


---
# Core Functionalities

| Method                       | Description                                                                 |
| ---------------------------- | --------------------------------------------------------------------------- |
| `StopwordRemover.__init__()` | Initializes with default or custom stopword list and sets language          |
| `StopwordRemover.remove()`   | Removes all stopwords from the input Hindi text                             |
| `StopwordRemover.coverage()` | Calculates the ratio of stopwords in the input text (i.e., noise level)     |
| `Analyzer.__init__()`        | Inherits from `StopwordRemover`; adds support for sentiment word lists      |
| `Analyzer.positive_score()`  | Returns the number of matched positive words in the input text              |
| `Analyzer.negative_score()`  | Returns the number of matched negative words in the input text              |
| `Analyzer.sentiment_score()` | Computes sentiment polarity (`positive`, `negative`, `neutral`) and score   |
| `Analyzer.analyze()`         | Performs full analysis: cleaned text, stopword coverage, and sentiment info |


---

Shoutout to [Gene Diaz](https://github.com/stopwords-iso/stopwords-hi/blob/master/stopwords-hi.txt) for the StopWord list.
