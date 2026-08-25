🔍 Weapon Threat Detection

A customized image annotation tool based on LabelImg
, adapted for preparing datasets for a weapon threat detection project.

This project provides a graphical interface for annotating images with bounding boxes and predefined object classes.

🎯 Project Classes

The current dataset annotation classes are:

Class	Description
handgun	Handgun/firearm object
knife	Knife or bladed object
purse	Purse/bag object
smartphone	Smartphone/mobile device

The classes are defined in:

data/predefined_classes.txt

✨ Features
🖼️ Graphical image annotation
📦 Bounding-box annotations
🎯 Custom predefined classes
🤖 YOLO annotation format support
📄 Pascal VOC annotation format support
🐍 Python-based application
🖥️ PyQt5 graphical interface
📊 Dataset preparation for object detection
🛠️ Technology Stack
Python
PyQt5
lxml
LabelImg
YOLO
Pascal VOC
📁 Project Structure
Weapon_Threat_Detection/
│
├── data/
│   └── predefined_classes.txt
│
├── demo/
├── libs/
├── readme/
├── requirements/
│   └── requirements.txt
├── resources/
├── tests/
├── tools/
│
├── labelImg.py
├── setup.py
├── setup.cfg
├── resources.qrc
├── LICENSE
└── README.md

🚀 Installation
1. Clone the repository
git clone https://github.com/siddhanta2dhital-coder/Weapon_Threat_Detection.git
cd Weapon_Threat_Detection

2. Create a virtual environment
macOS / Linux
python3 -m venv myenv
source myenv/bin/activate

Windows
python -m venv myenv
myenv\Scripts\activate

3. Install dependencies
pip install -r requirements/requirements.txt

▶️ Running the Application

Run:

python labelImg.py


On systems where Python 3 is explicitly configured as python3:

python3 labelImg.py


The LabelImg graphical interface should open.

🏷️ Image Annotation

The annotation workflow is:

Input Images
     │
     ▼
Open Image Directory
     │
     ▼
Draw Bounding Boxes
     │
     ▼
Assign Object Class
     │
     ▼
Save Annotation
     │
     ▼
Training Dataset


For the current project, the predefined classes are:

handgun
knife
purse
smartphone

🤖 YOLO Annotation

To prepare annotations for YOLO:

Open the application.
Open your image directory.
Select the YOLO annotation format.
Create bounding boxes around objects.
Assign the appropriate class.
Save the annotations.

The generated annotation files can then be used as part of an object-detection dataset.

📊 Dataset Preparation

This repository focuses on the annotation and dataset preparation stage of the weapon threat detection pipeline.

A typical machine-learning workflow is:

Images
   │
   ▼
Image Annotation
   │
   ▼
Bounding Boxes + Class Labels
   │
   ▼
Dataset Preparation
   │
   ▼
Model Training
   │
   ▼
Object Detection
   │
   ▼
Weapon Threat Detection

🔮 Future Improvements

Planned or possible improvements include:

 Add additional threat-related classes
 Integrate YOLO model training
 Add automated dataset conversion
 Add dataset validation
 Add model inference
 Add real-time camera detection
 Add detection confidence visualization
 Add evaluation metrics
 Improve the user interface for the detection workflow
📸 Screenshots

Add screenshots of the annotation interface here.

For example:

screenshots/
├── annotation-interface.png
├── handgun-annotation.png
└── dataset-example.png


Then they can be displayed in the README using:

![Annotation Interface](screenshots/annotation-interface.png)

📚 Based On LabelImg

This project is based on LabelImg, an open-source graphical image annotation tool.

Original project:

https://github.com/HumanSignal/labelImg

The original project and its license information are retained in this repository.

This repository contains customizations for the Weapon Threat Detection dataset annotation workflow.

📄 License

This project retains the applicable license from the original LabelImg project.

See LICENSE for details.

👨‍💻 Author

Siddhanta Dhital

GitHub:
https://github.com/siddhanta2dhital-coder