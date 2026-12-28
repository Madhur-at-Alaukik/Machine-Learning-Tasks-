# Machine Learning – Daily Task Update
## Day 35: Recommendation Systems

A good recommender has to do more than guess which item a person might like: it needs to rank useful choices near the top. Compare a simple popularity list with a personalized method, and pay attention to users with little history.

### 1. Interaction Data and Simple Baselines

A user-item table may contain ratings, purchases, clicks or views. A **popularity baseline** recommends items with the highest overall engagement. It is simple and useful for new users, but shows similar items to everyone and may reinforce existing exposure patterns.

### 2. Content-Based and Collaborative Filtering

**Content-based filtering** recommends items similar to those a user previously liked, using item features such as genre, topic or product attributes. It can recommend a new item if its content is known, but needs useful item metadata and may over-specialize.

**Collaborative filtering** uses patterns in user-item interactions. User-user methods find similar users; item-item methods find items with similar audiences. **Matrix factorization** learns compact user and item vectors to predict interactions or preferences.

**Cosine similarity** compares vector direction:

~~~text
cosine(A, B) = (A · B) / (||A|| × ||B||)
~~~

A value closer to 1 means vectors point in similar directions. Normalize or transform interaction data appropriately before comparing.

### 3. Cold Start and Ranking Evaluation

The **cold-start problem** occurs when a new user or item has too little interaction history. Popularity, onboarding preferences or content features can help, but may not fully solve it.

Ranking metrics evaluate the top of a list:

- **Precision@k:** share of recommended top-k items that are relevant.
- **Recall@k:** share of relevant items found in the top k.
- **NDCG@k:** rewards relevant items appearing earlier in the ranked list.

Accuracy is often a poor fit because the system does not need to score every unobserved user-item pair equally. Use a time-aware or user-aware split to avoid letting future interactions leak into training.

### Practice task

Create a small user-item interaction dataset. Build a popularity recommender and one content-based or collaborative method. Compare recommendations for several users, discuss cold start, and evaluate a top-k ranking metric using a split that reflects future recommendations.

**Practical objective:** Build baseline and personalized recommendations, understand interaction-based similarity and evaluate ranked lists.

**Further reading**
- [Recommender systems using KNN](https://www.geeksforgeeks.org/machine-learning/recommender-systems-using-knn/)
- [Analytics Vidhya: recommendation systems](https://www.analyticsvidhya.com/blog/2022/01/all-you-need-to-know-about-recommendation-systems/)
