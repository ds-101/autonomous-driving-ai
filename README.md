Autonomous Vehicle Perception:

Welcome to my Autonomous Vehicle Perception repository! This project focuses on developing and experimenting with real-time Computer Vision and AI models essential for self-driving cars—specifically 2D Object Detection and Monocular Depth Estimation.

Projects Included--------------------------------------------------------------------------------------------------------------------------


1. Real-Time Object Detection (Autonomous_Vehicle_v1.ipynb)

• Objective: Identify and localize road participants (vehicles, pedestrians, buses, etc.) in real-time from a single camera feed.
• Model Used: Ultralytics YOLOv8n
• Key Features:
	• Bounding box prediction with class labels and confidence scores.
	• Fast inference suitable for autonomous driving perception pipelines.

2. Monocular Depth Estimation (YOLO26_Depth_Estimation.ipynb)

• Objective: Estimate per-pixel real-world metric distance (in meters) from a single RGB image without expensive LiDAR or stereo cameras.
• Model Used: Ultralytics YOLO26n-depth
• Key Features:
	• Generates dense metric depth maps (2.05m to 14.97m on test street scenes).
	• Ultra-fast inference speed (~20.4ms per frame on GPU).
	• Visualizes spatial distance using colorized heatmaps (plasma).

Tech Stack & Environment-------------------------------------------------------------------------------------------------------------------

• Language: Python
• Deep Learning & Vision: PyTorch, Ultralytics YOLO
• Visualization: Matplotlib, IPython Display
• Compute Environment: Google Colab (NVIDIA T4 GPU)

How to Run---------------------------------------------------------------------------------------------------------------------------------

1. Click on any .ipynb notebook file in this repository.
2. Click the "Open in Colab" badge (or upload the notebook to Google Colab).
3. Select Runtime > Change runtime type > T4 GPU.
4. Run the cells sequentially to install dependencies and test the models.

Future Roadmap-----------------------------------------------------------------------------------------------------------------------------

• Combine 2D Object Detection + Depth Estimation for 3D bounding box approximation.
• Test and fine-tune models on unstructured traffic datasets (e.g., rickshaws, auto-rickshaws, and dense urban roads).
• Contribute to open-source autonomous driving frameworks.
