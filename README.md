# Real-Time Pose Estimation and Squat Counter

Counts squats using MediaPipe Pose and the knee angle.

## Run
pip install -r requirements.txt
python squat_counter.py --model pose_landmarker_lite.task
python app.py   (web version at http://localhost:5000)

## Benchmark
python benchmark_models.py --video clip.mp4 --models pose_landmarker_lite.task pose_landmarker_full.task --widths 320 480 640
