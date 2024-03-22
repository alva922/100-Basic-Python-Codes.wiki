[Setting Up Your Environment](https://newdigitals.org/2024/02/24/100-basic-python-codes/#setting-up-your-environment)
Setting working directory YOURPATH
import os
os.chdir('YOURPATH')    # Set working directory
os. getcwd()
You’ll need [pandas](https://pandas.pydata.org/) and other Python libraries, which you can install with [pip](https://realpython.com/what-is-pip/)
<html>
<body>
<!--StartFragment-->
python3 -m pip install requests pandas matplotlib
--


<!--EndFragment-->
</body>
</html>
Within the [Jupyter notebook](https://jupyter.org/), this command looks as follows
!pip install requests pandas matplotlib

You can also use the [Conda](https://docs.conda.io/en/latest/) package manager
conda install requests pandas matplotlib
Since we’re using the [Anaconda](https://www.anaconda.com/) distribution, then you’re good to go! Anaconda already comes with pandas and Jupyter notebook installed.

