# 🚀 How to Run Silent Learn - ISL Detection App

## Quick Start Guide

### Step 1: Start the Python ML Backend

1. **Open a new terminal** in VS Code (Terminal → New Terminal)
2. **Navigate to ml-backend folder:**
   ```bash
   cd ml-backend
   ```
3. **Activate the virtual environment:**
   ```bash
   .\venv\Scripts\activate
   ```
4. **Run the backend:**
   ```bash
   python app.py
   ```
5. **You should see:**
   ```
   ✓ Hand landmarker initialized
   ✓ Model loaded from D:\workspace...\models\isl_model.h5
   ✓ Loaded 35 labels: ['1', '2', '3', ..., 'Z']
   INFO: Uvicorn running on http://0.0.0.0:8000
   ```

### Step 2: Start the Next.js Frontend

1. **Open another new terminal** (keep the first one running!)
2. **Make sure you're in the project root:**
   ```bash
   # You should be in: workspace-7ee831a2-f168-4613-8398-3c71653f2184
   ```
3. **Run the frontend:**
   ```bash
   npm run dev
   ```
4. **You should see:**
   ```
   ✓ Ready in 2s
   - Local: http://localhost:3000
   ```

### Step 3: Open the App

1. **Open your browser** and go to: **http://localhost:3000**
2. **Navigate to Sign Detection** (from the dashboard or menu)
3. **Click "Start Camera"** and show hand signs!

---

## 🎯 Using the App

### Sign Detection Features:
- **Free Practice** - Detect any sign you show
- **Guided Mode** - Learn specific signs with tips
- **Quiz Mode** - Test your skills and earn points

### Tips for Best Results:
- ✅ Good lighting (face a window or light source)
- ✅ Plain background (avoid clutter behind your hand)
- ✅ Show your hand clearly to the camera
- ✅ Hold the sign steady for 1-2 seconds
- ✅ Keep your hand in the center of the frame

---

## 🛑 How to Stop the Servers

### Stop Backend:
- Go to the terminal running `python app.py`
- Press **Ctrl + C**

### Stop Frontend:
- Go to the terminal running `npm run dev`
- Press **Ctrl + C**

---

## 🔧 Troubleshooting

### Backend won't start?
```bash
# Make sure you're in ml-backend folder
cd ml-backend

# Activate virtual environment
.\venv\Scripts\activate

# Check if dependencies are installed
pip list | findstr tensorflow
```

### Frontend won't start?
```bash
# Make sure dependencies are installed
npm install

# Clear cache if needed
Remove-Item -Recurse -Force .next
npm run dev
```

### Port already in use?
```bash
# Find and kill process on port 3000
netstat -ano | findstr :3000
Stop-Process -Id <PID> -Force

# Find and kill process on port 8000
netstat -ano | findstr :8000
Stop-Process -Id <PID> -Force
```

---

## 📊 Model Training (Optional)

If you want to retrain the model with new data:

```bash
cd ml-backend
.\venv\Scripts\activate
python train.py --data data/data --epochs 50 --batch-size 32 --limit 0
```

**Parameters:**
- `--epochs 50` - Number of training iterations (more = better accuracy, longer time)
- `--batch-size 32` - Training batch size
- `--limit 0` - Use ALL images (set to a number like 200 for faster training)

---

## 📁 Project Structure

```
workspace/
├── src/                          # Next.js frontend
│   ├── app/                      # Pages and routes
│   ├── components/               # React components
│   │   └── sign/
│   │       └── SignDetection.tsx # Main sign detection component
│   └── lib/                      # Utilities
│
├── ml-backend/                   # Python ML backend
│   ├── app.py                    # FastAPI server
│   ├── train.py                  # Model training script
│   ├── models/
│   │   ├── isl_model.h5         # Trained model
│   │   └── labels.json          # Class labels
│   ├── data/
│   │   ├── hand_landmarker.task # MediaPipe model
│   │   └── data/                # Training images (A-Z, 1-9)
│   └── venv/                    # Python virtual environment
│
└── package.json                  # Frontend dependencies
```

---

## ✨ Features

- 🤟 **Real-time ISL Detection** - 26 letters + 9 numbers
- 📸 **Live Camera Feed** - Instant predictions
- 🎯 **Quiz Mode** - Test and improve your skills
- 📊 **Progress Tracking** - See your learning journey
- 🎨 **Beautiful UI** - Modern, accessible design
- 🚀 **Fast & Accurate** - Trained on 42,000+ images

---

Made with ❤️ for Deaf Students in India 🤟
