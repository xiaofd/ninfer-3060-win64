# ninfer-3060-win64

在 GitHub Actions 的 `windows-2022` 上编译 **NInfer sm_86 / 28 SM（RTX 3060 GA106）** 的
Windows x64 版本，CUDA **12.8**（驱动 ≥ 527.41 即可，覆盖 Win10 的 5xx 驱动）。

## 来源

引擎源码来自 [`5258MF/ninfer-rtx3060-27b`](https://github.com/5258MF/ninfer-rtx3060-27b) 的
`bonsai2/engine`（Bonsai2 0.1.5，Apache-2.0）。上游链：Neroued/ninfer → Don-Chad/ninfer-3090 → … → 该 3060 分支。

## 本仓库的唯一改动

`bonsai2/engine/CMakeLists.txt` 把 CUDA 版本门槛从 13.1 降到 12.8：

```diff
-if(CMAKE_CUDA_COMPILER_VERSION VERSION_LESS 13.1)
+if(CMAKE_CUDA_COMPILER_VERSION VERSION_LESS 12.8)
```

代码里没有 CUDA 13 专有 API（`cuda_fp4.h` 是 12.8 引入的，`cudaLaunchKernelEx` 是 11.8+，
CUB 只用 `WarpMergeSort`/`BlockMergeSort`）。该改动已在 Linux + nvcc 12.8.93 上完整编译验证（343 个目标，0 错误）。

`sm_86` 构建下 `kTargetSmCount` 默认就是 **28**，注释写的就是 RTX 3060 GA106，不需要再改。

## 构建

Actions → `build-3060-win64` → Run workflow。约 40-60 分钟。
产物：`ninfer-3060-win64-cuda128` artifact，含 `ninfer-serve.exe` 与 cudart/cublas DLL。

## 许可

引擎 Apache-2.0，见 `bonsai2/engine/LICENSE` 与 `NOTICE`。
