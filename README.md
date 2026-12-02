# From-Scratch Naive Bayes Spam Filter (Enron)

A spam filter for the **Enron email corpus** with no ML library doing the hard part: a hand-built feature extractor and a naive Bayes classifier implemented from first principles.

📓 [Notebook](naive_bayes_spam_filter.ipynb)

## Approach
1. **Features:** a custom tokenizer over both subject lines and message bodies
2. **Train/test split** by message ID (every 30th message held out)
3. **Conditional probabilities** for every token with Laplace smoothing (α = 1)
4. **Naive Bayes classifier** written by hand, in log space to avoid underflow
5. **ROC curve:** swept thresholds from 0.01 to 0.99 to map the false-positive vs. true-positive trade-off

**Why it matters:** this is the baseline the [BERT version](https://github.com/kd4greene/bert-embedding-spam-detector) improves on. Knowing what a simple model can do is how you justify a complex one.

**Skills:** probabilistic classification · feature engineering for text · ROC analysis · implementing ML from scratch

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
