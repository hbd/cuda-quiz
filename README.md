# CUDA Version Model Quiz

An interactive quiz on CUDA toolkit and NVIDIA driver compatibility, built around a real incident: a CUDA 12.9 → 13.0 Triton image that ran on GCP (driver r595) and failed on Crusoe (driver r565) with a misleading `no GPUs are available` error.

Live at: https://hbd.github.io/cuda-quiz/

Single static `index.html`. No build step, no dependencies, no tracking.
