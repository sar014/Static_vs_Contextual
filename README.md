# Static vs Contextual Embedding
The following code does a comparison between static and contextual embedding. For static embedding we use the GloVe model and for contextual embedding we use BERT model. 

## Here is the output
<img width="1235" height="490" alt="image" src="https://github.com/user-attachments/assets/f1c11c67-6c10-4708-ab10-70d998bf1f00" />

The heatmaps show the cosine similarity between the embeddings of the word "bank" in the three sentences. A value of 1.0 means the vectors are identical, and lower values mean they are less similar.

**GloVe (static):** Every value is 1.00. GloVe stores one fixed vector per word, so "bank" gets the same vector whatever sentence it appears in. It cannot tell a financial bank from a river bank.

**BERT (contextual):** The values differ, because BERT builds the vector for "bank" from the whole sentence.

The two money sentences are much closer to each other than either is to the river sentence. This shows that BERT's vectors change with the meaning of the word, not only with the surrounding words.

**Limitations:** This is a small test of three sentences and one word, using the last layer of one model (bert-base-uncased). It illustrates the idea, but it is not a full evaluation.
