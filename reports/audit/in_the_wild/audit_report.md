# Dataset audit

## Manifest validation
- no problems found

## Unreadable files: 0

## Class distribution (natural, unbalanced)
```
label                bonafide  spoof
dataset   partition                 
InTheWild external      19963  11816
```

## Duration (s)
```
                      count  mean   std   min   25%   50%   75%    max
dataset   label                                                       
InTheWild bonafide  19963.0  3.74  2.78  0.44  1.97  2.99  4.57  24.95
          spoof     11816.0  5.21  3.97  0.55  2.42  4.05  6.68  24.99
```

## Sample rates
```
dataset    sample_rate
InTheWild  16000.0        31779
```

## Missing metadata (empty values)
- speaker_id: 0
- source_id: 0
- generator_id: 31779
- language: 0

## Cross-partition overlap of group keys
- result: {'overlaps': {}, 'holdout_in_training': 0, 'ok': True}

## Exact duplicates: 0 files in 0 groups; 0 groups span several partitions

## Shortcut probe (AUC of a single trivial feature vs spoof label; 0.5 = no cue)
```
  dataset           feature  auc_vs_spoof flag
InTheWild        duration_s         0.614     
InTheWild            rms_db         0.351     
InTheWild              peak         0.437     
InTheWild leading_silence_s         0.620     
InTheWild     silence_ratio         0.672     
```

Example waveform / log-Mel plots: examples_<dataset>.png