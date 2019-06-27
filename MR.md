### Running Mitral Regurgitation experiments 
- To run the baseline supervised MR model use the `mr_train.py` script and `mr` dataset .
An example command is: `python mr_train.py --train ../data/mr/train --dev ../data/mr/dev --test ../data/mr/test -E 20` 
- To run the single frame supervised MR model use the `mr_framewise_train.py` script with the `mr_framewise_3.py` dataset. 
- To load the weights from the Open Close task use `mr_train_pw.py` and specify the paths to the weights using the `checkpoint_dir` command line argument. 
