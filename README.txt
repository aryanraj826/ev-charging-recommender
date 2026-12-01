Smart EV Charging Station Recommendation System - Phase-I Prototype

RUN LOCALLY
 Windows : double-click start-windows.bat
 Mac/Linux: ./start-mac-linux.sh
 Manual   : python -m http.server 8000   (inside this folder)
 Then open: http://localhost:8000/
 (Python 3 must be installed. You can also just double-click index.html.)

SCREENS
 Login -> Dashboard (battery, location, time) -> Nearby stations (map)
 -> Station details (wait, demand chart, price) -> Recommendation -> How it works

NOTE: stations, sensor data and prices are simulated; the arrival forecast is a
rule-based baseline, not a trained ML model.
