Welcome to the costia wiki!
***

**Setup Instructions**
1. Costia requires Python. If Python is not already installed on your computer, you can download it here: [https://www.python.org/downloads/](https://www.python.org/downloads/) 
2. We recommend using a virtual environment to manage this program's Python module dependencies. For the purposes of this tutorial, we will be using Anaconda. The download is free on Anaconda's website: [https://www.anaconda.com/](https://www.anaconda.com/). For instructions on Anaconda, consult the Conda documentation [here](https://conda.io/projects/conda/en/latest/index.html)
2. Install Git if it is not already installed on your computer. The download page can be found [here](https://git-scm.com/downloads).
3. Download Costia's source code. You can clone the repository with Git or download it directly from our GitHub page. To download from Github, navigate to the main directory and click on the "Code" button. Select "Download ZIP" from the dropdown menu. You can then extract the ZIP file and access the source code.
4. Download Costia's M-RCNN weights, found here: [https://github.com/AnthroHydro/costia/releases/tag/v](https://github.com/AnthroHydro/costia/releases/tag/v) You can then extract the ZIP files.
5. Move the M-RCNN files to the correct place.
Transfer the unzipped M-RCNN files to detector/models/logs.
Make a new subfolder in logs, titled tacoplus.
Move the mask_rcnn_taco_plus_0100 file to tacoplus.
Make a new subfolder in logs, titled tacoscratch.
Move mask_rcnn_taco_scratch_0100 to tacoscratch.
6. Create a virtual environment in Anaconda with Python 3.6. Open the Anaconda Prompt terminal, enter the command
"conda create -n costia python=3.6"
and you will create an environment called costia. Activate it with the command
"conda activate costia"
7. Install the required python packages, listed in [requirements.txt](https://github.com/AnthroHydro/costia/blob/main/requirements.txt), in your virtual environment.
To install a package in your conda environment, in the terminal type "conda install " followed by the package name.
conda install will not work for opencv_python, sahi, norfair, or kivy. Instead use "pip install opencv-python==4.3.0.38", "pip install sahi", "pip install norfair", and "pip install kivy" respectively. In addition, be sure to install opencv-python before sahi to avoid any errors.
8. To install pycocotools, use "pip install git+https://github.com/philferriere/cocoapi.git#subdirectory=PythonAPI" You will need Microsoft Visual C++ 14.0 or greater. This can be obtained by adding Visual C++ Build Tools to Microsoft Visual Studio. If you need to install Visual Studio, download it [here](https://visualstudio.microsoft.com/downloads/)