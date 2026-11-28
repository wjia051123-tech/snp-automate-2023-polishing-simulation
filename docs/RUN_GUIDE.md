# Quick Run Guide

## 1. Start the Simulation

Start Docker Desktop and run the following commands in Ubuntu-24.04 WSL:

~~~bash
cd /mnt/c/Users/19256/snp-automate-2023-polishing-simulation
export DISPLAY=${DISPLAY:-:0}
chmod +x scripts/*.sh
./scripts/run_simulation.sh
~~~

The simulation uses:

~~~text
SNP_SIM_ROBOT=true
SNP_SIM_VISION=true
SNP_BYPASS_EXECUTION=true
~~~

RViz2 and the SNPApplication interface should appear. If the windows are closed, run `./scripts/restart_demo.sh`.

## 2. Scan and Reconstruct

In SNPApplication, approve the scan-motion plan, scan execution, and reconstruction steps. The following messages indicate completion:

~~~text
Start Reconstruction -> SUCCESS
Execute Scan Motion -> SUCCESS
Stop Reconstruction -> SUCCESS
~~~

Then check the generated mesh:

~~~bash
ls -lh runtime/snp_home/snp/meshes/results_mesh.ply
~~~

## 3. Plan the TPP Tool Path

In RViz:

1. Select the Polygon tool for TPP.
2. Draw a small, continuous region on the workpiece surface.
3. Clear and redraw the polygon if it overlaps itself or crosses a hole.
4. Set the TPP **Start Point**.
5. Click **Plan**.

Expected log:

~~~text
Plan Tool Paths -> SUCCESS
~~~

If `Start point has not been set` appears, the region was drawn without explicitly selecting a start point.

## 4. Generate and Execute the Motion Plan

Continue with:

~~~text
Approve Motion Plan Generation -> SUCCESS
GenerateMotionPlanService -> SUCCESS
Combine Trajectories -> SUCCESS
Approve Process Motion Execution
~~~

In the default mode, the execution simulator accepts the request. In ROS 2 Control mode, the virtual robot should follow the trajectory in RViz.

## 5. Inspect Results

- **RViz:** inspect the robot, reconstructed mesh, tool path, and planned trajectory.
- **Blender:** open `runtime/results_mesh_view.blend`, or import `runtime/snp_home/snp/meshes/results_mesh.ply`.
- **GitHub:** use the README GIF for a quick visual overview.

> If the repository is stored elsewhere, replace the `cd` path with the actual location.
