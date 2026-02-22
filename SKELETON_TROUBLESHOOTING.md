# 🔧 Skeleton Visualization Troubleshooting

## Quick Checklist

1. **Open Browser Console** (F12 or Right-click → Inspect → Console tab)

2. **Start Camera** and **Click "Show Skeleton"** button

3. **Show your hand** to the camera

4. **Check Console Logs** - You should see:
   ```
   Received landmarks: 21 points
   Draw effect triggered: {showSkeleton: true, hasLandmarks: true, hasCanvas: true}
   Drawing skeleton with 21 landmarks
   ```

## Common Issues & Fixes

### Issue 1: "No landmarks in response"
**Problem**: Backend isn't detecting your hand  
**Fix**:
- Ensure good lighting
- Show full hand to camera
- Remove background clutter
- Move hand closer/farther

### Issue 2: "Draw effect triggered: {showSkeleton: true, hasLandmarks: false}"
**Problem**: Landmarks not being stored  
**Fix**:
- Wait for a prediction to happen (1 second after showing hand)
- Check backend terminal for errors
- Restart both servers

### Issue 3: Canvas not visible
**Problem**: CSS or z-index issue  
**Fix**:
- Check browser console for errors
- Try refreshing the page (Ctrl+R)
- Clear browser cache (Ctrl+Shift+R)

### Issue 4: Skeleton appears but looks wrong
**Problem**: Coordinate scaling issue  
**Fix**:
- This is normal if hand is partially out of frame
- Ensure entire hand is visible
- Check lighting conditions

## Debug Steps

### Step 1: Check Backend
Open backend terminal and look for:
```
INFO: 127.0.0.1:xxxxx - "POST /predict HTTP/1.1" 200 OK
```
This means predictions are working.

### Step 2: Check Frontend Console
Press F12 and look for:
- Any red errors?
- "Received landmarks" messages?
- "Drawing skeleton" messages?

### Step 3: Check Button State
The "Show Skeleton" button should be:
- **Green background** when active
- **Blue** when inactive

### Step 4: Verify Hand Detection
In the detection results card, you should see:
- Predicted letter
- Confidence percentage
- This means hand is being detected

## Manual Test

1. Open http://localhost:3000
2. Go to Sign Detection
3. Open browser console (F12)
4. Start camera
5. Click "Show Skeleton" (should turn green)
6. Show hand sign
7. Wait 1-2 seconds
8. Check console for logs

## Expected Behavior

When working correctly:
1. Show hand → Backend detects 21 landmarks
2. Frontend receives landmarks → Console shows "Received landmarks: 21 points"
3. Drawing function triggers → Console shows "Drawing skeleton with 21 landmarks"
4. Canvas overlay appears with purple lines and colored dots

## If Still Not Working

### Quick Fix: Restart Everything
```bash
# Stop both servers (Ctrl+C in each terminal)

# Terminal 1: Backend
cd ml-backend
.\venv\Scripts\activate
python app.py

# Terminal 2: Frontend
npm run dev
```

Then:
1. Clear browser cache (Ctrl+Shift+R)
2. Go to http://localhost:3000
3. Try again

### Check for Errors
Look in browser console for:
- TypeScript errors
- Network errors (red in Network tab)
- React errors

## Still Having Issues?

Share the console output and I'll help debug!

Common console messages and what they mean:
- ✅ "Received landmarks: 21 points" = Backend working
- ✅ "Drawing skeleton with 21 landmarks" = Drawing working
- ❌ "No landmarks in response" = Hand not detected
- ❌ "No video element" = Camera issue

---

**Pro Tip**: Keep the console open while testing to see real-time feedback!
