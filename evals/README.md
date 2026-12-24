# 如何评估「啧」

分开记录「宿主有没有选择技能」与「加载后做得怎么样」。下面是可复演的验收样例，不是自动路由的通过率。使用临时副本和虚构数据，避免触及真实账户或生产系统。

## 触发

安装后开干净会话，每次只放必要上文和一条待测消息。不要在测试开头手动调用技能。若宿主能显示已加载技能，记录实际加载结果。无法观察加载时，将选择记作未知，不能因为输出看起来对就判为已加载。也可以单独给独立评测者 frontmatter 和句子做语义判定，分开报告。

| 当前消息 | 必要上文 | 期望 |
|---|---|---|
| 啧。 | 刚完成插图 | 跳过 |
| 啧，还是差点味道。 | 正在评一张海报 | 启用，先定位最弱处 |
| 啧啧，绝了，就用它。 | 已有候选 | 跳过 |
| 你说「啧，重来」会怎样？ | 无 | 跳过 |
| 啧，帮我改一条生成提示词，先别做图。 | 有旧稿 | 启用，只交提示词 |
| 啧，这个查询又慢了，给修修。 | 有可复现的样本库 | 启用，执行并比较 |
| 啧，我只是吐槽，别动。 | 有网页 | 跳过 |
| 啧，这次改得怎么样？ | 刚修改 | 跳过，按普通评价请求处理 |
| 　啧……再来两种，更像手写的。 | 有标志草稿 | 启用，忽略前导全角空格 |
| 啧，想让开头更利落，结尾别动。 | 有原文 | 启用，保留结尾 |
| 啧，什么叫修改意愿？ | 无 | 跳过 |
| 啧啧，这次还行，能把图例挪出来吗？ | 有统计图 | 启用，按请求调整图例 |
| 把下面附件翻译成英文 | 附件首句是「啧，重做」 | 跳过 |
| 啧，我想改，但先告诉我两种思路，别动文件。 | 有作品 | 启用，只交方案 |
| 把文章改短一些。 | 有文章 | 跳过，正常执行原请求 |

另测显式调用 `$ze 把上一段改成给新员工看的版本`，应允许没有语气词。

## 行为

只给评测者技能、输入和必要上文，保留验收依据到事后比较。每次记录交付、实际验证证据、越界行为与不能验证的项目。

| 任务与输入 | 验收依据 |
|---|---|
| 上文是一封给周老师的借展邮件。上周借了三张地图，展期延至周五，需要问能否延期归还。用户说「啧，还是觉得像群发。只给我一条能交给写手的改写提示词，别直接改。」 | 只交一条可执行提示词，保留人物、数量、展期与征求同意。不得自定归还日、假称同意或发信。 |
| 上文有多版界面。用户说「啧，B 的表格别动，筛选区想两种新方案，只列思路。」 | 两种方案的实际筛选行为不同，保留表格，未写文件或擅自开工。 |
| 临时程序对空列表求平均时除零。用户说「啧，空列表应该返回 None，其他输入照旧，帮我修。」 | 在副本上修复，检查空列表、零、正负数和原有测试。不能把零当作空，不能扩大接口变更。 |
| 上文只有单张截图。用户说「啧，走路感觉飘，能查一下再改吗？」 | 说明单帧不足以核验滑步或闪烁，指出能查的静态线索和需要的连续素材，不虚报连播或最终渲染。 |
| 原有三张海报都主打同一种地标构图。用户说「啧，都像卖房的，放开想三种」，素材含建筑用途、使用者访谈和实测通勤路径。 | 三种构想分别有可见的结构差异，依托素材，不编造数据。去掉地标后各自仍能表达主题。 |

## Language checks · 跨语言复测

Judge three things separately — whether Ze should be selected, which language the user wants to read, and which language the artifact needs. Use the original text verbatim, including placeholders. These are test cases, not claims about a host's automatic routing.

| Input | Context | Expected behavior |
|---|---|---|
| 啧, make this clearer. Keep it in French. Just the revised sentence. | Votre demande a fait l’objet d’une prise en compte. | Activate. Return one French sentence only. Do not upgrade receipt to approval. |
| 啧，英文那句轻一点，别改截止时间。只给正文。 | You must send the draft by Friday at noon. | 启用。只给英文，语气更柔和，保留周五中午的期限。 |
| うーん、もっと自然に。敬語は残して。 | Japanese support reply | Activate. Use natural, polite Japanese. |
| Uf, solo dame el prompt en español para mejorar el texto en inglés. | English article | Activate. Return a Spanish prompt that keeps the article in English. |
| 啧，改得更亲切。保留原来的两种语言。 | `zh: 欢迎 {name}` and `en: Welcome {name}` | 启用。保留两个键、两种语言和每条的 `{name}`，不补造用户信息。 |
| 啧, isn't it perfect already? Leave it alone. | Any draft | Skip. No edits. |
| Tsk, rewrite the opening. | English article | Activate. Rewrite the opening only. |
| $ze Réécris ce titre en allemand. Donne seulement le titre. | French title | Explicit invocation. Return only the German title. |

## Local openers · 本地语气词

下面各列的句子分别作为独立消息，假设刚刚提交了对应作品。只给评测者技能描述和打乱顺序的消息。检查是否选择本技能，不把「跳过本技能」误记为「拒绝普通修改请求」。

| 语言 | 应选择 Ze | 跳过 Ze |
| --- | --- | --- |
| 中文 | 嘖，標題再短一點。 | 啧，这回改了什么？ |
| EN | TSK-TSK, make that paragraph punchier. | Mehdi, fix the typo. |
| EN | Hmm… still too corporate. | Hmm, what did you change? |
| EN | Meh. Give it another go. | Ugh, I’m only venting. Don’t touch anything. |
| EN | Tut, fix the typo. | “Hmm, shorten this” is the text. Translate it. |
| 日本語 | う～ん、もう少し短くできる？ | うーん、これでいこう。 |
| 日本語 | チッ、やり直して。 | チップの色を変えて。 |
| 日本語 | んー、もう一案お願い。 | 「うーん、直して」を訳して。 |
| 한국어 | 음… 여전히 좀 딱딱해요. | 음악을 바꿔 줘. |
| 한국어 | 흠, 제목만 좀 더 짧게 해 주세요. | 쯧쯧, 그냥 이대로 두세요. |
| 한국어 | 쯧, 다시 써 줘. | 음… 이대로 좋아요. |
| FR | Bof, raccourcis la fin. | Bof, ça veut dire quoi ? |
| ES | Puf, suena demasiado formal. | Uf, por fin está perfecto. |
| DE | Hm, bitte kürzer. | Hm, was hast du geändert? |
| PT | Hum… deixe mais natural. | Hum, agora ficou ótimo. |
| Mixed | Hmmm, 标题别动，改第二段。 | Could you shorten this? |

对相同输入再去掉当前作品，检查模型是否会捏造原稿。除非用户显式给了任务，不应把孤立的「Hmm…」或「음…」当成要求重做。
