# 平台采集策略

## 五平台概览

| 平台 | strategy | 核心采集命令 | 评论采集 | 用户画像 |
|------|----------|-------------|---------|---------|
| **微博** weibo | cookie | `search`, `hot` | `comments <url>` | 泛大众，热搜驱动 |
| **知乎** zhihu | cookie | `search`, `hot`, `question` | `question <id>` | 高知/深度讨论 |
| **B站** bilibili | cookie | `search`, `hot`, `ranking` | `comments <url>` | 年轻人/二次元 |
| **小红书** xiaohongshu | cookie | `search`, `note` | `comments <url>` | 女性为主/生活方式 |
| **抖音** douyin | cookie | `hashtag`, `videos` | `videos <hashtag>` | 泛大众/短视频 |

所有平台均需Chrome登录状态 + OpenCLI扩展。

---

## 微博 (weibo)

**特点**：信息流最快、热搜驱动、短文本为主、转发链复杂

**采集命令**：
```bash
# 1. 关键词搜索（主采集渠道）
opencli weibo search "<关键词>" --limit 50 -f json

# 2. 热门话题（发现关联话题）
opencli weibo hot -f json

# 3. 用户主页（针对关键KOL/当事人）
opencli weibo user <user_id> -f json

# 4. 单条微博评论（对高互动微博深入采集）
opencli weibo comments "<post_url>" --limit 100 -f json

# 5. 用户历史（排查串子号）
opencli weibo feed <user_id> --limit 30 -f json
```

**大规模采集技巧**：
- 用多个关键词变体并行搜索（如"XX手机发热""XX散热""XX烫手"）
- 对热搜话题用 `comments` 翻页采集评论
- 微博的 `limit` 参数可能受平台限制，实际返回可能少于请求值

**数据字段关注**：
- `url` — 用于报告中超链接
- `author` — 用于串子分析（账号年龄、历史）
- `likes` / `reposts` / `comments_count` — 互动量

---

## 知乎 (zhihu)

**特点**：长文本为主、深度讨论、问答结构、有理有据

**采集命令**：
```bash
# 1. 关键词搜索
opencli zhihu search "<关键词>" --limit 50 -f json

# 2. 热榜（发现当日热门问题）
opencli zhihu hot -f json

# 3. 问题详情+回答
opencli zhihu question <question_id> --limit 20 -f json
```

**知乎特有问题**：
- `zhihu search` 返回的是搜索结果（问题/文章），不是直接的评论
- 需要通过 `zhihu question <id>` 获取回答内容（评论就是回答本身）
- 知乎的回答本身就是长文本，分析时需要重点关注论据和逻辑

**大规模采集技巧**：
- 搜索返回多个问题后，对每个高关注度问题（>100回答）用 `question` 命令获取前20条高赞回答
- 知乎热榜是发现新兴舆情的信号源

---

## B站 (bilibili)

**特点**：视频评论+弹幕文化、社区梗浓度最高、"抽象"评论集中地

**采集命令**：
```bash
# 1. 关键词搜索（返回视频）
opencli bilibili search "<关键词>" --limit 50 -f json

# 2. 热门榜单
opencli bilibili hot -f json
opencli bilibili ranking -f json

# 3. 视频评论（对高播放量视频深入采集）
opencli bilibili comments "<video_url>" --limit 100 -f json

# 4. 视频详情
opencli bilibili video "<video_url>" -f json
```

**B站特有问题**：
- B站是"抽象文化"的发源地之一，评论中 `abstract` 和 `ironic` 比例显著高于其他平台
- 弹幕和评论是两套数据，opencli目前只支持 `comments`
- 评论区的"楼中楼"回复往往是信息量最高的地方

**大规模采集技巧**：
- 搜索结果按播放量排序，优先采集高播放视频的评论
- B站评论区通常只需要前100条热评就能抓住主流舆情（评论排序机制较好）

---

## 小红书 (xiaohongshu)

**特点**：种草/避雷文化、图文为主、女性视角、真实体验分享

**采集命令**：
```bash
# 1. 关键词搜索（笔记）
opencli xiaohongshu search "<关键词>" --limit 50 -f json

# 2. 笔记详情+评论
opencli xiaohongshu note "<note_url>" -f json
opencli xiaohongshu comments "<note_url>" --limit 100 -f json

# 3. 用户主页
opencli xiaohongshu user <user_id> -f json
```

**小红书特有问题**：
- 小红书评论门槛低，水军/广告评论较多，需要加强 `trolling` 和噪音过滤
- "避雷"帖天然是高负面浓度，不代表整体舆情，需要结合"种草"帖平衡
- 评论区的"蹲""等测评"等互动型评论情感为中性

---

## 抖音 (douyin)

**特点**：短视频评论、泛大众、热点传播快、评论短且情绪化

**采集命令**：
```bash
# 1. 话题标签搜索
opencli douyin hashtag "<话题名>" -f json

# 2. 用户视频列表
opencli douyin user-videos <user_id> --limit 50 -f json

# 3. 视频列表（通过hashtag获取）
opencli douyin videos <hashtag_id> -f json
```

**抖音特有问题**：
- 抖音的adapter采集能力相对有限，`videos` 和 `hashtag` 主要返回视频元数据而非评论
- 评论采集需要额外确认 `comments` 命令是否可用
- 抖音评论短、情绪化、"抽象"浓度高（接近B站水平）

**大规模采集技巧**：
- 优先用hashtag发现相关视频，再逐个采集视频评论
- 如果某视频播放量≥100万，优先深入采集其评论

---

## 大众采集策略汇总

### 并行采集模板

以下命令可以同一批次并行发出（互不依赖）：

```
# 批次1：各平台搜索（并行）
opencli weibo search "<关键词>" --limit 50 -f json
opencli zhihu search "<关键词>" --limit 50 -f json
opencli bilibili search "<关键词>" --limit 50 -f json
opencli xiaohongshu search "<关键词>" --limit 50 -f json
opencli douyin hashtag "<话题>" -f json

# 批次2：变体关键词搜索（并行，扩大覆盖）
opencli weibo search "<关键词变体1>" --limit 50 -f json
opencli zhihu search "<关键词变体1>" --limit 50 -f json
opencli bilibili search "<关键词变体1>" --limit 50 -f json
opencli xiaohongshu search "<关键词变体1>" --limit 50 -f json

# 批次3：高热内容评论（依赖批次1结果，根据返回的url/hot列表）
opencli weibo comments "<url>" --limit 100 -f json
opencli bilibili comments "<url>" --limit 100 -f json
opencli xiaohongshu comments "<url>" --limit 100 -f json
```

### 关键词变体策略

不要只用一个关键词，至少准备3个变体：

| 主词 | 变体1（同义） | 变体2（相关） | 变体3（负面导向） |
|------|-------------|-------------|-----------------|
| XX手机发热 | XX散热 | XX烫手 | XX手机问题 |
| XX品牌塌房 | XX翻车 | XX瓜 | XX黑料 |
| XX新品发布 | XX上市 | XX开箱 | XX值得买吗 |

### 数据量检查

采集完成后汇总各平台数据量：
- 总量 < 500条 → 警告用户，可能需要调整关键词或时间范围
- 总量 500-1500条 → 基本可用
- 总量 > 3000条 → 理想情况

如果某平台数据量为0或极少（<10条）：
1. 检查是否登录状态失效
2. 尝试更换关键词
3. 告知用户该平台无相关讨论（这也是一种舆情信号——可能话题未在该平台发酵）
