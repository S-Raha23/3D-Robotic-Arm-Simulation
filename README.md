# 3D Robotic Arm Simulation (MATLAB)

An animated 3D simulation of a robotic arm with one prismatic and two revolute joints, drawn from forward kinematics.

## How it works
`RoboticArm.m` moves the joints over time: the prismatic joint slides along Z, joint 2 rotates, and joint 3 oscillates. Each frame it computes every joint's position from the link lengths (L1 = L2 = 1), sweeps the end-effector around joint 3's axis, and redraws the arm with `plot3` / `scatter3`.

## Run it
Open `RoboticArm.m` in MATLAB (or GNU Octave) and press Run.

## Note
The two `Lung_Cancer_*.ipynb` notebooks in this repo belong to a different project, [Lung_Cancer_Detection_ViT](https://github.com/S-Raha23/Lung_Cancer_Detection_ViT), and were uploaded here by mistake.
