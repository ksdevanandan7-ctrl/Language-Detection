# Language Detection with Naive Bayes

A Python NLP project that classifies text across **17 languages** using `CountVectorizer` and `MultinomialNB` in `scikit-learn`, achieving **97.19% test accuracy**.

## Key Details
- **Dataset:** 10,337 samples (`5,168` train / `5,169` test, 50/50 split)
- **Features:** `CountVectorizer` (25,945 features)
- **Model:** `MultinomialNB` in a `scikit-learn` `Pipeline`
- **Performance:** `97.19%` accuracy | `0.98` macro F1-score
- **Languages (17):** Arabic, Danish, Dutch, English, French, German, Greek, Hindi, Italian, Kannada, Malayalam, Portuguese, Russian, Spanish, Swedish, Tamil, Turkish

## Usage

```python
p = Pipeline([('v', CountVectorizer()), ('mnb', MultinomialNB())])
p.fit(x_train, y_train)
p.predict(['എനിക്ക് മലയാളം അറിയില്ല'])  # ['Malayalam']
```

## Run Locally

```bash
pip install pandas scikit-learn
```
Update the path to `Language Detection.csv` in `language_detection.ipynb` and run all cells.
