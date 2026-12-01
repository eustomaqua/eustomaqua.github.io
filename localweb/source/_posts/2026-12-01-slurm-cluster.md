---
title: HPC 集群 +Slurm 使用
date: 2026-11-21
updated: 2026-11-21
categories:
  - Records
tags:
---



Slurm 是运行在 Linux 集群上的开源资源管理与作业调度软件。集群是由多台服务器/节点通过网络连接组成的硬件与基础系统，用来共同完成计算或存储任务；Slurm 就像安装在集群上的“大管家/调度员”，负责把算力分配给不同用户和任务。

Slurm 常用命令

```shell
$ squeue -u <username>
$ sacct           # 查看已完成或运行中作业的历史与资源记账信息
$ sinfo

$ sbatch job.sh
$ scancel <job-id>       # 取消指定作业
$ scancel -u <username>  # 取消当前用户所有作业

$ # 申请计算资源并启动交互式 Shell
$ salloc -N 1 -n 4 --gres=gpu:1  # 申请1个节点 4块cpu核心 1块gpu
$ # 在分配的资源上直接运行命令或并行任务（常用于交互式调试或sbatch脚本内部）
$ srun --pty bash       # 直接进入交互式终端
$ srun python train.py  # 在已分配资源中运行程序
```

```shell
#!/bin/bash

#SBATCH --job-name=serial       # Job name
#SBATCH --ntasks=1              # Run on a single CPU
#SBATCH --time=00:05:00         # Time limit hrs:min:sec

#SBATCH --mail-type=END,FAIL    # Mail events
#SBATCH --mail-user=@ufl.edu    # Where to send email
#SBATCH --mem=1gb               # Job memory request
#SBATCH --output=serial_%j.log  # Standard output and error log

pwd; hostname; date
module purge
module load python
echo "Running plot script on a single CPU core"
python /data/training/Slurm/plot_template.py
date
```

https://docs.rc.ufl.edu/scheduler/sample_job_scripts/


```shell
#!/bin/sh
#SBATCH --job-name=MyJob
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --time=2-00:00:00
#SBATCH -p gpu
#SBATCH --gres=gpu:1

#!/bin/bash
#SBATCH --account=MyAcct
#SBATCH --gres=gpu:1

#SBATCH -A MyAcct
#SBATCH -J MyJob
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 01:00:00

#SBATCH -o slurm-%j.out
#SBATCH -e slurm-%j.err
#SBATCH --nodes=1
#SBATCH -ntasks-per-node=1
#SBATCH --cpus-per-task=8
nvidia-smi
```


计算集群 (又称计算机集群, computer cluster) 是将多台独立的计算机或服务器通过高速网络连接，由统一软件调度协同工作的系统。对外能像一台单一的高性能计算机一样运行和提供服务，通常比性能或可用性相当的单台计算机更具成本效益。其主要类型包括

• 高性能计算（HPC）集群：将算力集中用于大规模并行计算，常见于科学仿真和模型训练。
• 高可用性（HA）集群：通过冗余和故障转移机制减少宕机时间，保障服务持续运行。
• 负载均衡集群：将大量并发访问或请求分散到多个节点，避免单点过载


在 Slurm 的 sbatch 脚本中，通常使用 --gres 或 --gpus 参数申请 GPU，并配合 -p（--partition）指定 GPU 分区。

常用参数

- 按卡数申请（最通用） `#SBATCH --gres=gpu:2` 申请2张
- 指定GPU型号（需集群配置支持） `#SBATCH --gres=gpu:a100:2`
- 按任务/节点分配
  `#SBATCH --gpus=2` 共申请2张
  `#SBATCH --gpus-per-task=1` 每个任务1张
  `#SBATCH --gpus-per-node=4` 每个节点4张
- 指定分区/队列 `#SBATCH -p gpu` 具体分区名以所在集群为准

注意事项

• 物理卡号由调度器分配：常规情况下只需申请“数量”而非具体编号，Slurm 会自动分配空闲卡并设置 CUDA_VISIBLE_DEVICES；若需绑定特定映射，可查阅 [火山引擎](https://www.volcengine.com/article/3402104) 中的 --gpu-bind 用法。
• 参数名称视集群版本/配置而定：部分集群更习惯 --gres=gpu:N，部分支持 --gpus 系列参数，若报错可参考 [Read the Docs](https://shaoska-user-guide.readthedocs.io/zh-cn/latest/docs/jobs/slurm-gpu.html) 或所在超算中心的帮助文档。


<!--
https://liulab.fudan.edu.cn/submit_jobs.html
-->
