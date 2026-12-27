# SkinsRestorer — LMili 适配版

- 原仓：https://github.com/SkinsRestorer/SkinsRestorer （克隆时 HEAD `24516ab`，2026-12-20，版本 15.12.8-SNAPSHOT）
- 协议：GPL-3.0，保留原仓 `LICENSE` 与署名
- 上游已有 Folia 支持：`multiver/bukkit/paper` 的
  `FoliaSchedulerProvider`（async/global/entity 走 Folia scheduler），
  `SRBukkitAdapter` 按 `FoliaSchedulerProvider.isAvailable()`
  （Server 存在 getAsyncScheduler 方法）优先选用，Bukkit 实现兜底。
  LMili 基于 Folia，该检测在 LMili 上应命中 Folia 路径；
  本适配保留 Folia 路径，未引入 LMili 统一调度适配层。

## 改动清单

- 新增 `bukkit/src/main/resources/lmili.json`：id `lmili.skinsrestorer`，
  通用插件声明 `"mainClass":"net.skinsrestorer.bukkit.SRBukkitBootstrap"`，
  trust `LOCAL`，dependencies `[]`，version `15.12.8`。随 bukkit 模块
  资源进 shadow jar 根目录（上游 processResources 的变量展开只作用于
  plugin.yml 等列明文件，不影响 lmili.json）。
- `bukkit/src/main/resources/plugin.yml`：已有 `folia-supported: true`，
  新增 `mili-supported: true`。
- `bukkit/build.gradle.kts`：新增
  `compileOnly("io.github.xucy10:lmili-api:26.2-R0.3")`
  （与已有 spigot-api compileOnly 双依赖，运行时由服务端提供）。

## 已知限制（未改，如实记录）

- 自建线程保留：shared 模块 `SRCommandManager` 的单线程 scheduled
  executor、内嵌 bStats 线程。均未改走 LMili 统一调度。
  （mod 模块的线程池不在 bukkit jar 内。）
- 只打包 bukkit 模块；bungee/velocity/mod/universal 未适配。
- 上游多版本 mappings 模块照常打入 jar，体积与上游一致。

## 验证结果

- 仅静态核查：lmili.json 为合法 JSON 且 mainClass 类文件存在；
  plugin.yml 含 folia/mili-supported；workflow YAML 合法。
- 按用户指令未做本地构建，构建与 jar 内含 lmili.json 由 CI
  （JDK 25，`bash gradlew :skinsrestorer-bukkit:shadowJar`）验证。
- 未做 LMili 实机运行验证。
