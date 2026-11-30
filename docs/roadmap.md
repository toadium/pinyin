# 路线图

## 版本 0.8.2（当前）

- ✅ 补齐 pypinyin 词库来源链上游版权声明（回应初审驳回）
  - `LICENSE` 增列 mozillazg（pypinyin / phrase-pinyin-data）上游版权声明
  - 新增 `NOTICE`：完整来源链 + 逐字上游版权声明 + SHA256 + 处理口径
  - `data/README` · `README` · `README.mbt.md` · 申报书同步 pypinyin 来源链与许可
- ✅ 版本 / 日期 / 门禁数据校准（check_docs 81 项）
- ✅ 发布至 mooncakes（`walkzzz/pinyin@0.8.2`）

## 版本 0.8.1

- ✅ 文档一致性更新：README、14 个包级 README、docs（architecture / api）与真实代码接口面对齐
  - 双拼（shuangpin）能力补入特性列表 / 对比表 / 接口表 / 示例 / 字典表各处
  - 修正 api.md 编辑距离签名（真实 `(String, String) -> Int32 raise PinyinError`）
  - 补入 core 声母韵母、convert 简→繁与通用拼音、input 学习/评分配置等缺失接口
  - 统一测试口径（328 / 后端，四后端共 1312）
- ✅ 发布至 mooncakes（`walkzzz/pinyin@0.8.1`）

## 版本 0.8.0

- ✅ 新增 `shuangpin` 包：小鹤/自然码双拼 ↔ 全拼，接入输入法
- ✅ 输入法：简拼、常用词表（151 词）+ pypinyin 大词库（47,110 词组）、用户选择学习重排
- ✅ 消歧：词级优先 + 句内最大匹配 + 带调 bigram，常用多音词准确率 99.5%（基线 68.0%）
- ✅ 测试 302 → 328 / 后端（四后端共 1312）

## 版本 0.7.0

- ✅ 输入法候选排序修复：常用字优先（GB2312 一级 3755 字 + 高频字序）
  - "nihao" → "你好"、"zhongguo" → "中国"
  - 候选按文本去重，消除重复项
- ✅ 变调同音误伤修复：一/七/八/不 增加原调守卫，避免 "qǐ" 被当作 "七"
- ✅ 规范化边界修复：轻声数字 5 正确去除，空串不再返回 "5"
- ✅ 测试 225 → 302 / 后端（四后端共 1208）
- ✅ 核心覆盖率 93.0%，覆盖率门禁（总 ≥92%，每包 ≥85%）
- ✅ 变异测试 13/13 KILLED
- ✅ CI 多 job：quality / test×4 / coverage / docs / mutation（手动）

## 版本 0.6.0

- ✅ 输入校验强化：segment/fuzzy/edit_distance/lm/input/search 空串与非法参数抛 PinyinError
- ✅ 扩展点增强：add_fuzzy_rules、InputScoringConfig、set_scoring_config
- ✅ 错误路径测试补全（21 个）
- ✅ README 适用/不适用场景 + 6 条 FAQ + CONTRIBUTING.md
- ✅ 测试 207 → 225 / 后端（900 总量）

## 版本 0.5.0

- ✅ 新增 `lm` 包：N-gram 语言模型
  - unigram / bigram / trigram 频率表（从 data 包字典自动构建）
  - Laplace 平滑 + Katz 回退
  - 句子对数概率（bigram / trigram）
  - 困惑度评估（bigram / trigram）
  - LMStats 统计信息查询
- ✅ 新增 `input` 包：拼音输入法引擎
  - PinyinInputEngine：Beam Search 解码 + LM 评分
  - InputCandidate 候选结构（text / score / segments）
  - 单条/全切分路径候选生成
  - 可配置 beam 宽度，候选去重排序
- ✅ 依赖拓扑扩展：`lm(core+data+math)` → `input(core+segment+reverse+lm+math)`
- ✅ 测试数量：151 → 169 / 后端（共 676 测试，四后端全通过）
- ✅ 项目叙事重构：去除"移植"定位，强调自研算法能力

## 版本 0.4.0

- ✅ 架构重构：3 包 → 10 包扁平多根布局（参照 owl-mbt 项目理念）
  - core（零依赖）：PinyinFormat / PinyinError / FuzzyRule / PinyinTrie / 声调转换
  - data（零依赖）：4 张字典字面量
  - convert（core+data）：PinyinHelper / ChineseHelper / 字典视图常量
  - reverse（core+data）：拼音→汉字反向查找
  - segment（core）：Trie+DP 拼音分词
  - fuzzy（core+reverse）：BFS 模糊匹配
  - disambiguate（core+convert）：Viterbi+bigram 多音字消歧
  - search（core+convert+segment+fuzzy）：倒排索引搜索
  - tone（core）：声调变调规则
  - normalize（core+segment+fuzzy）：规范化 + 编辑距离
- ✅ 根包改为文档入口（不导入任何子包），用户直接导入子包
- ✅ PinyinError 变体从 `PinyinError(String)` 改为 `InvalidInput(String)`
- ✅ 解决 MoonBit [0073] 跨包 bug：添加 `pub fn raise_invalid_input` 包装函数
- ✅ 黑盒测试迁移到各自子包目录，白盒测试拆分到 core / convert
- ✅ 测试数 144→151/后端（四后端共 604 测试全通过）
- ✅ CI 升级为严格模式 `--target all --warn-list +73 --deny-warn`
- ✅ 文档全面更新：README / README.mbt.md / docs/ / AGENTS.md / CHANGELOG.md
- ✅ 新增七变调/八变调规则（tone 包，5 类变调）
- ✅ 新增 3 组模糊规则：f↔h, an↔ang, ong↔eng（fuzzy 包，9 组规则）
- ✅ 新增 PinyinStreamProcessor 流式处理接口（convert 包，逐字符输入实时输出）

## 版本 0.3.0

- ✅ 多音字上下文消歧（PinyinDisambiguator：Viterbi + bigram 词频模型）
- ✅ 拼音搜索索引（PinyinSearchIndex：倒排索引，首字母/连续拼音/模糊搜索）
- ✅ 声调变调规则（ToneSandhiHelper：三声变调/一变调/不变调）
- ✅ 拼音编辑距离（PinyinEditDistance：音节级 Levenshtein + 模糊距离）
- ✅ 拼音规范化（PinyinNormalizer：大小写/数字调→带调标记/v→ü/声调位置纠正）
- ✅ 公开 API 33→45

## 版本 0.2.0

- ✅ 拼音→汉字反向查找（ReversePinyinHelper：无调/带调/数字调）
- ✅ 拼音分词（PinyinSegmenter：Trie+DP，全切分/最优切分/可切分判断）
- ✅ 模糊匹配（FuzzyPinyinHelper：6 组规则，BFS 扩展/等价判断/模糊反向查找）
- ✅ PinyinTrie 数据结构（~420 拼音音节，自研 Trie）
- ✅ FuzzyRule 枚举（Prefix / Suffix）

## 版本 0.1.1

- ✅ 源码布局重构：`src/` → 根目录（对齐 chrono_tz-mbt 约定）
- ✅ 多后端支持：wasm / wasm-gc / js / native
- ✅ 严格模式 `--warn-list +73 --deny-warn` 四后端全绿
- ✅ Warning 全面治理：[0025] + [0020] + [0073]
- ✅ AGENTS.md 创建，docs/ 开发文档补充
- ✅ 白盒测试补充，字典视图共享引用验证

## 版本 0.1.0（初始）

- ✅ 核心移植：pinyin4cj Cangjie → MoonBit
- ✅ 4 张字典：chinese(2533) + pinyin(20903) + mutil(843) + tongyong(82)
- ✅ PinyinHelper API + ChineseHelper API + PinyinFormat + 自定义字典扩展
- ✅ CI：check --target all + test + fmt --check

## 未来计划

- 扩充高频词/词组数据，持续提升输入法候选质量
- 外部语料训练的可插拔 N-gram 模型
- 更多字典格式与方言模糊规则
- 拼音→汉字反向查找的声调精确匹配
