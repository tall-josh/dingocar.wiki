# Training using Dingocar

Trining the Dingocar is much the same as Donkeycar. We have just added some convenience functions under the hood to help you organize/track your training and to aid in sharing data among the community.

## Normal Donkeycar

If you point the `manage.py` script to a normal tub file then the model will train like normal DonkeyCar.
```
cd mycar
python manage.py train --model my_new_model.h5, --tub data/tub1,data/tub2
```

## Training using Dingo archives
Dingo archives are what is output if you select the `(z)` option when [gathering data](gather-data). This instead of passing the path to a tub, you pass the path to the Dingo archive. This does 2 main things:

1. Unzips the `tub.zip` inside each archive if it has not already been unzipped. 
2. Automatically generates a directory for your model file to be stored. The directory name is a combination of the name of the last archive in the list you passed for the `--tub` parameter and the date. Each will also be given a version number and an indication of how many archives were used if more than one have been detected. ie: for the command `python manage.py train --model TEMPNAME.h5, --tub data/home_22-08-2019_00:00:00,data/home_22-08-2019_12:30:00` the directory will be called `home_22-08-2019_12:30:0-plus1_v0`.
3. Along with the `model.h5` we track some additional information:
  - The config used (ie. copy of values in `config.py` / `myconfig.py`). If you don't know the difference see [here](https://docs.donkeycar.com/guide/create_application/)
  - `model_info.json` contains the names of the datasets used for training and some other info.
  - The loss plots

Once you're done training, you can ship the model to the car and [deploy the autopilot](autopilot)