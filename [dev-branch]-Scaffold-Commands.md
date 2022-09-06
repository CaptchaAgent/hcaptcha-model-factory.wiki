## Split data

Place your labeled data in `/data/[task_name]/origin/[yes|bad]`. It will be divied automatically to train and val set.

## Train and Val

ps: `scaffold.py` is the name of scaffoldFile. After the branch merge, the entry will be moved to `main.py`.

```bash
# hcaptcha-model-factory/src
python scaffold.py trainval --task=[labelName]

```

## Train

```bash
# hcaptcha-model-factory/src
python scaffold.py train --task=[labelName]

```

## Val

```bash
# hcaptcha-model-factory/src
python scaffold.py val --task=[labelName]

```


