Weapon Threat Detection

A customized image annotation tool based on LabelImg
, adapted for preparing image datasets for a weapon-threat detection project.

The project provides an easy-to-use graphical interface for annotating images and supports a custom set of object classes relevant to the detection task.

Classes

The current annotation classes are:

handgun
knife
purse
smartphone

These classes are configured in:

data/predefined_classes.txt

Features
Graphical image annotation interface
Bounding-box annotation
Custom object classes for the weapon-threat detection dataset
YOLO/Pascal VOC annotation support inherited from LabelImg
Python-based desktop application
Custom dependency configuration
Tech Stack
Python
PyQt5
lxml
LabelImg
YOLO/Pascal VOC annotation formats
Installation
1. Clone the repository
git clone https://github.com/siddhanta2dhital-coder/Weapon_Threat_Detection.git
cd Weapon_Threat_Detection

2. Create a virtual environment

macOS/Linux:

python3 -m venv myenv
source myenv/bin/activate


Windows:

python -m venv myenv
myenv\Scripts\activate

3. Install dependencies
pip install -r requirements/requirements.txt


If the requirements.txt file is not found, check the requirements directory and make sure you are running the command from the project root.

Running the Application

From the project directory:

python labelImg.py


If your system requires the Python 3 command:

python3 labelImg.py


The LabelImg graphical interface should open.

Using the Annotation Tool
Open the application.
Select the directory containing your images.
Select the output/annotation directory.
Choose the appropriate annotation format.
Draw bounding boxes around objects.
Assign one of the configured classes:
handgun
knife
purse
smartphone
Save the annotations.

The resulting annotations can then be used as part of a dataset preparation pipeline for an object-detection model.

Project Structure
Weapon_Threat_Detection/
│
├── data/
│   └── predefined_classes.txt
│
├── demo/
├── libs/
├── requirements/
│   └── requirements.txt
├── resources/
├── tests/
├── tools/
│
├── labelImg.py
├── setup.py
├── setup.cfg
├── README.md
└── LICENSE

Dataset Preparation

This repository focuses primarily on the image annotation stage of the weapon-threat detection pipeline.

The annotated images can subsequently be used to train an object-detection model.

A typical workflow is:

Images
   ↓
Image Annotation
   ↓
Bounding Boxes + Class Labels
   ↓
Dataset Preparation
   ↓
Model Training
   ↓
Weapon Threat Detection

Future Improvements

Potential future improvements include:

Add additional threat-related classes
Integrate an automated dataset conversion pipeline
Add dataset validation tools
Integrate YOLO training
Add model inference functionality
Add real-time camera detection
Improve the user interface for the specific detection workflow
Add evaluation metrics and testing utilities
Attribution

This project is based on LabelImg, an open-source graphical image annotation tool.

Original project:

https://github.com/HumanSignal/labelImg

The original project's license and attribution information are retained in this repository.

This repository contains customizations made for the Weapon Threat Detection dataset annotation workflow.

License

See the LICENSE file for the applicable license information.
