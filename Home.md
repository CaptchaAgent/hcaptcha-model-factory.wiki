Welcome to the hcaptcha-model-factory wiki!

This project is about 🏗 hCAPTCHA binary classification model factory.

If this project is hopeful for you, please leave a :star:star~!

## Introduction and motivation

Image recognazation as a most common captcha category was provided by many captcha service like hCaptcha and reCaptcha. But it's can easyly be solved by deep learning. Collect and label data is the only thing you need to do.

Any image recognazation task can be regarded as a binary classification task for now. You just need to decide to "click" or "not click", "true" or "false".

So, this project is as a pluggable module in [hcaptcha-challenger](https://github.com/QIN2DIM/hcaptcha-challenger), which can quick iteration and update. When a new challenge comes, just train a simple resnet model for it is enough.

This [ResNetMini](https://github.com/beiyuouo/hcaptcha-model-factory/blob/main/src/nn/resnet_mini.py) model is only `295KB` for onnx format. But I don't know how big the hCaptcha generation model is, haha!

> Make AI great again!

## Project structure

```
hcaptcha-model-factory
 ├── data
 │   └── smiling_dog
 │       ├── origin (`yes` means `true`, `bad` means `false`)
 │       │   ├── bad (You need to place the images which not contain a smiling dog at here)
 │       │   └── yes (You need to place the images which contain a smiling dog at here)
 │       ├── test
 │       │   ├── 0 (auto generated)
 │       │   └── 1 (auto generated)
 │       ├── train
 │       │   ├── 0 (auto generated)
 │       │   └── 1 (auto generated)
 │       └── val
 │           ├── 0 (auto generated)
 │           └── 1 (auto generated)
 ├── LICENSE
 ├── model (After the training, your model will be stored here)
 │   ├── smiling_dog.onnx
 │   ├── smiling_dog.pth
 │   ├── smiling_dog_100.pth
 │   └── smiling_dog_200.pth
 ├── README.md
 ├── requirements.txt
 └── src
     ├── config.py
     ├── filter
     │   └── __init__.py
     ├── label.py
     ├── losses
     │   ├── focal_loss.py
     │   └── __init__.py
     ├── main.py
     ├── nn
     │   ├── resnet_mini.py
     │   └── __init__.py
     ├── run.bat
     └── test_cv2.py
```

## Model

- ResNetMini
  - size: 295 KB
  - params: 75154 trainable parameters
  - structure: conv - bn - relu - conv - bn - conv - bn - relu

## Usage

Library: Python 3.7+, PyTorch>=1.8.1 [Optional: CUDA>=10.2]

System: Windows/Linux/Mac
> (It supports all system which can install PyTorch, but I just test it on Windows. Hope you know, and Welcome a pr!)

### Preparing

Run following command.

```bash
git clone https://github.com/beiyuouo/hcaptcha-model-factory.git
cd hcaptcha-model-factory
pip install -r requirements.txt
cd src
```

### Full workflow to add a new challenge

1. create a new folder in `/data/` named `task_name`, e.g. `smiling_dog`.
2. create a new folder in `/data/smiling_dog/` named `origin`.
3. create two folders in `/data/smiling_dog/origin/` named `yes` and `bad`.
4. put your images which contain a smiling dog in `/data/smiling_dog/origin/yes` and which not contain a smiling dog in `/data/smiling_dog/origin/bad`.
5. change the `task_name` varible in `/src/config.py` to your task name. It should be `smiling_dog` here. (`yes` means `true`, `bad` means `false`)
5. run the following command, and model named `smiling_dog` will be saved in `/model/smiling_dog.onnx`.

```bash
python main.py --split --mode trainval
```

## One step usage

### Label data

> I think you do not need a label tool for this task... Just drag and drop the pictures to the corresponding label folder is enough. It's easy, right?

## Split data

Place your labeled data in `/data/[task_name]/origin/[yes|bad]`. It will be divied automatically to train and val set.

## Train and Val

ps: `scaffold.py` is the name of scaffoldFile. After the branch merge, the entry will be moved to `main.py`.

```bash
# hcaptcha-model-factory/src
python main.py trainval --task=[labelName]

```

You must use quotation marks when the '--task' argument contains Spaces.

```bash
python main.py trainval --task dog
python main.py trainval --task=smiling_dog
python main.py trainval --task="cat-shaped cookie"

```
The `" "`, `","` and `"-"` characters are automatically replaced with `"_"`. 

- `"cat-shaped cookie" => "cat_shaped_cookie"`.
- `"cat with large, rounded head"` => `"cat_with_large_rounded_head"`
## Train

```bash
# hcaptcha-model-factory/src
python main.py train --task=[labelName]

```

## Val

```bash
# hcaptcha-model-factory/src
python main.py val --task=[labelName]

```

### Test

> In progressing...