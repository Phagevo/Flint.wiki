For optimal performance, we recommend:

* GPU with at least 4 GB of VRAM for moderate models.
* 8 GB or more of VRAM for larger models or tasks.
* Use a CUDA-enabled GPU for faster computation.

## Troubleshooting

Running this project can be resource-intensive, especially if your system has limited CPU or GPU capabilities. The following are common issues users may encounter :

### 1. Low RAM or CPU Resources
If your system has insufficient RAM or if you are running the project on a CPU-only machine, you may experience crashes, leading to the following error:
```bash
Killed
```
This typically happens when the system runs out of memory (RAM) while processing, especially with large datasets or complex models. To avoid this issue :
* Ensure your system has sufficient RAM. We recommend at least 8 GB, but 16 GB or more is ideal for smooth performance.
* If possible, try running the project on a machine with a GPU, which will offload some computational tasks from the CPU.

### 2. GPU Limitations
If you're running the project with CUDA (GPU) enabled but encounter the following error:

```bash
RuntimeError: CUDA error: out of memory
```

This means your GPU does not have enough dedicated memory to handle the model or the batch size being processed. To address this :
* Check your GPU's memory capacity and reduce the number of generations if necessary.
* You can verify if CUDA is available on your system by running the following Python command:
```python
import torch
print(torch.cuda.is_available())
```
If this returns `False`, your system is not using the GPU and will revert to CPU processing, which could be slower and more prone to memory issues.

If CUDA is available but you're running into memory issues, you might want to refer to the official [CUDA specifications](https://developer.nvidia.com/cuda-gpus) to verify if your GPU meets the minimum requirements for running the project efficiently.