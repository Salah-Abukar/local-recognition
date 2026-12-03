# LocalRecognition

A browser app that recognizes **faces, fruit, hands and gestures** live from your webcam, using small AI models that run **entirely on your own computer**. No server, no cloud API, no LLM. Your video never leaves the browser.

Built for the AI-driven products hackathon.

## What it does

| Feature | How it works | Model |
|---|---|---|
| Object detection with boxes (person, banana, apple, orange) | Draws a box and label around each object | COCO-SSD (TensorFlow.js) |
| Far-away vehicles | Cars, trucks, buses, motorcycles and bicycles, including small distant ones (orange boxes), by scanning zoomed-in parts of the picture | COCO-SSD on 4 enlarged tiles |
| Distance estimate | Shows "~1.2 m" next to faces, people and vehicles, from their size in the picture. Press "Calibrate distance" once per camera for better numbers | Typical real sizes + camera focal length |
| Vehicle count and speed | Gives each car an identity across frames and counts it once. A rough speed in km/h (or "stopped") comes from its size in the picture | YOLOv10-nano (falls back to COCO-SSD) + nearest-box tracking |
| Speed trap (accurate) | Click two lines across the road and type the real distance between them. Each car's speed is that distance divided by the time between the lines (typically within about 5%), and every car crossing is counted once per direction | Line-crossing with interpolated timing |
| Other fruit (strawberry, lemon, pineapple, pomegranate, fig…) | Names fruit found in the whole frame | MobileNet v2 (TensorFlow.js) |
| Face recognition | Turns each face into 128 numbers and compares them to saved faces | face-api.js (SSD MobileNet + landmarks + recognition net) |
| Talking detector | Shows "🗣️ talking" next to a face whose mouth keeps opening and closing | Face landmarks (lip gap over 1 second) |
| Hand tracking and finger counting | Finds 21 points per hand, counts which fingers are up | MediaPipe Hand Landmarker |
| Gesture reactions | 👍 "Nice!", ✌️ "Peace!", ✊ "Power!", 🖕 | Rules on top of the hand points |
| Rock-paper-scissors | Countdown, reads your hand, plays against the computer | Hand points + random choice |
| Talking | Greets known people and announces fruit and gestures | Browser speech synthesis |

## Run it

**What you need:** a computer with a webcam, Python 3 (already on most Macs and Linux machines), **Chrome or Edge**, and internet for the first load.

1. Download or clone this repo and open a terminal in its folder.
2. Start a small local server (the camera does not work if you just double-click the file):

   ```
   python3 -m http.server 8000
   ```

3. Open <http://localhost:8000> in Chrome or Edge and click **Allow** when it asks for the camera.
4. Wait a few seconds for the models to load. Stop the server with `Ctrl+C`.

No installs, no build step and no API keys. If the port is busy, use another one, for example `python3 -m http.server 8080`.

The models and libraries are downloaded from a CDN the first time the page loads, so you need internet at that point. Loading takes a few seconds.

## Privacy

- All recognition runs in your browser. Video and faces are never uploaded.
- Saved faces are stored as numbers (not photos) in your browser's `localStorage`. "Forget all" deletes them.
- Only register people who agree to it.

## Demo script (about 2 minutes)

1. **Intro (10 s):** "This is an AI app that sees and reacts to you in real time. It uses small models that run on this laptop, with no cloud and no big LLM."
2. **Objects (20 s):** Hold up a banana. A yellow box and "🍌 banana" appear. Then an orange, then a strawberry or lemon. Say: "Different small models cover different things."
3. **Faces (30 s):** Type your name, click **Remember my face**, move your head a little while it saves. Turn **Voice on**. Move out of view and back in. It says "Hello <name>!". Show a colleague: they are labelled "Unknown".
4. **Hands (20 s):** Show 1 to 5 fingers and the count updates. Do 👍, ✌️ and ✊ for emoji reactions.
5. **Game (30 s):** Click **Rock-paper-scissors**, play a round, let the audience try.
6. **Close (10 s):** "Everything ran on-device, so it is private, fast and free to run. The same idea could power accessibility tools, smart kitchens or interactive learning."

## Tips for a smooth demo

- Good, even lighting on your face and hands.
- Keep one object in view at a time for fruit.
- Register your face from slightly different angles.
- Test on the demo machine and network beforehand, because the first load needs internet.
- Use Chrome or Edge.
- Use the dropdown under the video to switch camera. A Mac (macOS Ventura or newer, same Apple ID) lists a nearby iPhone as a camera too.

## Limits

- Object detection covers banana, apple and orange with boxes, and a handful of other fruit by name only.
- Face matching gets less reliable with many people (about 5 to 20 works well). Tune `FACE_MATCH` in `index.html` to make it stricter or looser.
- Thumb detection is the least reliable finger.
- Vehicle speed without a speed trap is a rough size-based guess (20–30% off). Use the speed trap for real numbers. It needs a fixed camera and a measured distance, and it is not certified for enforcement.
- Vehicle detection uses YOLOv10 (from the `onnx-community/yolov10n` model), which is AGPL-3.0 licensed. Check the licence before reusing it in a product.

## Tech

Plain HTML and JavaScript in a single file, `index.html`. TensorFlow.js, COCO-SSD, MobileNet, face-api.js (`@vladmandic/face-api`) and MediaPipe Tasks Vision, all loaded from jsDelivr.
