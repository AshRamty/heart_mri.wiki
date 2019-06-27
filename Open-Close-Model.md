### Running Open Close Experiments
- To run the weak supervision scaling experiments for the open close model we use the `oc_train.py` script and the `open_close_200`, `open_close_400` and `open_close_800` datasets. <br/>
An example call is: `python oc_train.py --train ../data/open_close_200/train --dev ../data/open_close_200/dev --test ../data/open_close_200/test --checkpoint_dir oc_checkpoints_all/oc_checkpoints_200 -E 10 --run_name oc200_default 1>run_logs/oc200_default  2>error_logs/oc200_default` 
- To perform hyperparameter tuning using random search on metal the `oc_train_tune.py` script can be used. 
- The script `oc_baseline.py` can be used to derive a supervised learning baseline for the open close task. The dev set is split to have a single fold, and the baseline model is trained on 80% of the original dev set. 
- To load weak supervision labels derived using other models ( time series models ) the `oc_label_train.py` script can be used. The path to the labels have to be specified using a command line argument: `--train_labels ../data/temporal_labels/labels.npy`


