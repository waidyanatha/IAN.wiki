# Interplanetary Alert Network (IAN)

Thinking **aggregation without authentication** beyond national alerting authorities to welcome the [Chains of IOTs](https://www.chainofthings.com/).

## Install
* Version 1.7 or above is required for tfhub to work. Follow the [TF common issues](https://www.tensorflow.org/hub/common_issues) to upgrade to newest. 
`# Create a folder for the TF hub module.
$ mkdir /tmp/moduleA
# Download the module, and uncompress it to the destination folder. You might want to do this manually.
$ curl -L "https://tfhub.dev/google/universal-sentence-encoder/2?tf-hub-format=compressed" | tar -zxvC /tmp/moduleA
# Test to make sure it works.
$ python
> import tensorflow_hub as hub
> hub.Module("/tmp/moduleA")`
## Resources
* Started with [Hyperledger](https://www.hyperledger.org/projects/fabric) (Blockchain)
   * [Kafka](https://hackernoon.com/thorough-introduction-to-apache-kafka-6fbf2989bbc1) distributed storage
   * 
* Next the [Interplanetary File System](https://ipfs.io/)
   * Alert classification for presenting choices 
      * [Tensorflow Hub](https://www.tensorflow.org/hub/) to cluster alerts of similar relevance temporally and spatially
         * [Universal Sentence Encoder](https://tfhub.dev/google/universal-sentence-encoder/2)
         * [Semantic Textual Similarity](https://ai.googleblog.com/2018/05/advances-in-semantic-textual-similarity.html)

