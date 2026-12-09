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

## 固定版本

回移包和 manifest 使用 `ci-deps-v1-55da902`，工具链使用 `ci-deps-v1-3fc59ff`。按精确 tag 下载；原始制作身份以各自的 manifest 或 provenance 为准。

| 文件 | SHA-256 |
| --- | --- |
| `backports.tar.gz` | `76163ec90771513315ebfe5ce763066c3e20def3e078cf4a5107872b0808dd9a` |
| `backports-manifest.json` | `986616a0a25761d905906982789e906d417cf853ad4b67dd28b09dcdb0f509c2` |
| `toolchain.tar.zst` | `65e911abbba148cac0d81f2678f1a4282da513f8f7004e8cc263bdaccc573fe6` |

工具链安装树 SHA-256：`9ac803933946fd3dff326f8da8853fc5b23ae7da613f6ceb611d8cc5587bf985`。归档与安装树分别校验。

补丁包保存实际补丁、逐文件摘要、许可证、官方来源、提交关系与制作身份。工具链包保存安装目录和 `provenance.json`。

主项目以受版本控制的摘要接受依赖，并执行内容、工具身份、补丁应用与构建检查。更新依赖时重新审计固定官方输入，在干净环境复核后发布新版本，保留既有版本。

## AK3 模板与固定 OTA 输入

`build-inputs-v1-d082477` 的迁移来源为主项目提交 [`d082477a5979db3d7504c4599df2851d21a1a453`](https://github.com/LunaKernel/android_kernel_xiaomi_sm8850/tree/d082477a5979db3d7504c4599df2851d21a1a453)。`ak3_template/` 的 9 个文件按该提交的 Git blob 原字节迁入，保留 [AnyKernel3 许可原文](ak3_template/LICENSE)、`SOURCE.md` 与 `luna.patch`。AnyKernel3 脚本上游为 [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3)，固定提交 `41f04bdb4ee30a44e429c2c1131d5e8bb32b15f1`；arm64 工具来源另见模板的 `SOURCE.md`。

在 Linux 上用本仓库 `build-inputs-v1-52f5cb9` 的 LF 源码检出重建当前模板包，仅需 Python 3 标准库，无需主仓、网络或预制刷机 ZIP：

```bash
mkdir -p output/build-inputs-v1-52f5cb9
python3 -I tools/pack_ak3.py --output output/build-inputs-v1-52f5cb9/ak3-template.tar.gz
```

归档仅含 `ak3_template/` 源码目录，文件权限固定为 `0644`、目录为 `0755`，tar 使用 USTAR、uid/gid/mtime 为 0、用户名和组名为空；gzip 文件名为空、mtime 为 0、压缩级别为 6。制作入口拒绝覆盖已有文件。BusyBox、MagiskBoot 和 Image 不包含在模板包内，仍由主项目校验并组装。

| 当前资产 | Release tag | 字节数 | SHA-256 |
| --- | --- | ---: | --- |
| `ak3-template.tar.gz` | `build-inputs-v1-52f5cb9` | 20,985 | `2cdf785bc75131a4c9a3cdec22d585637fbae2363f90eaca8e1396e87171f68a` |
| `system_dlkm-os4.0.8.0.img` | `build-inputs-v1-3fe061c` | 17,281,024 | `e5bd0933a42c562c174815891a3179b7f036da47295889025cc48e78e2f71352` |

完整 `ak3_template/` 树按主项目 `tools/tree_sha256.py` 格式、实际 Linux `0644` 文件计算的 SHA-256 为 `d8d3210fd4c3b72174138dd2d6e5a11a6203e95cd5a96580314131618750841b`。主项目继续独立固定并校验归档、目录与镜像摘要。

`ci-deps-3fe061c` 仅发布小米 17 `pudding` 的 `OS4.0.8.0.XPCCNXM` 原始 `system_dlkm` 镜像。镜像用于静态兼容性检查，不进 Git 或刷机包，版权与许可证归原权利人。AK3 模板、工具链与回移包仍从各自原 tag 获取。依赖 Release 标题统一为 `ci-deps-<短提交>`，正文只列该次发布的组件；整理历史标题和正文不改 tag 或附件。

## 上游声明与源码定位

本仓库制作与审计脚本采用 [GPL-2.0-only](LICENSE)，上游组件保留各自许可证。

`upstream-notices/` 与同名 Release 归档保存预编译仓库的固定源码 manifest，以及 bindgen、bc、e2fsprogs、dwarves、SWIG、musl 和 erofs-utils 的许可证与版权声明。`SOURCES.json` 记录固定 URL、SHA-256 和源码提交；Clang/Rust 原有声明保留在工具链包中。

源码 manifest 记录上游制作环境。bc 的 AOSP 源码提交在 v1 制作时返回 HTTP 404，其许可证取自另行固定提交的官方 `gavinhoward/bc` 仓库，具体来源记录在 `SOURCES.json`。
