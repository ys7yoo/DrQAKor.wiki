## packages 
```
pip install elasticsearch
```

Run this once.
```
python -m spacy download en
```

## download dataset
```
mkdir data && cd data
mkdir datasets && cd datasets
mkdir SQuAD-v1.1 && cd SQuAD-v1.1
wget https://rajpurkar.github.io/SQuAD-explorer/dataset/train-v1.1.json
wget https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v1.1.json
```

## preprocess
```
export PYTHONPATH=`pwd`
python scripts/reader/preprocess.py data/datasets/SQuAD-v1.1 data/datasets/SQuAD-v1.1 --split train-v1.1 --tokenizer spacy
python scripts/reader/preprocess.py data/datasets/SQuAD-v1.1 data/datasets/SQuAD-v1.1 --split dev-v1.1 --tokenizer spacy
```