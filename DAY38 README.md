# Machine Learning – Daily Task Update
## Day 38: NLP, Transformers and Large Language Models

Natural Language Processing (NLP) turns text into representations a computer can use. Classical text models and modern pretrained Transformers offer different trade-offs in cost, data needs and behavior.

### 1. Tokenization and Classical Text Features

**Tokenization** splits text into units such as words or subword pieces. **Bag-of-Words** counts terms; **TF-IDF** gives more weight to terms that are frequent in one document but less common across the collection.

~~~python
from sklearn.pipeline import make_pipeline
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression

text_model = make_pipeline(
    TfidfVectorizer(ngram_range=(1, 2), min_df=2),
    LogisticRegression(max_iter=1000),
)
text_model.fit(train_texts, y_train)
predictions = text_model.predict(test_texts)
~~~

Fit the vectorizer on training text only. Keep a validation/test split that matches the real use setting; near-duplicate messages or future data can otherwise leak.

### 2. Embeddings and Transformers

An **embedding** maps a token or text span to a vector intended to capture useful similarities. Transformer models use **attention** to weight relationships between tokens. **Self-attention** lets each token representation incorporate information from other tokens in the input.

An **encoder** typically produces contextual representations useful for understanding tasks. A **decoder** predicts tokens sequentially and is common in text generation. Many modern models combine or adapt these designs.

### 3. Inference and Fine-Tuning

**Inference** uses an already trained model to produce outputs. **Fine-tuning** updates pretrained model weights using task-specific examples. Fine-tuning may improve task behavior but requires suitable data, compute, evaluation and version control. It does not guarantee factual correctness or remove bias.

### 4. Evaluation, Privacy and Limitations

Evaluate text systems on representative data and examine errors across dialects, topics and user groups where appropriate. LLMs can hallucinate, follow misleading context, expose sensitive information through unsafe workflows or produce inconsistent output. Do not send private or regulated data to a service without approved data-handling controls. For high-impact uses, keep human review and a way to report or correct errors.

### Practice task

Build a TF-IDF classifier for spam or sentiment, evaluate it with suitable metrics and inspect incorrect messages. If a pretrained text model is available, run inference on the same examples and compare outputs, limitations and privacy considerations.

**Practical objective:** Compare classical NLP features with pretrained language models and evaluate text-system risks.

**Further reading**
- [Scikit-learn text feature extraction](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction)
- [Hugging Face NLP course](https://huggingface.co/learn/nlp-course/)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
