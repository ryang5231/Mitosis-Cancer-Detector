NOTE
From this point, I will be using the training, testing and validation folders dictated from this file structure.
Some of the .pkl files are named according to the hyperparameters used.

training folder     > contains all files from A01_v2, A03_v2, A04_v2
testing folder      > contains all files from A00_v2
validation folder   > contains all files from A02_v2

/[your home directory]
│-- /training
│   │-- A01_00.bmp
│   │-- A01_00.csv
│   │-- ...
│   │-- A04_08.csv
│   │-- A04_08.bmp
|   |-- (other pre-processed data from training.)
│
|-- /testing
│   │-- A00_01.bmp
│   │-- A00_01.csv
│   |-- (preprocessed data from testing.)
|
|
|-- /validation
│   │-- A02_02.bmp
│   │-- A02_02.csv
│   |-- (preprocessed data from validation.)
'''