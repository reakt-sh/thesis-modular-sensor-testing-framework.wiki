### Containerized ROS 2 Jazzy + GUI (VNC/noVNC) — Dev Setup

This documents the reproducible Docker/Compose setup for our ROS 2 Jazzy development environment on an Apple Silicon (M-series) Mac. It includes RViz2, Gazebo (Harmonic), and a browser-based desktop via noVNC. Furthermore we are setting up a python environment to later work in for ROS nodes. These are developed locally using vs code and then deployed to the container.

### Overview
* Base image: ros:jazzy-ros-base (multi-arch, runs natively on arm64/M-series)
* Add-ons via apt: ros-jazzy-desktop-full, Gazebo Harmonic (gz), ROS↔Gazebo bridge (ros-jazzy-ros-gz)
* GUI: Xfce + TigerVNC + noVNC (open in browser at http://localhost:6080)
* Workspace mount: Host ros2_ws ↔ container /ws (two-way, live file updates)

### Repo layout
<pre>
Datatrain_ws/
├─ docker/
│  ├─ Dockerfile
│  ├─ docker-compose.yml
│  └─ scripts/
│     ├─ start-vnc.sh
│     └─ stop-vnc.sh
└─ ros2_ws/      # your host ROS workspace (bind-mounted to /ws)
</pre>
Compose runs from Repo, if not form Datatrain_ws

### Build & run

From the repo root:

1. build image: `docker compose -f Datatrain_ws/docker/docker-compose.yml build`

2. start container (detached): `docker compose -f Datatrain_ws/docker/docker-compose.yml up -d`

3. open a shell inside: `docker exec -it ros_gui bash`

4. run start-vnc.sh (must be in container)

5. To close docker compose -f Datatrain_ws/docker/docker-compose.yml down is enough
6. You can work with docker compose start stop to have persistent vnc pwd


### ⚠️ First-time only: set your VNC password

You must set a VNC password once before using the start script in a fresh container:

1. vncpasswd set password (6+ chars)
2. After the password is set, you can use the helper scripts every time.
3. Start/stop the GUI desktop
4. Inside the container:
5. start-vnc.sh   # starts VNC on :1 and noVNC on :6080
6. open http://localhost:6080 in your browser and log in with the VNC password
7. later, to stop:
8. stop-vnc.sh

### Launch GUI apps (inside the VNC desktop)

Open the Terminal in the VNC desktop and run:

1. `rviz2`
2. `gz sim`


Dev workflow (hot-reload behavior):
* Everything under ros2_ws/ on the host is bind-mounted to /ws in the container.
* Edits on the host appear immediately in the container (and vice versa).
* Python nodes: build once with symlinks and just re-run:


### Useful checks: ROS / Python / Gazebo

* `python3 --version`
* `command -v gz`
* `command -v rviz2`
* `command -v ros2`

### Optional config:
* Change virtual desktop resolution (before starting VNC):
* In Compose: set VNC_GEOMETRY env var (e.g., 1920x1080), or
* At runtime: VNC_GEOMETRY=1920x1080 start-vnc.sh
* Auto-set VNC password (skip manual vncpasswd):
* Add to docker-compose.yml:



### Troubleshooting:
* vncpasswd: command not found → apt install -y tigervnc-tools
* Blank/no desktop in browser → ensure container exposes ports: 127.0.0.1:5901 and 127.0.0.1:6080, then browse http://localhost:6080/vnc.html

### ROS -> Gazebo stuff

ROS Flow: src/  →  build/  →  install/  →  runtime

* `colcon build --symlink-install`  colcon is the build tool for ROS 2, it finds all ROS 2 packages in src/, builds them and installs the results into install/ With --symlink-install: install/ contains symbolic links pointing back to src/ Python files, launch files, YAML configs are used directly from source No rebuild needed for non-compiled changes
* `source install/setup.bash` source executes a script in your current shell, modifying environment variables. These tell ROS where stuff is
* `ros2 launch rail_demo world_spawn.launch.py`
* `ros2 launch rail_demo train_spawn.launch.py`
* `ros2 topic pub /model/train/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.0}, angular: {z: 0.0}}"`	