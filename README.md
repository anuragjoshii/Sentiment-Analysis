Overview:
This project is about understanding what people feel when they write reviews on Amazon.
It checks whether a review is positive, negative, or neutral.

In this project, I used two methods:

VADER (simple and fast)

RoBERTa (advanced deep learning model)
Then I compared both results.

Dataset:
Dataset used: Amazon Fine Food Reviews
It contains:
Review text (what users wrote)
Ratings (1 to 5 stars)
Only the first 500 reviews are used to keep it fast.

How the Project Works:
1. Data Loading:
The dataset is loaded so we can start working on it.

2. Understanding the Data:
We check how many reviews have each rating (1 to 5 stars).
This helps us understand:
Whether most reviews are positive or negative
Overall distribution of data

3. Text Processing:
Some basic NLP steps are done to understand the text better:
Tokenization (splitting into words)
POS tagging (finding grammar roles)
NER (finding names, places, etc.)

4.Sentiment Analysis using VADER:
VADER is a simple and fast method.
It gives:
Positive score
Negative score
Neutral score
Final (compound) score

Based on this, we decide the sentiment.

5. Sentiment Analysis using RoBERTa:
RoBERTa is a pre-trained deep learning model.
It understands context better than VADER
It gives more accurate results for complex sentences
It works well on real-world text

6. Applying on Data:
Both VADER and RoBERTa are applied to all reviews.

Each review gets:
VADER sentiment
RoBERTa sentiment

7. Comparison of Results
Now both results are compared with:
Each other
Original review ratings

Observation:
VADER is fast but sometimes less accurate
RoBERTa gives better understanding of meaning
RoBERTa performs better on complex sentences

Tools Used:
Python
Pandas, NumPy
Matplotlib, Seaborn
NLTK
VADER
HuggingFace Transformers (RoBERTa)

How to Run:
Install required libraries
Download NLP data
Run the notebook

What I Learned:
Difference between simple and advanced NLP models
How VADER and RoBERTa work
How to compare model performance
Handling real text data

Future Work:
Try more deep learning models
Increase dataset size
Build a web app for live sentiment checking

Contribution:
Anyone can improve this project.

License:
Free to use for learning.
