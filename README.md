# GROMACS 2026.4 预编译包（CUDA 13.5 / RTX 5070 Ti `sm_120` / AVX2_256）

适用于 **Ubuntu 24.04（WSL2）**、**NVIDIA GeForce RTX 5070 Ti（Blackwell 架构，`sm_120`）** 及支持 **AVX2** 指令集的 x86_64 CPU。已启用全 GPU 卸载所需的 CUDA 与 `cuFFT` 支持，解压后配置环境变量即可使用，省去本地源码编译时间。

> **说明**：本包依赖系统的 CUDA 13.5 运行库与 FFTW3 动态库，并非完全静态打包；不同硬件或系统版本请先核对下方兼容性要求。

---

## 📦 Release 文件说明

在 GitHub Releases 页面通常包含以下 3 个文件：

| 文件名 | 用途 |
| :--- | :--- |
| `gromacs-2026.4-cuda13.5-sm120-avx2-ubuntu2404.tar.gz` | 预编译后的 `/usr/local/gromacs` 目录压缩包 |
| `gromacs-2026.4-cuda13.5-sm120-avx2-ubuntu2404.tar.gz.sha256` | 压缩包的 SHA256 完整性校验文件 |
| `gromacs-2026.4-cuda13.5-sm120-avx2-ubuntu2404-BUILD_INFO.txt` | 构建环境、`nvcc` 版本、`ldd` 动态库及关键 CMake 参数记录 |

---

## ✅ 环境与兼容性要求

* **显卡（必须匹配架构）**：仅面向 **Blackwell `sm_120`** 编译（例如 **RTX 5070 Ti**）。在较旧架构（如 RTX 40 系列 `sm_89`）上通常无法直接运行。
* **CPU**：支持 **AVX2** 的 x86_64 处理器（不要求 AVX-512；本包使用 `AVX2_256` 构建，兼容 AMD Ryzen 9 5950X 等 Zen 3 处理器）。
* **操作系统**：**Ubuntu 24.04**（WSL2 环境构建与实测；原生 Ubuntu 24.04 在驱动和依赖版本一致时通常也兼容）。
* **NVIDIA 驱动**：需要支持 **CUDA 13.5** 或更高版本的显卡驱动（构建测试环境为 Windows 端驱动直通 WSL2，`NVIDIA-SMI 620.85.01`、`KMD Version: 621.47`、`CUDA UMD Version: 13.5`）。
* **构建测试硬件**：AMD Ryzen 9 5950X（16 核 / 32 线程）、NVIDIA GeForce RTX 5070 Ti（16 GB）、64 GB RAM。

> **WSL2 注意事项**：在 WSL2 中只需在 Windows 上安装 NVIDIA 显卡驱动，**不要**在 Ubuntu 内安装任何 Linux 版显卡驱动包（也不要运行不带版本号的 `sudo apt-get install cuda` 或官网的 `Driver Installer`），避免影响 WSL2 GPU 直通。

---

## ⚙️ 构建参数一览

| CMake / 构建选项 | 取值 |
| :--- | :--- |
| GROMACS 版本 | `2026.4` |
| `CMAKE_BUILD_TYPE` | `Release` |
| `GMX_GPU` | `CUDA`（CUDA Toolkit `13.5`，`V13.5.79`，GPU FFT 使用 `cuFFT`） |
| `CMAKE_CUDA_ARCHITECTURES` | `120`（`sm_120`） |
| `GMX_DOUBLE` | `OFF`（混合精度 `mixed`） |
| `GMX_SIMD` | `AVX2_256` |
| `GMX_MPI` | `OFF`（使用内置 Thread-MPI） |
| `GMX_OPENMP` | `ON` |
| `GMX_FFT_LIBRARY` | `fftw3`（CPU 端 FFTW3） |
| `CMAKE_INSTALL_PREFIX` | `/usr/local/gromacs` |

完整的动态库依赖与 CMake 缓存值见随包附带的 `*-BUILD_INFO.txt`。

---

## 🚀 安装步骤

### 1. 确认 WSL2 GPU 直通与驱动版本

```bash
nvidia-smi
```

确认输出中能识别到显卡，且右上角显示的 `CUDA` 版本不低于 **`13.5`**。

### 2. 安装 CUDA 13.5 Toolkit 与 FFTW3 运行库

如果 Ubuntu 内尚未安装 CUDA 13.5 工具包（或缺少 `libcufft` / `libfftw3f`）：

```bash
# 添加 NVIDIA Ubuntu 24.04 软件源
wget [https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb](https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb)
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update

# 仅安装 cuda-toolkit-13-5（不要安装驱动包或 cuda 元包）与 FFTW3 库
sudo apt-get -y install cuda-toolkit-13-5 libfftw3-dev

# 配置 CUDA 环境变量
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}' >> ~/.bashrc
source ~/.bashrc
```

*(如提示缺少其他基础库，请对照 `*-BUILD_INFO.txt` 中的 `ldd` 列表补齐。)*

### 3. 下载、校验并解压到 `/usr/local`

从本仓库的 [Releases 页面](https://github.com/<你的用户名>/<仓库名>/releases) 下载 `.tar.gz` 和 `.tar.gz.sha256` 到同一目录后执行：

```bash
PKG="gromacs-2026.4-cuda13.5-sm120-avx2-ubuntu2404"

# 校验文件完整性（输出应为 OK）
sha256sum -c "${PKG}.tar.gz.sha256"

# 若之前已有旧版 /usr/local/gromacs，建议先备份移走
# sudo mv /usr/local/gromacs /usr/local/gromacs-old

# 解压安装到 /usr/local/gromacs
sudo tar -C /usr/local -xzf "${PKG}.tar.gz"

# 写入环境变量并生效
echo 'source /usr/local/gromacs/bin/GMXRC' >> ~/.bashrc
source ~/.bashrc
```

### 4. 验证安装

```bash
gmx --version | grep -E "GROMACS version|GPU support|CUDA|FFT|SIMD|Precision"
ldd /usr/local/gromacs/bin/gmx | grep -E "cuda|cufft|fftw|gomp|not found"
```

正常情况下应看到 `GROMACS version: 2026.4`、`GPU support: CUDA`、`SIMD instructions: AVX2_256`、GPU FFT 为 `cuFFT`，且 `ldd` 输出中不应出现 `not found`。

---

## 💻 使用方法

### 推荐生产模拟命令（全 GPU 卸载）

在 Ryzen 9 5950X + RTX 5070 Ti（WSL2）测试环境下，推荐单卡运行参数如下：

```bash
gmx mdrun -v -s step7_production.tpr -deffnm step7_production_rtx5070ti \
  -ntmpi 1 -ntomp 8 -pin on -nstlist 250 \
  -nb gpu -pme gpu -bonded gpu -update gpu
```

如需在后台挂机运行（关闭终端窗口不中断）：

```bash
nohup gmx mdrun -v -s step7_production.tpr -deffnm step7_production_rtx5070ti \
  -ntmpi 1 -ntomp 8 -pin on -nstlist 250 \
  -nb gpu -pme gpu -bonded gpu -update gpu > mdrun.out 2>&1 &

# 查看实时进度
tail -f mdrun.out
```

断点续跑时，将 `-deffnm` 改回原任务前缀并加上 `-cpi 原前缀.cpt -append` 即可。

### 关于 `-nstlist 250` 的说明

* 在启用 Verlet 截断方案和正值 `verlet-buffer-tolerance`（GROMACS 默认一般为 `0.005 kJ mol⁻¹ ps⁻¹`）时，提高 `nstlist` 会由 GROMACS 自动扩大缓冲半径 `rlist`，同时保持物理截断半径 `rcoulomb` 与 `rvdw` 不变，主要用于减少 CPU 端近邻列表搜索开销。
* **使用前请先核对你的体系**：确保 `.tpr` 中开启了 `verlet-buffer-tolerance > 0`，且模拟盒最短边长明显大于 `2 × rlist`（例如 `rlist = 1.91 nm` 时盒长需明显大于 `3.82 nm`），并留意日志中是否出现 `WARNING`。

```bash
gmx dump -s step7_production.tpr 2>/dev/null \
  | grep -E "cutoff-scheme|verlet-buffer-tolerance|nstlist|rlist|rcoulomb|rvdw|dt " | head -n 20
gmx dump -s step7_production.tpr 2>/dev/null | grep -A 3 "box (3x3):"
```

如果体系盒长偏紧，或处于刚起步尚未平衡的高能阶段、严格 NVE 模拟，直接去掉 `-nstlist 250` 改用默认自动调整（测试体系下为 `nstlist 100`）即可。

---

## 📊 基准测试参考

测试体系：约 12.8 万原子（`dt = 0.002 ps`，全 GPU 卸载：`-nb gpu -pme gpu -bonded gpu -update gpu`），运行环境为 WSL2 Ubuntu 24.04 + Ryzen 9 5950X + RTX 5070 Ti。*(实际速度会随体系大小、力场、盒型及前后台负载变化。)*

### 开启 PME 自动调优（25,000 步，`-resetstep 20000`；首行为 10,000 步，`-resetstep 7000`）

| 参数组合 | `nstlist` | 自动 `rlist` | 速度 (`ns/day`) | `ms/step` | 备注 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `-ntmpi 1 -ntomp 8 -pin on` | 100（默认） | 1.412 nm | 184.751 | 0.935 | 默认参考 |
| `-ntmpi 1 -ntomp 8 -pin on -nstlist 200` | 200 | 1.718 nm | 185.866 | 0.930 | — |
| `-ntmpi 1 -ntomp 8 -pin off -nstlist 200` | 200 | 1.718 nm | 189.807 | 0.910 | — |
| `-ntmpi 1 -ntomp 16 -pin on -nstlist 200` | 200 | 1.718 nm | 190.745 | 0.906 | — |
| **`-ntmpi 1 -ntomp 8 -pin on -nstlist 250`** | **250** | **1.91 nm** | **197.924** | **0.873** | **测试最优（`147.030 Matom*steps/s`）** |
| `-ntmpi 1 -ntomp 8 -pin on -nstlist 300` | 300 | 2.118 nm | 184.285 | 0.938 | `rlist` 偏大导致 GPU 计算膨胀 |

### 实测不建议开启的选项（WSL2 环境）

* **`GMX_CUDA_GRAPH=1`**：在当前 WSL2 环境下反而变慢（例如 `-notunepme`、`nt8`、`nstlist 200` 对比中从 `191.684 ns/day` 降至 `179.064 ns/day`）。
* **`OMP_WAIT_POLICY=PASSIVE`**：线程休眠唤醒延迟过高，实测 `-notunepme`、`nt8` 下从 `184.801 ns/day` 降至 `147.676 ns/day`。
* **过高线程数（如 `-ntomp 24 / 32`）**：在 16 物理核的双 CCD 架构（5950X）上容易引入超线程争抢与跨 CCD 同步开销，一般建议先从 `-ntomp 8` 开始。

---

## 🔧 常见问题排查

* **报错 `error while loading shared libraries: libcudart/libcufft/libfftw3...`**
  确认已按步骤安装 `cuda-toolkit-13-5` 与 `libfftw3-dev`，且已执行 `source ~/.bashrc` 使 `LD_LIBRARY_PATH` 包含 `/usr/local/cuda/lib64`。
* **报错 `no kernel image is available for execution on the device`**
  当前显卡的计算能力不是 `sm_120`。本预编译包仅针对 `sm_120` 构建，其他架构需要从源码重新指定 `-DCMAKE_CUDA_ARCHITECTURES=<架构代号>` 编译。
* **短基准测试报错 `PME tuning was still active when attempting to reset mdrun counters`**
  RTX 5070 Ti 单步耗时较短，PME 自动调优可能尚未在较早的 `resetstep` 前收敛。对比不同参数时可加 `-notunepme` 固定网格，或将步数拉长（如 `-nsteps 25000 -resetstep 20000`）。
* **任务管理器显示 CPU 总占用只有约 25%–30%，正常吗？**
  在 32 逻辑处理器上运行 `-ntomp 8` 且全 GPU 卸载时，理论 GROMACS 线程占用即为 `8 / 32 = 25%`，加上系统与 WSL2 开销合计约 `30%` 左右属于正常现象；请以实时 `ns/day` 和 `nvidia-smi` 状态为准。

---

## 🗑 卸载方法

```bash
sudo rm -rf /usr/local/gromacs
```

然后打开 `~/.bashrc`，删掉 `source /usr/local/gromacs/bin/GMXRC` 这一行即可。

---

## 📌 许可与免责声明

* GROMACS 为开源分子动力学软件，相关权利与许可遵循官方开源协议。
* 本预编译包仅供个人学习与科研环境快速部署参考；在用于正式科研计算前，建议先运行短测试核对体系能量、温度、压强与报错日志均无异常。
