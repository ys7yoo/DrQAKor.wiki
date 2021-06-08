## packages 
```
pip install elasticsearch
```

## preprocess
```
export PYTHONPATH=`pwd`
python scripts/reader/preprocess.py data/datasets data/datasets --split SQuAD-v1.1-train --tokenizer spacy
```