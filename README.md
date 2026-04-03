# Car Damage Detection using Deep Learning

1. This project is a car classification web app built using **Streamlit** and **Pytorch** it allows users to upload an image of a car and describes the condition of the car.

2. The model is trained on third quarter front and rare view hence the picture should capture the third quarter front or rare view of a car.

![app](App_screenshot.png)

## ✨ Features

- 📤 Drag & drop or upload car images
- 🤖 Deep Learning powered prediction
- ⚡ Fast and simple UI using Streamlit
- 🎯 Multi-class damage classification
- 🧠 Transfer learning using ResNet50


##  🔮Model Details

- **Architecture:** ResNet50 (Transfer Learning)
- **Dataset Size:** ~1700 images
- **Number of Classes:** 6

### 📊 Classes:
1. Front Normal  
2. Front Crushed  
3. Front Breakage  
4. Rear Normal  
5. Rear Crushed  
6. Rear Breakage

- **Validation Accuracy:** ~80%

## ⚙️ Setup Instructions

### 1️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Run the Streamlit App
```bash
cd Streamlit_App
streamlit run app.py
```

# 🚀 Usage
- Upload an image of a car
- Make sure it is a front or rear third-quarter view
- The model will predict the damage type

# ⚠️ Limitations
- Works best on specific viewing angles (front/rear 3rd quarter)
- Performance may drop on blurry or low-quality images

