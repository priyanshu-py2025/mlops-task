# MLOps Task

## Install

```bash
pip install -r requirements.txt
```

## Run

```bash
python run.py --input data.csv --config config.yaml --output metrics.json --log-file run.log
```

## Docker Build

```bash
docker build -t mlops-task .
```

## Docker Run

```bash
docker run --rm mlops-task
```