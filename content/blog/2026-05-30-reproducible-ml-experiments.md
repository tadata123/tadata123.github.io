---
title: "Reproducible ML experiments start with structured configs"
date: 2026-05-30
draft: false
description: "A small structural change — separating config from code and logging it upfront — fixes most reproducibility problems before they start."
tags: ["MLOps", "MLflow", "Python", "Experiment Tracking"]
---

MLOps teams spend a surprising amount of time answering a simple question: *what exactly ran in experiment 47?* When training scripts mix hardcoded hyperparameters, environment-dependent paths, and scattered `mlflow.log_param()` calls, reproducing a past run becomes archaeology.

A small structural change fixes most of this: separate your configuration from your code, and log it all automatically.

## Use a config object, not loose parameters

Instead of scattering hyperparameters across your training script, define them in one place and pass the object around.

```python
from dataclasses import dataclass, asdict
import mlflow


@dataclass
class TrainingConfig:
    learning_rate: float = 1e-3
    max_epochs: int = 50
    batch_size: int = 256
    early_stopping_patience: int = 5
    random_seed: int = 42


def train(config: TrainingConfig) -> None:
    with mlflow.start_run():
        mlflow.log_params(asdict(config))

        for epoch in range(config.max_epochs):
            loss = run_epoch(config)
            mlflow.log_metric("train_loss", loss, step=epoch)
```

Every parameter that influences the run is now logged automatically — no manual `log_param` calls to forget.

## Wire it to a CLI entry point

The config object also gives you a clean CLI for free:

```python
import argparse
from dataclasses import fields


def parse_config() -> TrainingConfig:
    parser = argparse.ArgumentParser()
    for field in fields(TrainingConfig):
        parser.add_argument(
            f"--{field.name}",
            type=type(field.default),
            default=field.default,
        )
    return TrainingConfig(**vars(parser.parse_args()))


if __name__ == "__main__":
    train(parse_config())
```

Reproducing a past run becomes a single command:

```python
python train.py --learning_rate 5e-4 --random_seed 42
```

## Why this matters

A few benefits fall out immediately:

- **Reproducibility** — the full config is stored with every MLflow run, so re-running experiment 47 is `mlflow.get_run(run_id)` plus `TrainingConfig(**params)`.
- **Diff-ability** — comparing two configs in the MLflow UI is straightforward when all parameters are logged in the same structured format.
- **Type safety** — `@dataclass` gives you IDE completion and catches typos before the job starts.

The pattern scales naturally. When the complexity justifies it, swap the dataclass for Pydantic, add YAML overrides, or wire it into Hydra. Start minimal — the discipline of separating config from code pays off long before you need a full config management framework.
