# SNP Automate 2023 Resource Ledger

> This file records the simulation resources used by the original workstation and by this handover repository. Verify every path before running cleanup commands; do not copy destructive commands blindly.

## Result

- Demo mode: simulated robot, simulated vision, and bypassed physical execution.
- Status on August 19, 2026: the Docker container ran successfully; RViz2 and the SNP planning/reconstruction nodes started.
- Verified nodes included `snp_planning_server`, `tool_path_planning_server`, `reconstruction_sim_node`, `motion_execution_simulator`, `motoros_simulator`, and `rviz`.
- Verified services included `/start_reconstruction`, `/stop_reconstruction`, `/plan_tool_path`, and `/generate_motion_plan`.

## Local Project and Runtime Paths

- Project clone: `E:\coding\shixi\snp_automate_2023`
- Runtime/configuration/output directory: `E:\coding\shixi\snp_automate_2023_runtime`
- Simulated output mount: `E:\coding\shixi\snp_automate_2023_runtime\snp_home\snp\meshes`
- Compose file: `E:\coding\shixi\snp_automate_2023_runtime\compose.sim.yml`
- Run helper: `E:\coding\shixi\snp_automate_2023_runtime\run_simulation.sh`

## Docker Resources

- Application image: `ghcr.io/ros-industrial-consortium/snp_automate_2023:jazzy-master`
- Image digest: `sha256:0e25537a9d6ec8944121462a2140cc92f9b5106bb29dfecb360f8e5227dbb569`
- Image ID: `0e25537a9d6e`
- Docker image disk usage: approximately 13.6 GB (compressed content approximately 3.49 GB).
- Container: `snp_automate_2023_sim`.
- Container mode: host network, privileged, with WSLg display forwarding.

## Docker Storage

Docker Desktop stores its internal WSL data below `E:\WSL\DockerDesktopData\DockerDesktopWSL`. Do not delete files there manually. Remove the named container and image through Docker so Docker can reclaim layers safely.

## ROS Distribution Decision

Ubuntu 24.04 provides the ROS 2 Jazzy environment used by this demo. The repository CI publishes Humble and Jazzy variants, but this run uses the Jazzy prebuilt image. ROS 2 Humble is not required.

## Stop and Cleanup

The following paths are historical paths on the original simulation workstation, not repository-relative paths. Run cleanup only after confirming that the local simulation environment is no longer needed:

~~~bash
docker rm -f snp_automate_2023_sim
docker image rm ghcr.io/ros-industrial-consortium/snp_automate_2023:jazzy-master
rm -rf /mnt/e/coding/shixi/snp_automate_2023 /mnt/e/coding/shixi/snp_automate_2023_runtime
~~~

Equivalent Windows PowerShell commands:

~~~powershell
wsl.exe -d Ubuntu-24.04 -- docker rm -f snp_automate_2023_sim
wsl.exe -d Ubuntu-24.04 -- docker image rm ghcr.io/ros-industrial-consortium/snp_automate_2023:jazzy-master
Remove-Item -LiteralPath 'E:\coding\shixi\snp_automate_2023','E:\coding\shixi\snp_automate_2023_runtime' -Recurse -Force
~~~

Do not run broad cleanup commands such as `docker system prune -a`, because they can remove unrelated resources.

> The GitHub repository contains source code, configuration, generated results, documentation, and GIFs. It does not contain the Docker image, Docker Desktop's virtual disk, ROS log caches, or the original MP4 recording.
