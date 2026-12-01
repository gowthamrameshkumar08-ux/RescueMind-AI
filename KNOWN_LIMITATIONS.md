# RESCUEMIND AI — Known Limitations & Configuration Dependencies

1. **Optional Cloud API Keys:** `.env` is not pre-populated with secrets. Without `GEMINI_API_KEY`, Agent 2, Agent 5, and general voice queries use deterministic local fallbacks. Without `GOOGLE_MAPS_API_KEY` / `VITE_GOOGLE_MAPS_BROWSER_KEY`, the map uses OpenStreetMap/React-Leaflet and routing uses the mission's local road graph.
2. **Optional YOLO Weights:** Without `ultralytics` and a valid `YOLO_WEIGHTS_PATH`, Agent 1 uses OpenCV HOG pedestrian + contour geometry + HSV flood segmentation and marks structural boxes as candidates (`OpenCV-Fallback`).
3. **Flat-Ground Pinhole Georeferencing:** `pixel_to_ground_latlon` assumes locally flat terrain relative to UAV altitude; missing GNSS/altitude yields `null` coordinates rather than fabricated positions.
4. **Rule-Based Models:** Predictive Flood Intelligence and Multi-Disaster Simulation use rule-based calculations on synthetic/user-provided inputs (`SIMULATED` / `PREDICTED`), not live weather agency forecasts.
5. **Browser Speech Recognition:** Live microphone input relies on `SpeechRecognition` / `webkitSpeechRecognition` (Chromium/Edge/Chrome); text input and quick command presets work in all browsers.
6. **Offline PWA:** Service Worker + IndexedDB cache app assets, missions, report summaries, and offline road updates, while cloud Gemini and live Maps APIs remain unavailable offline.
