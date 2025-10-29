#  What I Have Read and What Could Be Useful for My Paper

## 1. **DEFACTO Project – FH Aachen**
- Uses **Gazebo**, **ROS**, and a **Python-based testing pipeline** – very similar to my Bachelor project.  
- Demonstrates **modular sensor deployment** and **automated testing workflows**.  
- Strong reference for pipeline design and integration of simulation with CI/CD (DevOps) for autonomous rail systems.

---

## 2. **Related Works from the REAKT Group**

### 2.1 **A Digital Twin for Single-Track Transfer Traffic – Kevin Ebsen (MT)**
**Key References from Ebsen’s Work**
- *Carla*: simulation framework focused on realism and AI training.  
- *RailAIxs*: dataset and AI-based perception for railway scenarios.  
- *Ghaboura et al. (2023)* — *Digital Twin for Railway: A Comprehensive Survey*  
  - Physical and 3D model definitions.  
  - 6D model concept → interesting idea for **modular simulation extensions**.  
  - Differentiates **numerical vs. real-time simulation**.  
  - Provides architectural taxonomy for data integration and feedback loops.  

**Summary Comparison**
> Ebsen (2025) implemented a Digital Twin for the REAKT single-track transfer concept using Unreal Engine.  
> His focus: **traffic coordination and visualization** for human understanding.  
> My focus: **perception and sensor fusion** evaluation using **ROS 2 + Gazebo** for reproducible Software-in-the-Loop (SIL) testing.  
> Ebsen used WebSocket & HTTP APIs for data exchange; I’ll use **ROS 2 middleware** for real-time streaming and automated evaluation.  
> Unreal emphasizes *visual realism*, while my work prioritizes *functional realism* and *sensor reproducibility*.

---

### 2.2 **Multi-Platform Testing Framework for Autonomous Train Operation – Nike Marie Pulow (BT)**

Pulow’s work mainly concerns **controller abstraction** and **multi-platform testing** 
While I focus only on SIL, several ideas are transferable.

#### 1. Controller–Simulator Interface Design
- Pulow defines a **JSON-schema interface** between the controller and adaptor.  
- I can reuse this idea in **ROS 2** for consistent message formats:  
  - Separate *command* and *monitoring* messages (timestamp, type, mode).  
  - Enables **structured logging and replayable experiments** for systematic evaluation.

#### 2. Abstraction of Hardware via Adaptation Layer
- Her *Adaption Layer* concept mirrors **sensor abstraction in Gazebo**:  
  - Each virtual sensor can have a wrapper node for scaling, noise, or data conversion.  
  - Keeps fusion and evaluation nodes independent from sensor implementation.  
  - Ensures compatibility if the same ROS graph is later used on physical hardware.

#### 3. Emulated Data as a Backup Strategy
- “Emulating missing feedback” (Ch. 4.2.1) can serve as a **fallback** concept:  
  - Inject synthetic sensor data when Gazebo plugins can’t produce certain signals (e.g., GPS noise, radar echoes).  
  - Use as a *robust testing technique*, not a core feature.

#### 4. Latency Measurement Method
- Her latency evaluation (Adaptor ≈ 0.6 ms) shows how to quantify middleware overhead.  
- In my SIL evaluation, I can measure:  
  - **End-to-end latency** (sensor → fusion → output).  
  - **Real-Time Factor (RTF)** = `simulation_speed / wall_time`.  
- Demonstrates real-time feasibility and helps benchmark performance.

---

### 2.3 **AI-Based Obstacle Detection for Autonomous Train Control Using Image Recognition – Lorenz Maria Tiedemann (BT)**

####  Integration & Evaluation Concept Summary

##### (a) Rail Segmentation Strategy
- Tiedemann used **single-class YOLO segmentation** (RailSem19) for simplicity.  
- I can **generate a synthetic RailSem-like dataset** directly in **Gazebo**:  
  - Render segmentation masks automatically.  
  - Use YOLO-compatible data formats.  
  - Zero manual labeling, fully reproducible datasets.

---

##### (b) Scoring Mechanism
- His **Rail Score + Obstacle Score → Overall Score** system is adaptable for my SIL pipeline.  
  - *Rail Score* = % of correctly detected track surface.  
  - *Obstacle Score* = distance / velocity / intersection metrics from multiple sensors.  
  - Combine scores into a **weighted fusion metric**:
    ```text
    Overall_Score = weighted_max(Rail_Score, Obstacle_Score, Sensor_Confidence)
    ```
- Enables easy comparison across sensor setups.

---

##### (c) Real-Time Considerations
- His system achieved **~9 FPS** on real hardware.  
- In Gazebo, I can replicate similar benchmarks via:
  ```text
  RTF = simulation_speed / wall_time
  ```
- Ensures the SIL environment runs in real-time bounds.

---

##### (d) Evaluation Structure
- His evaluation metrics (Precision, Recall, F1, FPS) form an excellent **template** for my analysis.  
- I’ll adapt it to **simulation-based scenarios**:
  - Weather: fog, rain, lighting variations  
  - Obstacle types: humans, vehicles, debris  
  - Sensor setups: camera-only vs. fusion  

---

####  Implementation Plan – ROS 2 Perception Node

Run the detection as an independent **ROS 2 node** subscribing to the Gazebo camera feed.

**Steps**
1. **Add a camera** to the URDF/SDF and start Gazebo.  
2. **Bridge images to ROS 2**  
   ```bash
   ros_gz_bridge parameter_bridge      /camera/image_raw@sensor_msgs/msg/Image      /camera/camera_info@sensor_msgs/msg/CameraInfo
   ```
3. **Perception node (Python)**  
   - Subscribe using `image_transport` (QoS: SensorData).  
   - Run inference (`YOLOv11-seg`, `RT-DETR`, etc.) via PyTorch or TensorRT.  
   - Publish results:
     - `/detections` → `vision_msgs/Detection2DArray`  
     - `/rail_mask` → `sensor_msgs/Image` (debug)  
     - `/safety/overall_score` → `std_msgs/Float32`  
     - Visualization → `visualization_msgs/MarkerArray` or `/debug_annotated`  
4. **Visualize & Log**
   - Use **RViz2** for overlays.  
   - Record with `ros2 bag record` for metric analysis.  
5. **(Optional)** Run the node inside **Docker** (GPU passthrough).  

** Keep the node modular** — easy to extend with new metrics or sensor types without altering the simulation setup.

---

### 2.4 **An Autonomous Train Controller with Risk Analysis using STPA – Rasmus Niels Janssen (BT)**
- Focuses on **controller safety** using *System-Theoretic Process Analysis (STPA)* and *Safe Behavior Models (SBM)*.  
- Implements **AI danger-score interface (0–100)** and **mode switching** (*normal → degraded → emergency*).  
- Relevance for my SIL:
  - The *danger score* can serve as a **standardized signal** between perception output and control evaluation.  
  - His **modular control structure** (Operating / Drive / Navigation layers) informs the design of **ROS 2 node hierarchy**.  
  - The concept of **safety validation constraints** (no acceleration when obstacle probability > X) can be reused for automated scenario testing.  
- His hardware integration and full STPA modeling are beyond my SIL scope.

---



3.  Software-in-the-loop Testing for Autonomous Vehicles With Docker by Sarah Bhaskaran could help with docke Setup: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2022/EECS-2022-135.pdf but: 
On a MacOS Monterey containing the Apple M1
chip, ROS processes segfaulted and died, preventing the controllers from running. This bug affected running ROS nodes on the image pulled from osrf/ros. Based on GitHub posts, it seems to be a known effect of faulty qemu emulation when running x64 images on an ARM-based architecture. The only available strategy may be to wait for the OSRF to publish an image for arm64
4. Docker for Robotics: https://github.com/2b-t/docker-for-robotics
5. IEC 62425:2025 Railway applications - Communication, signalling and processing systems - Safety related electronic systems for signalling= Interesting that there are standards for signals (CENELEC EN 50126/50128/50129)
6. World builder that could be implemented:ASAM OpenSCENARIO defines the dynamic content of the world, for example, behavior of traffic participants and how these are expected to interact with each other and the environment.
7. Dataset: SynRailObs: A Synthetic Dataset for Obstacle Detection in Railway Scenarioshttps://arxiv.org/abs/2505.10784
8. RailSem19: A Dataset for Semantic Rail Scene Understandinghttps://github.com/pideyi1025/DeepLabV3Plus-RailSem19 ( not important, maybe when looking at image data)
9. https://github.com/LuigiFerraioli/ros2_gazebo_train/blob/main/README.md
10. Robust Artificial Intelligence-Aided Multimodal Rail-Obstacle Detection Method by Rail Track Topology Reconstruction
11. LiDAR-Camera joint obstacle detection algorithm for railway track area:https://www.sciencedirect.com/science/article/pii/S0957417425007110
12. https://www.mdpi.com/2076-3417/14/7/2795 Robust Artificial Intelligence-Aided Multimodal Rail-Obstacle Detection Method by Rail Track Topology Reconstruction
13. 
