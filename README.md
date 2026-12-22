![Land Clearance · ROS 2 HUMBLE   /   GAZEBO 11](.github/overview.svg)

# 陆地障碍物清除 · 靶子你别动队

在 Gazebo 中验证地面图像匹配、导航和返航。三组布局已完成本地四点任务，官方平台验收和命中率仍待确认。

**[源码](src/land_clearance/)　 · 　[快速检查](scripts/verify.sh)　 · 　[验证记录](docs/verification.md)**

## 本地验证

从 GitHub 克隆后，先在已配置的 Ubuntu 环境运行 [快速检查](scripts/verify.sh)。下述 Windows 启动器和 deliverables 交付包未随此仓库提供。

仅在原 Windows 工作站可双击 `05-run-full-mission.cmd` 重跑。先关闭已有 Gazebo，不要同时启动旧 02-start-navigation.cmd。脚本自动构建、运行并保存录像和日志。Gazebo 为物理仿真，RViz 为导航可视化，均在 WSL Ubuntu-22.04 中运行。

仓库内可查阅[本地验证记录](docs/verification.md)和[平台兼容性审查](docs/platform-compatibility-audit-20261021.md)。

本机完整验证：`bash scripts/verify-local.sh`，包括 67 项单元测试、构建、隔离 ROS 检查与提交包干净重建。快速检查：`bash scripts/verify.sh`。真实实验记录在 reports/（不入 Git）。
本地启动器在训练期间暂停 Linux 校时并在退出时恢复原状态，避免已复现的系统时钟回拨；中断时等待任务清理。该措施不进入平台源码包，详见 docs/adr/002-local-clock-isolation.md。
原工作站的依赖清单位于 `../setup-logs/installed-packages.tsv`，未包含在仓库中。
设计与计划见父目录 docs/superpowers。不得将本地发射记录描述成官方命中得分。

本地构建：先加载 ROS Humble，再运行 `bash scripts/build-local.sh`。
默认构建缓存位于 Linux `$HOME/contest-cache`，源码留在本目录。
速度仲裁的 ROS 传输测试需先加载该缓存的 install/setup.bash，
再执行 `ROS_DOMAIN_ID=71 python3 tools/check_gate.py`。该测试域与仿真隔离。
速度仲裁需要每 0.5 秒以内收到一次模式心跳，速度命令超时 0.3 秒停车。
导航输出必须重映射到 `/mission/nav_vel` 后才能接入，不能与官方导航直接并行控制 `/cmd_vel`。
