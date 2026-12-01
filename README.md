# Dedalus shear flow video (MA100 talk 2)

A short video of two layers of fluid sliding past each other. The wobble between them grows and rolls up into swirls (Kelvin-Helmholtz instability).

I made it for my MATH 100 talk on mass conservation / the continuity equation.

## What's here
- `shear_flow.py` - runs the simulation (from the Dedalus examples, not mine)
- `plot_snapshots.py` - turns the results into pictures (also from Dedalus)
- `shear_flow.mp4` - the video I made

## How I made it
```
conda activate dedalus3
mpiexec -n 4 python3 shear_flow.py
mpiexec -n 4 python3 plot_snapshots.py snapshots/*.h5
cd frames
ffmpeg -framerate 24 -i write_%06d.png -pix_fmt yuv420p -vf "scale=trunc(iw/2)*2:trunc(ih/2)*2" ../shear_flow.mp4
```

## Credit
Simulation code from Dedalus v3 (Burns et al. 2020, Phys. Rev. Research 2, 023068). https://dedalus-project.org
