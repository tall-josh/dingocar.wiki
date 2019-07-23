# Pi Setup

The following takes you through how to setup the Raspberry pi. We're assuming your Pi is connected to a wifi network and you are able to ssh into the Pi from your PC. If you have a new Pi and you need to set this up. Please checkout the Donkeycar wiki and complete up to step 9. [Donkeycar Wiki](http://docs.donkeycar.com/guide/robot_sbc/setup_raspberry_pi/) 

1. If you already have Anaconda or Miniconda installed you may skip this step. Conda is a popular package manager. We use it to make installing the various Python packages easier.
```
wget http://repo.continuum.io/miniconda/Miniconda3-latest-Linux-armv7l.sh
sudo /bin/bash Miniconda3-latest-Linux-armv7l.sh

# Enter...and...agree

conda config --add channels rpi
conda install python=3.6
```

2.

```
cd ~
sudo apt-get remove python-pip python3-pip
wget https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py
python3 -m venv dingo
source ~/dingo/bin/activate
pip install -e.[pi]     # This can takea while because it 
                        # needs to build pandas from source
                        # It took +1h for me :-(
pip install tensorflow==1.14
```
