@echo off
REM Script to run QuPath with InstanSeg GPU
REM =======================================

REM Instructions
REM ============
REM QuPath -> Extentions -> InstanSeg -> Run InstanSeg gpu

REM Verification
REM ============
REM In Task Manager -> Performance Tab, CUDA or Compute_0. The Default 3D graph is not indicative, and neither is the utilization.

REM Installation
REM ============
REM Install QuPath 0.6.0 rc3
REM Install Mamba: https://github.com/conda-forge/miniforge/releases/download/24.11.0-0/Miniforge3-Windows-x86_64.exe
REM mamba create -n qupath-pytorch
REM mamba activate qupath-pytorch
REM mamba install pytorch==2.4.0 torchvision==0.19.0 torchaudio==2.4.0 pytorch-cuda=12.4 -c pytorch -c nvidia
REM Sources:
REM Qupath GPU documentation installation for 0.5.0: https://qupath.readthedocs.io/en/0.5/docs/deep/gpu.html
REM Forum instructions for Qupath 0.6.0: https://forum.image.sc/t/trouble-getting-gpu-to-work-with-instanseg-qupath/102042/16

REM Script
REM ======

call %HOME%\AppData\Local\miniforge3\Scripts\activate.bat qupath-pytorch
set PYTORCH_VERSION=2.4.0
set QUPATH_PYTORCH_PATH=%HOME%\AppData\Local\miniforge3\envs\qupath-pytorch
set PYTORCH_LIBRARY_PATH=%QUPATH_PYTORCH_PATH%\lib\site-packages\torch\lib
set PATH=%QUPATH_PYTORCH_PATH%\lib\site-packages\torch\lib;%QUPATH_PYTORCH_PATH%;%QUPATH_PYTORCH_PATH%\bin;%QUPATH_PYTORCH_PATH%\lib;%PATH%
set PYTORCH_FLAVOR=cpu
"%HOME%\AppData\Local\QuPath-0.6.0-rc3\QuPath-0.6.0-rc3 (console).exe"

