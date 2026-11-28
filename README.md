# SNP Automate 2023 Polishing Simulation

This repository is a reproducible handover and demonstration project for the **SNP Automate 2023 polishing workflow**. It uses ROS 2 Jazzy and Docker to simulate the complete process:

~~~text
Start the simulation workstation
→ Plan robot scanning motion
→ Execute the simulated scan
→ Reconstruct the workpiece and generate results_mesh.ply
→ Select the polishing region in RViz
→ Set the TPP start point
→ Generate tool paths
→ Generate the robot motion plan
→ Execute the simulated polishing trajectory
~~~

> This is a simulation demo. It does not connect to a real robot and does not perform physical polishing.

## Demo

The repository includes a looping GIF of the actual simulation run:

![SNP Automate 2023 polishing simulation](docs/images/polishing_demo_2026-08-21.gif)

A complete MP4 recording is also available at [docs/videos/polishing_demo_2026-08-21.mp4](docs/videos/polishing_demo_2026-08-21.mp4).

## Main Features

- Docker-based ROS 2 Jazzy environment.
- Simulated Motoman HC10 workcell with simulated vision.
- Robot scanning motion planning and scan execution.
- Simulated industrial reconstruction with a generated PLY mesh.
- RViz-based TPP region selection and tool-path generation.
- Robot motion planning and two execution modes:
  - a fast execution simulator for workflow validation;
  - an optional ROS 2 Control mock-hardware mode that animates the virtual robot in RViz.

## Requirements

- Ubuntu 24.04, or Ubuntu 24.04 under WSL 2.
- ROS 2 Jazzy-compatible Docker setup.
- Docker Desktop with WSL 2 integration on Windows.
- WSLg or another working graphical display-forwarding setup.
- Docker image: ghcr.io/ros-industrial-consortium/snp_automate_2023:jazzy-master.

The Docker image contains the application and its ROS dependencies, so a separate host-side ROS 2 Humble installation is not required for the demonstrated workflow.

## Quick Start

Open Ubuntu-24.04 WSL, enter the repository, and start the simulation:

~~~bash
cd ~/snp-automate-2023-polishing-simulation
chmod +x scripts/*.sh
./scripts/run_simulation.sh
~~~

On Windows, enter WSL first:

~~~powershell
wsl.exe -d Ubuntu-24.04
~~~

If RViz or the demo is closed, restart the existing simulation with:

~~~bash
./scripts/restart_demo.sh
~~~

## Workflow

1. Initialize the SNPApplication workflow.
2. Approve scan-motion planning and scan execution.
3. Wait for reconstruction to finish and confirm that runtime/snp_home/snp/meshes/results_mesh.ply exists.
4. In RViz, draw a small continuous polygon on the reconstructed surface.
5. Set the TPP **Start Point**.
6. Click **Plan Tool Paths** and wait for `Plan Tool Paths -> SUCCESS`.
7. Approve motion-plan generation and wait for `GenerateMotionPlanService -> SUCCESS`.
8. Approve process-motion execution and observe the simulated trajectory.

For the complete button-by-button procedure, see [docs/RUN_GUIDE.md](docs/RUN_GUIDE.md) and [docs/PROJECT_WORKFLOW.md](docs/PROJECT_WORKFLOW.md).

## Execution Modes

### Default workflow-validation mode

The default Compose configuration starts the fast software execution simulator with:

~~~yaml
SNP_SIM_ROBOT: "true"
SNP_SIM_VISION: "true"
SNP_BYPASS_EXECUTION: "true"
~~~

This mode is recommended for validating scanning, reconstruction, TPP, and motion-planning services. A successful execution request does not mean that a complete joint trajectory is being animated.

### ROS 2 Control simulated-hardware mode

To observe the virtual robot model follow the planned trajectory in RViz:

~~~bash
./scripts/run_ros2_control_simulation.sh
~~~

This overlays docker/compose.ros2_control.override.yml, sets SNP_BYPASS_EXECUTION=false, and starts the ROS 2 Control mock hardware, joint_trajectory_position_controller, and joint_state_broadcaster. The mode is still fully simulated and does not connect to a physical HC10.

## Repository Structure

- config/: SNP, RViz, robot, controller, and tool-path parameters.
- docker/: Compose files and container configuration.
- docs/: Run guides, troubleshooting notes, results, and resource records.
- launch/: ROS 2 launch files.
- meshes/: Workcell, tool, robot, and scan-model resources.
- motoros2/: MotoROS2 simulation configuration.
- runtime/: Container-mounted runtime files and generated results.
- scripts/: Simulation startup and restart helpers.
- urdf/: Robot and ros2_control descriptions.

## Key Outputs

~~~text
runtime/snp_home/snp/meshes/results_mesh.ply
runtime/results_mesh_view.blend
~~~

The PLY file is the simulated scan-reconstruction result. The Blender file is a convenient viewer for that mesh.

## Cleanup

The repository does not contain the Docker image itself. To remove only this demo's container and image after confirming they are no longer needed:

~~~bash
docker rm -f snp_automate_2023_sim
docker image rm ghcr.io/ros-industrial-consortium/snp_automate_2023:jazzy-master
~~~

Do not manually delete Docker Desktop's WSL virtual disk, and do not run broad commands such as docker system prune -a when other projects may be present.

## Source and Scope

The original application is [ros-industrial-consortium/snp_automate_2023](https://github.com/ros-industrial-consortium/snp_automate_2023). This repository keeps the original license and source layout while adding the tested simulation configuration, generated result, startup helpers, and handover documentation.

Additional documentation:

- [Complete workflow](docs/PROJECT_WORKFLOW.md)
- [Upstream project README](docs/ORIGINAL_README.md)
- [Quick run guide](docs/RUN_GUIDE.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Demo result](docs/DEMO_RESULT.md)
- [Resource ledger](docs/SNP_DEMO_RESOURCE_LEDGER.md)
