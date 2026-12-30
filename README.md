# Retina-Vista: diabetic retinopathy detection

Upload a retinal photograph and a deep learning model grades the signs of diabetic retinopathy, then suggests a next step.

> A student research project. It is not a medical device and must not be used for diagnosis.

## How it works

1. **Prepare:** OpenCV resizes and normalises the image. Experiments also use the green channel and blood-vessel segmentation, where lesions stand out more.
2. **Classify:** a TensorFlow model picks one of five grades: No DR, Mild, Moderate, Severe or Proliferative DR.
3. **Explain:** a Flask web app shows the grade with a recommendation.

## Experiments

| Notebook | What it tries |
|:--|:--|
| [v1](Notebook/diabetic_retinopathy_v1.ipynb) | Transfer learning with ResNet50, VGG16 and InceptionV3 |
| [v2](Notebook/diabetic_retinopathy_v2.ipynb), [v3](Notebook/diabetic_retinopathy_v3.ipynb) | Further CNN training runs |
| [v4](Notebook/diabetic_retinopathy_v4.ipynb) | Compares green-channel, vessel-segmentation and combined models |

In v4 the green-channel model did best, with **72% accuracy**. Vessel segmentation alone reached 14% and the combined model 59%, so the simpler input won.

## Built with

Python, TensorFlow and Keras, OpenCV, scikit-learn, Flask

## Run it

```bash
git clone https://github.com/Shivrastogi004/Diabetic_Retinopathy_Detection_RETINA-VISTA.git
cd Diabetic_Retinopathy_Detection_RETINA-VISTA
pip install -r requirements.txt
```

Trained model files are not in this repository. Train one with the notebooks, set `model_path` and `UPLOAD_FOLDER` in `WEB_APPLICATION/app.py` to your own folders, then run `python WEB_APPLICATION/app.py`.

## Team

Built with teammates; see the [contributors](https://github.com/Shivrastogi004/Diabetic_Retinopathy_Detection_RETINA-VISTA/graphs/contributors).
