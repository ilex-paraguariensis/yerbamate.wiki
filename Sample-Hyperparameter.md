Here you can find a sample hyperparameter of the latest version:
```
{
    "train": "classification",
    "model": {
        "classifier": {
            "module": "modules.conv2d.resnet",
            "model": "ResNetClassifier",
            "params": {
                "in_features": 165,
                "h_embedding": 1,
                "num_blocks": [
                    4,
                    4,
                    4,
                    4
                ],
                "c_hidden": [
                    64,
                    128,
                    256,
                    512
                ],
                "in_channel": 13,
                "num_classes": 1
            }
        }
    },
    "configure_optimizers": {
        "optimizer": {
            "type": "Adam",
            "lr": 0.0004,
            "betas": [
                0.5,
                0.999
            ]
        },
        "lr_scheduler": {
            "monitor": "val_loss",
            "scheduler": {
                "type": "ReduceLROnPlateau",
                "mode": "min",
                "factor": 0.5,
                "threshold": 1e-08,
                "threshold_mode": "rel",
                "patience": 0,
                "verbose": true
            }
        }
    },
    "early_stopping": {
        "monitor": "val_loss",
        "patience": 5,
        "verbose": true,
        "mode": "min",
        "strict": false
    },
    "cuda": true,
    "train_batch_size": 64,
    "test_batch_size": 64,
    "max_epochs": 100,
    "data_location": "./data/",
    "data_loader": "amex",
    "normalization": "none",
    "save_path": "./results/models/emb_2d/results/amex"
}
```

Please note that this might change very quickly.

* **train** is a python file containing the lightning class
* you do not need to have the parameters for your models, mate will automatically generate those in case its missing from the json file.