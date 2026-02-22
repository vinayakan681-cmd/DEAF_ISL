# 🖐️ Hand Skeleton Visualization Guide

## What is the Skeleton Feature?

The **Hand Skeleton Visualization** displays **21 MediaPipe hand landmark points** overlaid on your camera feed in real-time. This helps you:

- ✅ See exactly where your hand is being detected
- ✅ Understand which finger joints the AI is tracking
- ✅ Debug why certain signs might not be detected correctly
- ✅ Learn proper hand positioning for better accuracy

---

## 🎯 How to Use It

### Step 1: Start the Application

Make sure both servers are running:

**Terminal 1 - Backend:**
```powershell
cd ml-backend; .\venv\Scripts\Activate.ps1; python app.py
```

**Terminal 2 - Frontend:**
```powershell
npm run dev
```

### Step 2: Open Sign Detection

1. Go to `http://localhost:3000`
2. Navigate to **Sign Detection** page
3. Click **"Start Camera"**

### Step 3: Enable Skeleton Visualization

Click the **"Show Skeleton"** button below the camera feed.

---

## 📍 Understanding the 21 Hand Landmarks

MediaPipe detects **21 key points** on your hand:

### Color Coding:
- 🔴 **Red** - Wrist (landmark 0)
- 🟢 **Green** - Fingertips (landmarks 4, 8, 12, 16, 20)
- 🔵 **Blue** - Finger joints (all other landmarks)
- 🟣 **Purple lines** - Connections between landmarks (bones)

### Hand Landmark Map:

```
Thumb:      0 → 1 → 2 → 3 → 4 (tip)
Index:      0 → 5 → 6 → 7 → 8 (tip)
Middle:     0 → 9 → 10 → 11 → 12 (tip)
Ring:       0 → 13 → 14 → 15 → 16 (tip)
Pinky:      0 → 17 → 18 → 19 → 20 (tip)
```

**Landmark 0** is the wrist, and all fingers branch from there.

---

## 🎨 Visual Features

### What You'll See:

1. **Purple Lines** - Connect the landmarks to show the "bones" of your hand
2. **Colored Dots** - Show the exact position of each joint
3. **White Borders** - Make the dots stand out against any background
4. **Mirrored View** - The skeleton matches the mirrored camera feed

### Example:
When you make a fist:
- All fingertips (green dots) will be close to the wrist (red dot)
- The joints (blue dots) will be bent

When you open your hand:
- All fingertips will be far from the wrist
- The joints will be in a straight line

---

## 💡 Tips for Best Results

### ✅ DO:
- Use good lighting (face a window or light)
- Keep your hand in the center of the frame
- Use a plain background
- Show your full hand (all 5 fingers visible)
- Hold signs steady for 1-2 seconds

### ❌ DON'T:
- Cover your hand with objects
- Use cluttered backgrounds
- Move too quickly
- Show only part of your hand
- Use in very dark environments

---

## 🔧 Troubleshooting

### Skeleton Not Showing?

1. **Check if landmarks are being detected:**
   - Open browser console (F12)
   - Look for messages like "Received landmarks: 21 points"
   - If you see "No landmarks in response", the backend isn't detecting your hand

2. **Make sure backend is running:**
   - Check Terminal 1 for `INFO: Uvicorn running on http://0.0.0.0:8000`
   - If not running, restart with: `cd ml-backend; .\venv\Scripts\Activate.ps1; python app.py`

3. **Improve hand detection:**
   - Better lighting
   - Clearer background
   - Show full hand to camera
   - Move hand to center of frame

### Skeleton Looks Wrong?

- The skeleton should match your hand movements exactly
- If it's jittery, hold your hand more steady
- If it's offset, make sure your hand is fully visible

---

## 🎓 Learning with the Skeleton

### Practice Mode:
1. Turn on skeleton visualization
2. Try making different ISL letters
3. Watch how the landmarks move
4. Compare with the letter descriptions

### Example - Letter "A":
- Make a fist with thumb on the side
- You should see:
  - All fingertips (green) close together
  - Thumb (landmarks 1-4) on the side
  - Wrist (red) at the base

### Example - Letter "V":
- Make a peace sign
- You should see:
  - Index and middle fingertips (green) far apart
  - Ring and pinky fingertips close to wrist
  - Clear V shape in the purple lines

---

## 🚀 Advanced Features

The skeleton data is used by the ML model to:
- Extract 63 features (21 landmarks × 3 coordinates: x, y, z)
- Normalize positions relative to the wrist
- Predict which ISL letter you're showing

This is why proper hand positioning matters - the model is literally looking at the geometry of your hand!

---

## 📊 Technical Details

- **Landmarks**: 21 points per hand
- **Coordinates**: Each point has x, y, z (3D position)
- **Normalization**: Positions are relative to wrist (landmark 0)
- **Update Rate**: ~1 prediction per second
- **Accuracy**: Depends on lighting, background, and hand visibility

---

Made with ❤️ for ISL learners 🤟
