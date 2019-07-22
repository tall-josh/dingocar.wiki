# PC Setup

Donkeycar has great documentation but we have a few convenience functions that need
a slightly different setup. Also, to enable you to train a model using Google
Collaboratory we need Tensorflow 1.14. So I have literally copied the docs
from Donkeycar and added the bits we need.

1. If you already have Anaconda or Miniconda installed you may skip this step.
Conda is a popular package manager. We use it to make installing the various
Python packages easier.
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash ./Miniconda3-latest-Linux-x86_64.sh
```

2. Clone the Dingocar repo.
```
cd the/directory/you/want/to/store/the/repo
git clone https://github.com/tall-josh/dingocar.git
cd dingocar
git checkout dev
```

3. Create a Dingocar environment using Conda. The first command creates a new
Conda environment using the specified `yml` file. To *activate* the environment
use the `source activate dingo` command. To deactivate use `source deactivate`
You can list all the Conda environments you have using `conda env list`, and you
can see all the packages installed in your current environment using the
command `conda list`.

**For tensorflow-cpu**
```
conda env create -f install/envs/ubuntu-cpu.yml
```

**For tensorflow-gpu**
```
conda env create -f install/envs/ubuntu-gup.yml
```

4. Install the Donkeycar codebase into your Conda environment using Pip.
Pip is another package manager. Conda can use Pip's functionality to install
packages too. In the command below we first activate the Conda env you created
in the previous step. Then you install the codebase as a package. This command
uses the `setup.py` file in your current working directory (hence the `.`) to
perform the installation. The `-e` stands for **edit** which means if you make
a change to the code. They will be reflected next time you run the program.
Without this, any code changes would not be reflected when you run the code.
The `[pc`] tells the setup script that you're installing on your laptop or pc
and NOT the Pi or Nano.
```
source activate dingo
pip install -e .[pc]
```

5. Create your working dir. This is where mo
```
donkey createcar --path mycar
```

## The setup on your PC is now complete

To setup the Pi go [here](pi-setup)

