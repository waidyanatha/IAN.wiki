# Interplanetary Alert Network (IAN)

Thinking **aggregation without authentication** beyond national alerting authorities to welcome the [Chains of IOTs](https://www.chainofthings.com/).

[Our Presentation](https://drive.google.com/open?id=1BpnCfuVERM7jdGH3I9OnIa9muMpaCcRs) - AlertHub side event of the [2018 CAP implementation workshop](https://www.preparecenter.org/resources/cap-workshop-2018).

## Install
* Version 1.7 or above is required for tfhub to work. Follow the [TF common issues](https://www.tensorflow.org/hub/common_issues) to upgrade to newest.
* [Code is in Git](https://github.com/waidyanatha/IAN/) to use on the Cloud or Local instance.
* [The ipynb](https://github.com/waidyanatha/IAN/blob/master/grab_text_classifier.ipynb)  - python notebook version can be used with CoLab

## Resources
* Started with [Hyperledger](https://www.hyperledger.org/projects/fabric) (Blockchain)
   * [Kafka](https://hackernoon.com/thorough-introduction-to-apache-kafka-6fbf2989bbc1) distributed storage
   * 
* Next the [Interplanetary File System](https://ipfs.io/)
   * Alert classification for presenting choices 
      * [Tensorflow Hub](https://www.tensorflow.org/hub/) to cluster alerts of similar relevance temporally and spatially
         * [Universal Sentence Encoder](https://tfhub.dev/google/universal-sentence-encoder/2)
         * [Semantic Textual Similarity](https://ai.googleblog.com/2018/05/advances-in-semantic-textual-similarity.html)
* [CoLab test environment](https://colab.research.google.com/drive/1mrSX5Q6bqaO2BoHyRQdFrYsa4LVa21Cg#scrollTo=Q8F4LNGFqOiq) and instructions to work the data through the algorithms manually
   * Upload the data
   * Run the sentence encoder
   * Plot the 3D Scatter of the encoding
   * Plot the semantic textual similarity
   * Download all outputs; i.e. data and plots

Articles
* [ML NLP 5 essential steps](https://medium.com/@mateusz.jurewicz/machine-learning-natural-language-preprocessing-with-python-5922d79d9ee2) - with techniques lowercase, Canonicalize, NKFC normalization, Normalize Unicode, Distrust tokenizers, Customize Tokenization, Remove Stop Words, Enrich with Synonyms, Stemming, Unify Measurements, Handle Quantities, Talk to People (different cultural or language context)