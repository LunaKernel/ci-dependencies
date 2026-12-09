# Luna Kernel CI 固定依赖

本仓库制作和托管 Luna Kernel 的固定 CI 依赖、官方来源审计工具与来源元数据。归档由固定 AOSP/Linux 输入组装，日常构建通过主项目的 v1 内容协议校验和消费。

## 制作与审计

在 Linux 上准备 Bash、Git、Python 3.12+、curl、zstd 和常用 GNU 工具。主项目输入使用固定提交的 LF 检出；`.env`、回移清单和项目适配补丁必须匹配该提交。制作代码从该输入引用 `tools/ci_dependencies.py` 的 v1 协议、`patches/backport_manifest.sh` 的纯函数库与 `tools/tree_sha256.py`。

```bash
project=/path/to/android_kernel_xiaomi_sm8850
commit=$(git -C "$project" rev-parse HEAD)
bash tools/prepare_ci_dependencies.sh \
  --project "$project" --project-commit "$commit" \
  --work "$PWD/work" --output "$PWD/output/prepared-v2"
```

`--work` 默认为本仓库 `work/`，缓存官方 AOSP、stable、mainline、Kbuild 来源及 Clang/Rust/build-tools；`--output` 必须是新目录，省略时自动在 `output/prepared.*/` 创建。制作仅准备官方回移审计和工具链：来源证明检查固定仓库、提交关系、日期、patch-id、路径及项目适配，工具链保持既有安装树摘要。结果包含 `backports/manifest.json`、补丁与许可证、`backports.tar.gz`、`toolchain.tar.zst` 和三项真实摘要的 `pins.env`。新产物记录主项目提交、共享协议文件摘要和本仓库制作代码身份。

单独准备及复核来源：

```bash
bash tools/prepare_sources.sh --project "$project" --project-commit "$commit" --work "$PWD/work"
bash tools/audit_sources.sh --project "$project" --project-commit "$commit" --work "$PWD/work"
```

候选历史调查先给 `prepare_sources.sh` 加 `--audit-history`，再运行 `tools/backport_audit.sh`，传入相同三个参数。结果保存于 `work/audit/backport-<固定快照日期>/`，按主项目 `WORK_HISTORY_KEEP` 轮换本仓库的历史记录。

轻量检查：`bash tools/check.sh --project "$project"`。检查包含 shell/Python 语法、真实 Git fixture 的来源校验、拒绝错误来源/日期/祖先链、v1 导出打包消费往返及历史轮换边界。

## 发布与消费

主项目的 `.env` 固定每项依赖的下载地址和摘要。归档、生成的回移清单、工具链来源凭据及校验和随对应 [Release](https://github.com/LunaKernel/ci-dependencies/releases) 保存，不在源码根目录或本文再维护一份。更新时只发布变更的组件，保留旧 tag 和附件；标题用 `ci-deps-<短提交>`，正文只列所含组件。

## AK3 模板与固定 OTA 输入

[AK3 模板](ak3_template/)保留[上游来源](ak3_template/SOURCE.md)、[许可](ak3_template/LICENSE)和项目补丁。在对应 tag 的 Linux LF 检出中运行以下命令即可重建模板包，无需联网；BusyBox、MagiskBoot 和 Image 由主项目另行校验和组装。

```bash
mkdir -p output
python3 -I tools/pack_ak3.py --output output/ak3-template.tar.gz
```

OTA 的 `system_dlkm` 镜像直接取自目标设备的同版原厂 OTA，仅作为兼容性检查输入上传至 Release，不进 Git 或刷机包，版权与许可证归原权利人。

## 上游声明与源码定位

本仓库制作与审计脚本采用 [GPL-2.0-only](LICENSE)，上游组件保留各自许可证。

`upstream-notices/` 与同名 Release 归档保存预编译仓库的固定源码 manifest，以及 bindgen、bc、e2fsprogs、dwarves、SWIG、musl 和 erofs-utils 的许可证与版权声明。`SOURCES.json` 记录固定 URL、SHA-256 和源码提交；Clang/Rust 原有声明保留在工具链包中。

源码 manifest 记录上游制作环境。bc 的 AOSP 源码提交在 v1 制作时返回 HTTP 404，其许可证取自另行固定提交的官方 `gavinhoward/bc` 仓库，具体来源记录在 `SOURCES.json`。
