# Real-Time Image Classification (CNN + OpenCV)

Webcam-based object recognition using a pre-trained **MobileNetV2** CNN (ImageNet weights). Each frame is captured with OpenCV, preprocessed (BGR→RGB, resize to 224×224, normalization), classified, and the top prediction with its confidence is drawn on the live video.

## Run
```bash
pip install -r requirements.txt
python realtime_image_classification.py     # press q to quit
```

## Tech stack
Python · TensorFlow / Keras · OpenCV · NumPy

## Author

**Aditya Namdeo Parit** · B.Tech CSE (Hons. AI & ML), KIT's College of Engineering, Kolhapur  
GitHub: [Adityaparit02](https://github.com/Adityaparit02) · LinkedIn: [aditya-parit-3702a4232](https://www.linkedin.com/in/aditya-parit-3702a4232)
