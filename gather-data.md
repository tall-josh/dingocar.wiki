# Gathering Training Data

In order to keep the training data organized and in the same format so we call can benefit from your AWESOME driving skillz we've added some functions to the original Donkeycar. It is build in such a way that the commands like `python manage.py drive ...` are the same. Just with a tiny by of automated conveniences.

## Tracking data meta info

The `info.json` file is used to keep track of various information about each training run. The `count` and `date` fields are filled automatically by the script, but the others need to be set by you before you begin gathering data. Feel free to add more information as you see fit. 

```json
{
  "count"       : -1,
  "date"        : "SET AUTOMTICALLY",
  "car name"    : "dingo1",
  "driver name" : "tall-josh",
  "tape"        : "thick green",
  "floor"       : "timber",
  "location"    : "Buckingham Palace",
  "centre line" : false,
  "lane width"  : "40cm"
}
```

## Gathering data

This is exactly the same as Donkeycar [Get Driving](https://docs.donkeycar.com/guide/get_driving/)