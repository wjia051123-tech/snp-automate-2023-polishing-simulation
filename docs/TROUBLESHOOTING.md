# Troubleshooting

## `Get Current Joint State -> FAILED`

Wait for simulated joint states to be published, then approve the current scan step again. Avoid clicking several approval buttons in rapid succession.

## `remove_scan_link` or `add_scan_link` service unreachable

The service may not be ready during a node restart or workflow transition. Wait a few seconds and retry. If the problem persists:

~~~bash
./scripts/restart_demo.sh
~~~

Then restart from the scanning workflow.

## `Tool paths are empty`

The selected region may be too large, too small, disconnected, outside the reconstructed mesh, or missing a start point. Clear the current polygon, draw a smaller continuous region on the mesh, set **Start Point**, and plan again.

## `Start point has not been set`

A polygon alone is not enough. Select a start point explicitly in the TPP panel or interaction tool.

## `generate_motion_plan service unreachable`

Check the simulation container and recent logs:

~~~bash
docker ps --filter name=snp_automate_2023_sim
docker logs --tail=100 snp_automate_2023_sim
~~~

Restart the container if necessary, then repeat tool-path planning and motion planning.

## RViz freezes, closes, or opens multiple instances

Keep one simulation container and one RViz instance. Restart with:

~~~bash
docker rm -f snp_automate_2023_sim 2>/dev/null || true
docker compose -f docker/compose.sim.yml up -d
~~~

On Windows, use `Alt + Tab` to switch windows instead of starting another copy of the script.

## `Approve Process Motion Execution -> RUNNING` remains active

Check the execution mode:

- `SNP_BYPASS_EXECUTION=true`: the simplified executor may only return a status and may not animate the full joint trajectory.
- `SNP_BYPASS_EXECUTION=false`: check that `ros2_control_node` and `joint_trajectory_position_controller` are running.

Inspect nodes with:

~~~bash
docker exec snp_automate_2023_sim bash -lc \\
  'source /opt/ros/jazzy/setup.bash && ros2 node list'
~~~

Do not repeatedly click the same approval button, because this can submit duplicate execution requests.
