Requirement : Windows 10 ( Nokia Office Laptop) 

Step 1:  Only once  First time [ chocolatey is a package manager which will take of installation, up-gradation etc]




  a) Search for powershell you will find  "Windows PowerShell". Right click and run as administrator.
  b) Copy paste the below:
        Set-ExecutionPolicy Bypass -Scope Process -Force; `
                 iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
 
c) Answer Yes when prompted
d) Close and reopen PowerShell window to start using choco ( in Cmd line ) 

Step 2:  Only once  First time  [ I installed miniconda3 seperately, and installed git and git-lfs together ( power of choco ) - Attached log files in the files session for reference - "2 miniconda and git installation" ] 

Copy the steps one by one.



  a) choco install miniconda3
  b) choco install git git-lfs -y

Step 3:  Only once  First time [ install jupyterlab in conda environment  - Attached log files in the files session for reference "3 Jupiterlab installation" ]
  Search for anaconda shell  and Open Anaconda shell 
  Copy the steps one by one.



conda create --name=jlab
conda activate jlab
conda install -c conda-forge jupyterlab
conda install -c conda-forge nodejs
conda install -c conda-forge jupyterlab-git
conda install -c conda-forge jupyter_conda
conda install -c conda-forge ipympl
jupyter lab build
jupyter labextension install @jupyter-widgets/jupyterlab-manager

Step 4: Everytime [ For every Project ]
conda create --name=myProject
conda activate myProject
conda install -c conda-forge ipykernel
conda install -c conda-forge ipympl
conda install -c conda-forge numpy, pandas, tensorflow, …

If you are blocked in installing tensorflow, then create a separate workspace with python version compatible with tensor flow:
For Tensorflow - Its compatible with python=3.6
===============================================

(base) C:\Users\XXXX>conda create -n venv pip python=3.6
(base) C:\Users\XXXX>conda activate venv
(venv) C:\Users\XXXX>pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/windows/cpu/tensorflow-1.13.1-cp36-cp36m-win_amd64.whl


Step 5: Everytime [ To start jupyterlab ]
conda activate jlab
jupyter lab





