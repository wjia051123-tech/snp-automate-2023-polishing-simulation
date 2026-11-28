# Complete Workflow and Runbook

> This handover document records the project goal, software components, repository layout, startup procedure, scan reconstruction, tool-path planning, motion planning, execution modes, result inspection, troubleshooting, and cleanup steps.

## 1. Project Overview

This project is based on ROS Industrial's SNP Automate 2023 and demonstrates a complete robot-polishing workflow:

~~~text
Start the simulated workstation
    ↓
Plan robot scanning motion
    ↓
Execute the simulated scan
    ↓
Reconstruct the workpiece mesh
    ↓
Select the polishing region in RViz
    ↓
Generate a TPP tool path
    ↓
Generate a robot motion plan
    ↓
Execute the simulated polishing trajectory
~~~

This repository is a handover copy intended for learning, demonstration, and experiment reproduction.

### Important Scope Boundaries

- The project uses ROS 2 Jazzy and Docker by default.
- The robot and vision system are simulated; no physical robot is connected.
- The default executor is a software simulator and does not perform physical polishing.
- The ROS 2 Control `mock_components/GenericSystem` mode only drives the virtual robot model in RViz.
- Real-robot execution would require separate drivers, controllers, network communication, calibration, and safety procedures outside this repository.

## 2. Software Architecture

| Component | Role |
|---|---|
| ROS 2 Jazzy | Nodes, topics, services, actions, and launch system |
| Docker image | SNP Automate 2023 and its dependencies |
| RViz2 | Robot, mesh, tool path, planned trajectory, and execution display |
| SNPApplication | Scan, reconstruction, TPP, and execution workflow interface |
| `reconstruction_sim_node` | Simulates scanning/reconstruction and writes the result mesh |
| `tool_path_planning_server` | Generates tool paths from the selected region and start point |
| `snp_planning_server` | Converts tool paths into robot motion trajectories |
| `motoros2_simulator` | Simulated MotoROS2 services and robot state |
| `motion_execution_simulator` | Fast executor used by the default mode |
| `ros2_control_node` | Optional ROS 2 Control simulated controller |
| `mock_components/GenericSystem` | Simulated hardware that lets the RViz robot respond to joint trajectories |

### Data Flow

~~~text
scan_traj.yaml
    → scan planning and execution
    → reconstruction_sim_node
    → runtime/snp_home/snp/meshes/results_mesh.ply
    → RViz Polygon region + Start Point
    → tool-path planning server
    → tool path
    → SNP motion planning
    → FollowJointTrajectory
    → execution simulator or ROS 2 Control mock controller
~~~

## 3. Repository Layout

~~~text
snp-automate-2023-polishing-simulation/
├── config/                         SNP, RViz, controller, and TPP parameters
├── docker/                         Compose and container configuration
├── docs/                           Run guides, troubleshooting, results, and handover notes
├── launch/                         ROS 2 launch files
├── meshes/                         Workcell, tool, robot, and workpiece meshes
├── motoros2/                       MotoROS2 simulation configuration
├── runtime/                        Container-mounted runtime and generated results
│   ├── results_mesh_view.blend     Blender viewer file
│   └── snp_home/snp/meshes/
│       └── results_mesh.ply        Simulated scan-reconstruction result
├── scripts/                        Startup, restart, and ROS 2 Control helpers
├── urdf/                           Robot and ros2_control descriptions
├── README.md                       Project entry point
└── package.xml                     ROS 2 package metadata
~~~

## 4. Runtime Requirements

Recommended environment:

- Windows 11 with WSL 2, or native Ubuntu 24.04.
- Ubuntu 24.04 WSL distribution.
- Docker Desktop with WSL 2 integration.
- WSLg/X11 graphical forwarding.
- Sufficient disk space for the Docker image and runtime cache.

The validated image is:

~~~text
ghcr.io/ros-industrial-consortium/snp_automate_2023:jazzy-master
~~~

A separate ROS 2 Humble installation is not needed for this Jazzy-based workflow.

## 5. First Simulation Startup

### 5.1 Start Docker Desktop

Start Docker Desktop and confirm that the engine is running. Then open Ubuntu-24.04 WSL:

~~~powershell
wsl.exe -d Ubuntu-24.04
~~~

### 5.2 Enter the Repository

For a repository on the Windows `C:` drive:

~~~bash
cd /mnt/c/Users/19256/snp-automate-2023-polishing-simulation
~~~

For a repository on the `E:` drive, replace the path with the actual location.

### 5.3 Configure Display and Start

~~~bash
export DISPLAY=${DISPLAY:-:0}
export QT_QPA_PLATFORM=xcb
export QT_X11_NO_MITSHM=1
chmod +x scripts/*.sh
./scripts/run_simulation.sh
~~~

The script creates the output directory, pulls the Docker image, starts `snp_automate_2023_sim`, launches RViz2 and the planning/reconstruction nodes, and prints the container status and recent logs.

### 5.4 Check the Container and Nodes

~~~bash
docker ps --filter name=snp_automate_2023_sim
docker exec snp_automate_2023_sim bash -lc \\
  'source /opt/ros/jazzy/setup.bash && ros2 node list'
~~~

Typical nodes include:

~~~text
/rviz
/reconstruction_sim_node
/tool_path_planning_server
/snp_planning_server
/motoros2_simulator
~~~

The default mode also includes `/motion_execution_simulator`. ROS 2 Control mode includes `/controller_manager`, `/joint_trajectory_position_controller`, and `/joint_state_broadcaster`.

## 6. Robot Execution Modes

### 6.1 Default Fast Execution Mode

`docker/compose.sim.yml` uses:

~~~yaml
SNP_SIM_ROBOT: "true"
SNP_SIM_VISION: "true"
SNP_BYPASS_EXECUTION: "true"
~~~

This mode is useful for checking scanning, reconstruction, TPP, motion-planning services, and the overall workflow. A `SUCCESS` status does not mean that a physical robot or a full joint animation was executed.

### 6.2 ROS 2 Control Simulated-Hardware Mode

To animate the virtual robot in RViz, run:

~~~bash
./scripts/run_ros2_control_simulation.sh
~~~

The script overlays `docker/compose.ros2_control.override.yml` and changes `SNP_BYPASS_EXECUTION` from `true` to `false`. It starts `ros2_control_node`, `joint_trajectory_position_controller`, `joint_state_broadcaster`, and `mock_components/GenericSystem`.

The joint trajectory action is:

~~~text
/joint_trajectory_position_controller/follow_joint_trajectory
~~~

After changing modes, restart from TPP planning instead of reusing the previous container's execution state. Observe the opaque robot model, not the translucent model in the `preview` namespace.

To return to the default mode, stop the current container and run `./scripts/run_simulation.sh`.

> This remains a virtual robot simulation. It does not connect to an HC10 and does not produce real polishing force, contact, or material removal.

## 7. SNPApplication Procedure

### Stage A: Initialization

1. Confirm that RViz is open and the robot, worktable, and tool are visible.
2. Start the initialization workflow in SNPApplication.
3. Wait for nodes and services to become ready.
4. Use `Alt + Tab` to bring RViz to the foreground if necessary.

### Stage B: Scan Planning and Execution

Approve the scan steps in order:

~~~text
Initialize Flags
Approve Scan Motion Plan Creation
Load Trajectory From File
Approve Scan Execution
~~~

Typical success messages include:

~~~text
Start Reconstruction -> SUCCESS
Execute Scan Approach Motion -> SUCCESS
Execute Scan Motion -> SUCCESS
Stop Reconstruction -> SUCCESS
Remove Scan Link -> SUCCESS
Add Scan Link -> SUCCESS
~~~

If `Get Current Joint State -> FAILED` appears, wait for joint states to be published and retry the current step. Do not click several approval buttons rapidly.

After scanning and reconstruction, check:

~~~bash
ls -lh runtime/snp_home/snp/meshes/results_mesh.ply
~~~

### Stage C: Confirm the Reconstructed Mesh

Inspect the workpiece mesh in RViz. You can also open `runtime/results_mesh_view.blend` in Blender or import `runtime/snp_home/snp/meshes/results_mesh.ply`.

### Stage D: Draw the TPP Region

1. Select the TPP Polygon tool in RViz.
2. Draw a small, continuous region on the reconstructed surface.
3. Avoid oversized, very narrow, self-intersecting, or hole-crossing regions.
4. Clear and redraw the polygon if necessary.
5. Explicitly set the TPP **Start Point**.
6. Confirm that the start point lies on the mesh before planning.

A polygon without a start point produces `Start point has not been set`.

### Stage E: Generate the Tool Path

Click the tool-path planning controls and wait for:

~~~text
Plan Tool Paths -> SUCCESS
~~~

If the tool path is empty, clear the polygon, select a smaller continuous region on the mesh, set the start point again, and replan.

### Stage F: Generate the Robot Motion Plan

Approve:

~~~text
Approve Motion Plan Generation
GenerateMotionPlanService
Combine Trajectories
~~~

Expected messages:

~~~text
Plan Tool Paths -> SUCCESS
Approve Motion Plan Generation -> SUCCESS
GenerateMotionPlanService -> SUCCESS
Combine Trajectories -> SUCCESS
~~~

If motion-plan generation fails, check joint-state publication, tool-path validity, region size, robot reachability, and whether the planning service is still running.

### Stage G: Execute the Polishing Trajectory

When `Approve Process Motion Execution -> RUNNING` appears, approve the execution step. In the default mode, this validates that the request is accepted by the simulator. In ROS 2 Control mode, observe the robot model and joint states in RViz.

## 8. Inspect Results

### 8.1 RViz

RViz displays the robot pose, `preview` motion plan, reconstructed mesh, TPP region, tool path, robot trajectory, and the relative position of the tool and worktable.

### 8.2 Blender

Open `runtime/results_mesh_view.blend`, or import `runtime/snp_home/snp/meshes/results_mesh.ply` through **File → Import → Stanford (.ply)**. The PLY is a mesh result, not a Blender project file.

### 8.3 GitHub

The README GIF provides a quick visual overview. This file contains the complete workflow; the other guides cover quick startup, troubleshooting, demo status, and resource cleanup.

## 9. Troubleshooting Summary

- **Scan-link service unreachable:** wait for nodes to stabilize and retry; restart with `./scripts/restart_demo.sh` if needed.
- **Current joint state failure:** wait for `/robot_joint_states` or equivalent joint-state publication.
- **Empty tool paths:** draw a smaller continuous region on the reconstructed mesh and set a start point.
- **Motion-plan service unreachable:** inspect `docker ps` and recent container logs.
- **RViz freezes or duplicates:** keep one container and one RViz instance, then restart the demo.
- **Execution remains RUNNING:** verify whether `SNP_BYPASS_EXECUTION` is `true` or `false` and check ROS 2 Control nodes in the latter mode.

## 10. Restart and Stop

Restart the demo:

~~~bash
cd /path/to/snp-automate-2023-polishing-simulation
./scripts/restart_demo.sh
~~~

Stop the container while keeping the image:

~~~bash
docker compose -f docker/compose.sim.yml down
~~~

Remove the container and image only after confirming the environment is no longer needed:

~~~bash
docker rm -f snp_automate_2023_sim 2>/dev/null || true
docker image rm ghcr.io/ros-industrial-consortium/snp_automate_2023:jazzy-master
~~~

Do not delete Docker Desktop's WSL virtual disk or run `docker system prune -a`.

## 11. Handover Outputs

Main outputs:

~~~text
runtime/snp_home/snp/meshes/results_mesh.ply
runtime/results_mesh_view.blend
~~~

Main configuration and entry points include:

~~~text
config/snp_automate.xml
config/tpp.yaml
config/controllers.yaml
config/scan_traj.yaml
config/calibration.yaml
scripts/run_simulation.sh
scripts/restart_demo.sh
docker/compose.sim.yml
launch/start.launch.xml
~~~

The repository does not include the Docker image, Docker Desktop's WSL virtual disk, full ROS log caches, original screen-recording MP4 files, or real-robot drivers and hardware configuration.

## 12. Minimal Reproduction Checklist

~~~text
1. Start Docker Desktop.
2. Open Ubuntu-24.04 WSL.
3. Enter the repository directory.
4. Run scripts/run_simulation.sh.
5. Initialize SNPApplication in RViz.
6. Approve scan planning and scan execution.
7. Wait for Start Reconstruction -> SUCCESS.
8. Draw a small Polygon in RViz.
9. Set the TPP Start Point.
10. Wait for Plan Tool Paths -> SUCCESS.
11. Approve Motion Plan Generation.
12. Wait for GenerateMotionPlanService -> SUCCESS.
13. Wait for Combine Trajectories -> SUCCESS.
14. Approve Process Motion Execution.
15. Inspect the result in RViz.
16. Inspect results_mesh.ply or results_mesh_view.blend in Blender.
~~~

## 13. ROS 2 Control Handover Supplement

### 13.1 Recommended Command

The default `scripts/run_simulation.sh` is suitable for scanning, reconstruction, TPP, and planning validation. To observe joint-trajectory response in RViz:

~~~bash
cd /path/to/snp-automate-2023-polishing-simulation
chmod +x scripts/run_ros2_control_simulation.sh
./scripts/run_ros2_control_simulation.sh
~~~

Windows + Ubuntu-24.04 WSL example:

~~~powershell
wsl.exe -d Ubuntu-24.04 -- bash -lc 'cd /mnt/c/Users/19256/snp-automate-2023-polishing-simulation && chmod +x scripts/run_ros2_control_simulation.sh && ./scripts/run_ros2_control_simulation.sh'
~~~

The script uses `docker/compose.sim.yml` and `docker/compose.ros2_control.override.yml`, and only changes:

~~~text
SNP_BYPASS_EXECUTION=false
~~~

To restore the default mode, stop the current container and run `./scripts/run_simulation.sh`.

### 13.2 Startup Checks

~~~bash
docker ps --filter name=snp_automate_2023_sim
docker exec snp_automate_2023_sim bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 node list'
docker exec snp_automate_2023_sim bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 action list'
~~~

At minimum, ROS 2 Control mode should expose:

~~~text
/controller_manager
/joint_trajectory_position_controller
/joint_state_broadcaster
/joint_trajectory_position_controller/follow_joint_trajectory
~~~

### 13.3 Execution Checks

After TPP and robot motion planning, approve `Approve Process Motion Execution`. With `SNP_BYPASS_EXECUTION=false`, observe the normal robot model in RViz. The `preview` namespace is a planning preview, not the executed state.

If the log reports `SUCCESS` but the robot does not visibly move, verify that:

1. `run_ros2_control_simulation.sh` was used.
2. The `follow_joint_trajectory` action exists.
3. TPP, motion planning, and execution were rerun after starting the new container.
4. The selected region and trajectory are reachable and not excessively expensive to plan.

This is a virtual-control validation mode using `mock_components/GenericSystem`. It does not indicate that a real robot is connected or that physical polishing occurred.

### 13.4 Added Handover Files

~~~text
docker/compose.ros2_control.override.yml
scripts/run_ros2_control_simulation.sh
docs/PROJECT_WORKFLOW.md
~~~
