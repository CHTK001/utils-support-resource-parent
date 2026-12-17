模块：utils-support-resource-parent｜仓库：utils-support-resource-parent｜路径：utils-support-resource-parent｜构建：pom.xml｜最后更新：2026-12-17

## 1. 模块说明

- 一句话定位：大体积数据文件分发仓库（词典、模型等），通过 Maven 依赖引用（utils-support-resource-parent，utils-support-resource-parent）
- 依赖方向：上游（本模块依赖）／下游（依赖本模块）
- 边界：归属本模块的业务／不归属（见规则.md R1/R2）
- 装配入口：无 Spring 装配入口（纯库；依据：无 AutoConfiguration.imports、无 @SpringBootApplication）
- 协作契约：提供 SPI：无；消费 SPI：无（ServiceProvider.of 命中 0 处）
- 协作契约（与相邻模块）：

## 2. 功能矩阵

| 功能 | 状态 | 依据 |
| --- | --- | --- |
| 聚合子模块 utils-support-resource-emoji | 支持 | 构建清单 modules/workspaces：utils-support-resource-emoji |
| 聚合子模块 utils-support-resource-pinyin | 支持 | 构建清单 modules/workspaces：utils-support-resource-pinyin |
| 聚合子模块 utils-support-resource-ip2region | 支持 | 构建清单 modules/workspaces：utils-support-resource-ip2region |
| 聚合子模块 utils-support-resource-qqwry | 支持 | 构建清单 modules/workspaces：utils-support-resource-qqwry |
| 聚合子模块 utils-support-resource-geonames | 支持 | 构建清单 modules/workspaces：utils-support-resource-geonames |
| 聚合子模块 utils-support-resource-geolite2 | 支持 | 构建清单 modules/workspaces：utils-support-resource-geolite2 |
| 聚合子模块 utils-support-resource-filestorage | 支持 | 构建清单 modules/workspaces：utils-support-resource-filestorage |
| 聚合子模块 utils-support-resource-vnc | 支持 | 构建清单 modules/workspaces：utils-support-resource-vnc |
| 聚合子模块 utils-support-resource-tshark | 支持 | 构建清单 modules/workspaces：utils-support-resource-tshark |
| 聚合子模块 utils-support-resource-rdp | 支持 | 构建清单 modules/workspaces：utils-support-resource-rdp |
| 聚合子模块 utils-support-resource-openembed | 不支持 | 该模块目录只有空 `src/`+`target/`、无 `pom.xml` 且 git 无任何历史文件（`git status`/`git log` 均空），2026-12-17 已从根 POM `<modules>` 移除；目录本身未删除，待确认真实来源后再决定补回或清理 |

## 3. SPI 支持矩阵

| SPI 接口 | 别名 | 实现类 | 所在模块 | 状态 | 依据 |
| --- | --- | --- | --- | --- | --- |
| 无 | - | - | utils-support-resource-parent | 不支持 | 扫描依据：META-INF/extensions 索引 0 条、@Spi 命中 0 处（无 @Spi 登记）、ServiceProvider.of 命中 0 处；本模块无 SPI 提供与消费 |

## 4. 任务：已完成

- ~~功能矩阵与 SPI 矩阵扫描填充~~（2026-12-14，证据：源码扫描 SPI 索引/@Spi/端点/依赖，汇总 temp/module-fill-report.txt；gen-module-docs -Verify）
- ~~补 GraalVM Native 双形态 Maven 契约（native profile）~~（2026-12-16，证据：根 POM 增自足 `native` profile（默认 `chua.native.skip=true`、`native-maven-plugin` 1.1.1、两处 skip 绑定、`-H:+ReportExceptionStackTraces`）；POM 解析通过、编码 `BOM=0`；`-Pnative` 校验被既有破损子模块 `utils-support-resource-openembed`（目录缺 pom.xml）挡住，与本改动无关）

- ~~修复整仓 mvn 失败（openembed 缺 pom.xml）~~（2026-12-17，证据：该目录 `src/`/`target/` 文件数均为 0、`git log`/`git status` 对该路径无任何记录，确认为空壳目录，已从根 POM `<modules>` 移除；`mvn -o -B validate -Pnative` **BUILD SUCCESS**，11 个模块全 SUCCESS、0.466s）

## 5. 任务：进行中

- 暂无

## 6. 任务：未完成

- `utils-support-resource-openembed` 目录（空 `src/`、空 `target/`）已于 2026-12-17 从根 POM `<modules>` 移除，不再参与构建；目录本身仍在磁盘上，如需恢复该资产模块须补回 `pom.xml` 与 `src` 内容，否则应整体删除（待确认来源，属既有遗留）。

## 7. 上下文说明（大任务后必更新）

- 关键类/入口：未识别到显式入口类（见 §2 扫描范围）
- 当前有效口径：SPI 口径：ServiceProvider + META-INF/extensions 索引 + @Spi，名称规范化大写（全局 §SPI 口径）；直接依赖 0 个内部模块
- 易踩坑：本仓库为资源/资产仓库，无 Spring Boot 宿主；`native` profile 默认跳过，只有模块声明 `chua.native.mainClass` 且把 `chua.native.skip` 置 `false` 时才会真正调用 native-image。2026-12-17 之前 `utils-support-resource-openembed`（空壳目录）被登记在 `<modules>`，使整仓任何 mvn 命令报 `Child module ... does not exist`；已移除登记，整仓 `validate -Pnative` 恢复通过。
- 最近一次大任务结论：2026-12-17 从 `<modules>` 移除空壳 `utils-support-resource-openembed`，整仓 `mvn -o -B validate -Pnative` BUILD SUCCESS（11/11）；native profile 契约不变（2026-12-16 落地，默认构建不变）。
