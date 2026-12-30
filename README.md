<a href="https://jahidulsh.github.io/#spam"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/desk-dark.webp"><img src="docs/desk-light.webp" alt="Two desk trays with envelopes, one for the inbox and one for spam" width="100%"></picture></a>

# SMS Spam Detection

A machine learning model that tells spam text messages from normal ones.

Team course project (CSE-322, Artificial Intelligence and Expert System Lab, BUBT), 2026.

**Team of 5:** Lajbonti Sarker, Md. Monirul Islam, Md. Jahidul Islam Shihab, Md. Al Nasir Uddin Siam, Yeasir Ibna Hasibur Rahman

## Results

Tested on 1,034 messages the model had not seen.

| Measure | Result |
| :-- | :-- |
| Accuracy | 96.5% |
| Spam messages caught | 109 of 145 (75%) |
| Normal messages marked as spam by mistake | 0 of 889 |

The model never blocked a normal message in this test, but it missed one in four spam messages. The notebook adds a small rule-based check for obvious spam.

## How it works

1. Clean the data and remove duplicates, which leaves 5,169 messages.
2. Turn the text into numbers with TF-IDF.
3. Train a Multinomial Naive Bayes model on 80% of the messages and test it on 20%.

## Run it on Windows

```powershell
pip install -r requirements.txt
jupyter notebook spam_detection.ipynb
```

## Dataset credit

`spam_sms.csv` is the SMS Spam Collection by Tiago A. Almeida and José María Gómez Hidalgo, published by the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/228/sms+spam+collection). We did not create this data.
