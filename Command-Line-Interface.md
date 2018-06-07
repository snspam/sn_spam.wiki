From the root directory, type `./run <args>`. Use `--help` to get a list of all possible args.

---

#### High-Level Arguments ####

One of the following must be run:

* `-r`: Simple run of the application.
* `--ablation`: Tests combinations of independent model feature-sets.
* `--learning`: Tests the effect of increasing amounts of training data.
* `--relations`: Tests combinations of relational feature-sets.
* `--stacking`: Tests different levels of relational stacking.
* `--subsets`: Tests models on different subsets of the data.
* `--ultimate`: A combination of the experiments above.

---

#### General Arguments ####

These arguments apply to one or more of the above experiments.

* `-d [DOMAIN]` : Domain to use.
* `-s [START]` : Beginning of data.
* `-e [END]` : End of data.
* `-f [FOLD]` : Experiment identifier.
* `--train_size [SIZE]` : Fraction of data to use for independent model training.
* `--tune_size [SIZE]` : Fraction of data to use for independent model tuning.
* `--val_size [SIZE]` : Fraction of data to use for relational model training.
* `--clf [CLF]` : Independent model classifier; {'lr', 'rf', 'xgb', 'lgb'}.
* `--param_search [LEVEL]` : Grid-search for model tuning; {'single', 'low', 'med', 'high'}.
* `--engine [ENGINE]` : Relational reasoning engine; {'psl', 'mrf', 'all'}.
* `--stacks [STACKS]` : Number of relational stacks to use.
* `--stack_splits [SPLIT1, SPLIT2, ...]` : Fraction of data to use for each stack.
* `--data [DATA]` : Type of data to use; {'ind', 'rel', 'both'}.
* `--rels [REL1, REL2, ...]` : Relations to use.
* `--eval [SCHEMA]` : Evaluation method; {'cc', 'tt'}.

---

#### Experiment-Specific Arguments ####

These arguments only apply to certain experiments.

* `--train_start [TRAIN_START]` : Start of training data; use with `--learning`.
* `--train_end [TRAIN_END]` : End of training data; use with `--learning`.
* `--test_start [TEST_START]` : Start of testing data; use with `--learning`.
* `--test_end [TEST_END]` : End of testing data; use with `--learning`.
* `--learn_sizes [SIZE1, SIZE2, ...]` : List of sizes to train with; use with `--learning`.
* `--start_stack [START_STACK]` : Number of stacks to start with; use with `--stacking`.
* `--end_stack [END_STACK]` : Number of stacks to end with; use with `--stacking`.
* `--num_sets [SUBSETS]` : Number of subsets to test; use with `--subsets`.
* `--sub_size [SIZE]` : Size of each subset; use with `--subsets`.
* `--start_on [START_ON]` : Start on a specific subset; use with `--subsets`.