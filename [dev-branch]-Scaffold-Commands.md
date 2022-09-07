## Split data

Place your labeled data in `/data/[task_name]/origin/[yes|bad]`. It will be divied automatically to train and val set.

## Train and Val

ps: `scaffold.py` is the name of scaffoldFile. After the branch merge, the entry will be moved to `main.py`.

```bash
# hcaptcha-model-factory/src
python scaffold.py trainval --task=[labelName]

```

You must use quotation marks when the '--task' argument contains Spaces.

```bash
python scaffold.py trainval --task dog
python scaffold.py trainval --task=smiling_dog
python scaffold.py trainval --task="cat-shaped cookie"

```
The `" "`, `","` and `"-"` characters are automatically replaced with `"_"`. 

- `"cat-shaped cookie" => "cat_shaped_cookie"`.
- `"cat with large, rounded head"` => `"cat_with_large_rounded_head"`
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


