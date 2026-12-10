更新日志
====================

v0
------------------
start——2026/12/8
release——2026/12/8

### 0-1208-by-GNOD728

该日志由Deepseek V4.1 flash生成

- 建立仓库并首次上传，以打包好的《冬季战场：极地潜兵 测试版》资源包（约 13.8 MB）作为起点
- 引入 LICENSE.txt，沿用上游许可方案：文本、图像及其他美术资源采用 CC BY-NC-SA 4.0，代码采用 LGPL-2.1-or-later
- README 仅作占位说明，尚未记录更新日志


v0.01
------------------
start——2026/12/8
release——2026/12/8

### 0.01-1208-by-GNOD728

该日志由Deepseek V4.1 flash生成

- 资源包由「整包 zip」改为「散装源码」入库，删除 13.8 MB 的测试版压缩包，改为逐文件管理与对比
- 压缩包解出 73 个文件（约 13.88 MiB），并补入包内缺失的 LICENSE.txt
- sounds.json 由 zip 内的 2 个音效事件扩充至 32 个，覆盖猪灵、猪灵蛮兵、末影龙、末影人、猫、凋灵、僵尸、山羊角、唱片等全套替换
- 随包解出 64 条音效：猪灵 26、猪灵蛮兵 8、山羊角 8、唱片 6、末影龙 5、末影人 3、僵尸 3、猫 2、凋灵 1，另有末地 Boss 战音乐与升级音效各 1 条
- 随包解出 pack.mcmeta、pack.png，以及旗帜与盾牌的 flower、globe 共 4 张纹理
- zh_cn.json 沿用 zip 内版本（238 个键值，仅统一了换行符）
- README 扩写至 223 行，补齐项目说明与历史更新日志


v0.1 【名字待会再起】
------------------
start——2026/12/8
release——2026/12/

### 0.1-1208-by-GNOD728/CE_PT

- 通过sounds.json，使得极地潜兵支持冬季战场1.0.6+的版本
- 开始使用Git进行版本控制
- 上传到Github，极地潜兵加入到多人协作中

### 0.1-1209-by-Deepseek/CE_PT

- 处理了因为**不小心**导致的Git历史错乱的问题
- 补写了更新日志
- 加入了AGENTS.md

### 0.1-1210-by-Hy4/CE_PT

该日志由Hy4 flash生成

- 将sounds.json及其附属音效从赛扬的冬季战场v1.0.4时代的`minecraft:`命名空间与生物路径，升级到v1.0.7的`djzc444:`命名空间与语义路径
- 通过SHA-256哈希比对去重：原64条音效中有57条与v1.0.7字节完全一致，予以删除，改由叠放的基础包提供
- 保留7条极地潜兵独有音效并迁入`assets/djzc444/sounds/`：末影龙死亡音效由`mob/enderdragon/end.ogg`重命名为`msg/game/win.ogg`，与v1.0.7的`msg/game/falied`（失败）对应，作为胜利提示音；另有6张唱片（`records/blocks`、`chirp`、`pigstep`、`relic`、`strad`、`wait`），保留极地潜兵自有音频以覆盖基础包
- 依据数据包`djzc444`中`game/end_ct`、`game/end_t`的调用确认`entity.ender_dragon.death`为胜利方音效、`entity.wither.death`为失败方音效，据此确定重命名方案
- 移除与v1.0.7同哈希的`lang/zh_cn.json`及旗帜盾牌flower、globe共4张纹理，本包进一步精简为纯增量补丁

#### BUG修复
- 对sounds.json去重：事件由32个精简至7个，删除全部指向基础包音效的重复事件定义，仅保留引用本包独有音效的事件，防止其他包的改动被replace掉