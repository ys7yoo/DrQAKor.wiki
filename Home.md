### Install packages 
```
pip install elasticsearch
```

Run this once.
```
python -m spacy download en
```

## Squad v1.1
### download dataset
```
mkdir data && cd data
mkdir datasets && cd datasets
mkdir SQuAD-v1.1 && cd SQuAD-v1.1
wget https://rajpurkar.github.io/SQuAD-explorer/dataset/train-v1.1.json
wget https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v1.1.json
```

### preprocess
```
export PYTHONPATH=`pwd`
python scripts/reader/preprocess.py data/datasets/SQuAD-v1.1 data/datasets/SQuAD-v1.1 --split train-v1.1 --tokenizer spacy
python scripts/reader/preprocess.py data/datasets/SQuAD-v1.1 data/datasets/SQuAD-v1.1 --split dev-v1.1 --tokenizer spacy
```


### train
```
python scripts/reader/train.py --embedding-file glove.840B.300d.txt --tune-partial 1000
```

```
...
06/08/2021 01:42:46 PM: [ train: Epoch 39 done. Time for epoch = 177.47 (s) ]
06/08/2021 01:42:57 PM: [ train valid unofficial: Epoch = 39 | start = 81.38 | end = 85.01 | exact = 73.87 | examples = 10016 | valid time = 10.11 (s) ]
06/08/2021 01:43:04 PM: [ dev valid unofficial: Epoch = 39 | start = 72.59 | end = 74.96 | exact = 65.60 | examples = 10570 | valid time = 7.24 (s) ]
06/08/2021 01:43:12 PM: [ dev valid official: Epoch = 39 | EM = 68.93 | F1 = 78.20 | examples = 10570 | valid time = 7.92 (s) ]
```

## KorQuAD v1.0

### preprocess
```
export PYTHONPATH=`pwd`
python scripts/reader/preprocess.py data/datasets/KorQuAD data/datasets/KorQuAD --split KorQuAD_v1.0_train --tokenizer spacy
python scripts/reader/preprocess.py data/datasets/KorQuAD data/datasets/KorQuAD --split KorQuAD_v1.0_dev --tokenizer spacy

```