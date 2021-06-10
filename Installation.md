# How to install SMARSLab

1. Log on to your raspberry pi
1. Clone the SMARS Lab github repository: `git clone https://www.github.com/kevinmcaleer/SMARSLab`
1. Change to the SMARSLab directory: `cd SMARSLab`
1. Install virtualenv: `pip install virtualenv` or `sudo apt-get install virtualenv`
1. Create a new virtual python environment: `python3 -m venv venv`
1. Activate the new python environment: `source venv/bin/activate`
1. Install the pre-requisites: `pip install -r requirements.txt`
1. Load SMARSLab: `python smarslab.py`
1. Open a web browser at: either `http://localhost:5000` or `http://raspberrypi-IP-ADDRESS:5000`
1. You will need to install the following python libraries for this to work: 
  - `sudo apt-get install python-smbus`
  - `sudo apt-get install i2c-tools`
1. Make sure I2C is enabled in the interfaces from the Raspberry Pi Configuration.