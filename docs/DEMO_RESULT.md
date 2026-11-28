# Demo Result

As of **August 19, 2026**, the following workflow was run and verified:

- The ROS 2 Jazzy simulation environment started inside Docker.
- RViz2 and SNPApplication started successfully.
- Robot scanning motion planning and scan execution completed.
- Industrial reconstruction completed and generated `results_mesh.ply`.
- TPP region selection and tool-path planning completed.
- Polishing motion planning completed.
- The polishing trajectory was executed in bypass-execution simulation mode.

Because `SNP_BYPASS_EXECUTION=true`, the final execution was software simulation rather than motion of a physical HC10 robot.
