Welcome to the hcaptcha-model-factory wiki!

This project is about 🏗 hCAPTCHA binary classification model factory.

If this project is hopeful for you, please leave a :star:star~!

## Introduction and motivation

In progressing...

## File structure

In progressing...

## Model

In progressing...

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

### Label data

> I think you do not need a label tool for this task... Just drag to the corresponding label folder is enough. It's simple, right?

### Split data

```bash
python main.py --split
```

### Train

```bash 
python main.py --mode train
```

### Val

```bash
python main.py --mode val
```

### Test

In progressing...

### Full workflow

```bash
python main.py --split --mode trainval
```

