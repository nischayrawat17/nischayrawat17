Hi, I'm Nischay 👋

Mechanical Engineering student at Virginia Tech (Class of 2029), with a focus on robotics, embedded systems, and mechatronics. I like building things that exist at the intersection of physical hardware and software control.

## 🔧 What I Work With

* **CAD & Simulation:** SolidWorks, Fusion 360, MATLAB/Simulink, Gazebo
* **Robotics:** ROS2 (Humble), URDF/SDF, OpenCV, Stable-Baselines3, Gymnasium
* **Embedded:** Arduino (C/C++), sensor integration, motor control
* **Software:** Python, Git, Linux/WSL2
* **Interests:** Control systems, robotic manipulation, legged locomotion, digital twins

## 🚀 Projects

**Autonomous Warehouse Forklift (ROS2 + Gazebo)**
Built a full simulation from scratch: custom URDF forklift model, differential drive physics, 360° lidar obstacle avoidance, OpenCV pallet detection, and a custom ROS2 action server running bug-algorithm navigation with odometry heading correction. Deployed in the AWS RoboMaker warehouse environment.
`ROS2 Humble · Gazebo Classic · Python (rclpy) · OpenCV · URDF/SDF`

**Reinforcement Learning Navigation**
Extended the forklift with a learned navigation policy. Custom Gymnasium environment, PPO training via Stable-Baselines3, reward shaping with curriculum learning across obstacle stages, and deployment as a live ROS2 inference node. Debugged exploration collapse, lidar aliasing, and reward scaling to reach a 15+/20 episode success rate.
`Stable-Baselines3 · Gymnasium · PPO · ROS2`

**Cashew: A Robot Quadruped Sized to a Real Dog**
Designed a four-legged robot matched to the proportions of my Maltese. Five-bar linkage legs analyzed from scratch in Python: reachable workspace mapping, analytical inverse kinematics, and a Kutzbach mobility check that revealed the mechanism was underactuated as first drawn. Body modeled as a lofted shell in SolidWorks.
`SolidWorks · Python · NumPy · Kinematics`

**Digital Twins in Additive Manufacturing**
Undergraduate research under Prof. Pinar Acar at Virginia Tech. Built a layer-comparison pipeline for AM process monitoring using OpenCV, with background subtraction, perspective warping, and SSIM/RMSE metrics, later extended with AI-based segmentation and ECC alignment. Manuscript in preparation.
`Python · OpenCV · Image Processing`

**Self-Balancing Robot**
PID-controlled inverted pendulum. Chassis designed in CAD, control loop implemented in Arduino C++ with an MPU-6050 IMU and L298N driver, with the controller simulated in MATLAB/Simulink before hardware.
`Arduino C++ · MPU-6050 · MATLAB/Simulink`

## 🌱 Also

Founded **Nexus Innovation**, a student-run STEM organization that grew to support over 6,000 students.

## 📫 Connect

* LinkedIn: [linkedin.com/in/nischay-rawat](https://linkedin.com/in/nischay-rawat)
* Email: [nischay179@gmail.com](mailto:nischay179@gmail.com)
