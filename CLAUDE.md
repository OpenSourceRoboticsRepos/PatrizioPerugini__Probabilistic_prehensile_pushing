# CLAUDE.md

Guidance for working in this repository (added by the OSRR replication; not an upstream file).

## What it is

Code of "Pushing Everything Everywhere All At Once: Probabilistic Prehensile Pushing" (RA-L 2025). It plans how to move
a grasped object by pushing it against external pushers. The choice of pusher is relaxed to a probability, and SciPy's SLSQP
solves the resulting nonlinear program under motion-cone constraints. A sampling baseline (RRT-MC) is included.
Pure Python; no tests, no `requirements.txt` (the README names one), no simulation or robot code, no L shape.

## Run

- `python main.py -nlp 1 -num_rp 20 [-p 1] [-t 1] [-lp W] [-lkl W] [-shape S|T]`: the optimiser.
- `python main.py -nlp 0 -rrt 1 -num_rp 20 -eps 0.001 -step_s 0.01`: the baseline. `-nlp 0` is needed, since `-nlp` defaults to 1.

## Architecture

- `main.py`: arguments, calls `run_NLP` or `run_RRT`.
- `MC_OPTIMIZATION/optimizer.py`: base class, parameters, motion cones (`get_motionCones`).
- `MC_OPTIMIZATION/multipush_poc.py` (`-p 0`) and `multipush_poc_pos.py` (`-p 1`): objective, constraints, SLSQP call.
- `MC_OPTIMIZATION/main_nlp.py`: experiment loop. `main_stats.py` is an older script.
- `utils/fast_mc.py`: closed-form cone solution made with SymPy and cached in `lambdified_functions.pkl` in the working directory.
- `utils/shapes.py`: square and T. `utils/utils.py`: random problems, plots.
- `in_hand_manipulation/`: RRT-MC (`model.py`, `algorithms/`).

The state is the gripper pose (x, z, angle) in the object frame, in metres and radians.

## Docker

`docker/Dockerfile.demo` (usage in its header). `/opt/ppp` is the code as shipped, `/opt/ppp_fix` a copy with two fixes.

- `docker/demo/run_demo.py`: default command.
- `docker/demo/driver.py`: runs the authors' planners on fixed problems and writes JSON lines.
- `docker/demo/check.py`: independent integration and motion cones; `python check.py <files>` prints a table.
- `docker/demo/gurobipy_standin.py`: empty module in place of gurobipy, which only the unused class `MotionConeG` needs.
