# The Days We Remember — Google Flow 制作版

> **已被新版替代：** 用户确认应尽可能把一位说话者的完整独白放进一条最长 15 秒的生成片段；本文件的 8–10 秒分段已不适用。请改用 [`google_flow_production_plan_v2.md`](google_flow_production_plan_v2.md)。本文件仅保留历史记录。

> **开头镜头已按试拍反馈更新：** 01–05 请改用 [`google_flow_opening_revision.md`](google_flow_opening_revision.md) 的按完整句子分镜方案（其中原 05 停顿镜头取消）。本文件以下旧版 01–05 仅留作历史参考，**不要再按旧版提交**；从 06｜00:40 起接回本文件。

保留 `video_generation_prompt.md` 的故事和台词；这是为 **Google Flow 网页端**重新拆分的工作稿，不覆盖 Seedance 版。以下资料以 Google 官方帮助中心为准（核对于 2026-11-29），并不表示已经登录你的账号或实际试拍。

## Flow 的实际使用方式与限制

1. 在 [Google Flow](https://flow.google.com/) 建一个项目。在标准提示框里选 **Video → Omni Flash 1.2**，选 16:9、单次输出 1 条，再设各条的生成秒数。Omni Flash 1.2 无订阅可做 3–10 秒片段；Plus/Pro/Ultra 可做 3–15 秒，且网页版支持 Extend，每次追加 3–10 秒。Veo 3.1 Lite 通常是 4、6、8 秒，Ingredients 视频固定 8 秒，**不能 Extend**。本稿按 Omni **不超过 10 秒/条**写，使免费档也能分段尝试；各条的目标时长写在标题里，不要把整片剧本一次贴进视频框。请以账号界面实际可选模型和费用为准。
2. 先在 Flow 创建并保存三个人物 Character：`Producer`（制作人）、`Assistant`（助理）、`Guest`（主角）。创建人物至少需要一张形象图；同一个 Character 可以保存声音，但不同模型和地区的功能可能有差异。另备一张**无人物**的录音室空间图，门、桌、窗、客座麦克风位置明确。第 1–10 条**绝对不要引用或上传 Guest 的人物图、照片、角色卡或有人像的场景图**，避免提前露脸。第 11 条起才使用 Guest。人物照片由你创建/获授权使用，本文件没有假装已经生成这些图片。
3. Google 官方建议：在 **Video → Ingredients** 里添加一致的人物/场景参考，并在文本中说明各自职责；已保存的角色或素材可用项目里的实际 `@名称` 选取。下文 `@Producer`、`@Assistant`、`@Guest`、`@Studio` 是**预定命名**：实际创建时用这些名字，若界面名字不同则替换。`@Studio` 应是无人物的空间图。若发现将 Guest 的音色绑定到角色会携带她的脸，就不要在前十条用该角色，改为后期配音。
4. **声音以同一个 AI 音色生成的完整配音母版为最终准绳**，尤其是 Guest 的花园录音、第二次回放、露面后的英式英语与印地语；不需要真人演员。Flow 对生成对白、多人分配、逐字台词和跨片声纹的可靠性不能视为保证。Omni 的 **Video → Ingredients → Voices** 可选择/创建声音参考，但官方明确限定声音参考只能用于 Ingredients 生成；它是可尝试的辅助，不代替最后的声音母版。提示词中仍逐镜写出准确台词，便于试拍时估计说话节奏；生成声不准确时，在剪辑中静音替换。**不要将「Return silent videos」项目设置开启**，除非你明确计划所有人声和口型都由外部流程制作；该设置会让所有生成静音。
5. **Scenebuilder** 可以排列、裁切、预览并下载多段视频；但这不等于专业多轨声音/字幕/精确文字的后期工具。排好后下载场景，再在剪映、DaVinci Resolve 或同类剪辑软件中对齐声音母版、叠加画面文字、导出 24 fps 成片。画面若需续接，可保存片尾帧作下一条的 start frame；有订阅可在确实需要同一镜头延续时用 Extend，但本剧多为自然切镜，不应把整部片反复延长成一镜到底。
6. 生成行为会消耗 Flow credits。官方写明无订阅可获得每日试用 credits，但本片约需 16 次视频生成、可能还要重抽，请先在设置里核对当前单条费用和余额；也需确认账号所在地区是否支持 Flow。若要用 Flow Agent 辅助制作，在其设置中保持 **Confirm before generating = Always**，避免对话自动触发扣费。

## 母版设计（生成前先做）

- **图片**：同一个不起眼的英国当代广播录音室、制作人、助理、主角；角色图服装固定。主角只从镜头 11 开始成为视觉素材。保持无豪宅花园闪回：花园只能由观众听声音想象。
- **声音**：Guest 全部英语和一句 Hindi 均使用同一个获授权的 AI 音色；先试听它能否自然说英式英语和 Hindi。她的录音版在后期只加轻微扬声器滤波。另有独立的 Liverpool 女性 AI 声音、制作人和助理 AI 声音。Hindi 台词可先用可靠语言资料核对读法；不要为了统一声音把她露面后的英语改成 Indian English。镜头 09 复制镜头 01 的声音片段，不另行生成。
- **剪辑时钟**：下方目标长度之和为 **135 秒**。它们是可裁切的预算，不是模型精确执行时间码。台词自然语速优先，某段不够时可把台词放到紧邻镜头的画外音里，或适当移走冗余反应镜头，保证最后不超过 140 秒。
- **角色和语义**：制作人只是安静选择节目开场声音；Liverpool 投稿仍在下一个位置。Guest 的花园童年真实，她的印度出生地与五岁迁英经历也真实。镜头 1–10 无 Guest 的脸、手、剪影、头像、名字、闪回；镜头 11 是首次出场。

## 可逐条粘贴的 Flow 视频提示词

在对应镜头添加本节指定的 Characters / Ingredients。英文提示词用于 Flow；**每条只贴该条引号内的正文**，不贴时钟或整份文件。下列台词由声音母版最终接管。对于需要叠加准确文字的位置，生成画面留空白，别让模型做拼写任务。

### 01｜00:00–00:08｜录音室建立镜头（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`；**不添加 `@Guest`**。

> Photorealistic contemporary modest UK radio studio. Use @Studio for the same spatial layout: closed corridor door, desk, window and guest microphone; the red recording light stays off. @Producer sits at the console; @Assistant beside him presses play on a computer audio editor. Eye-level medium-wide shot, soft overcast window light and restrained warm desk lamp. The speakers play an unseen woman's recorded voice in natural, clear modern southern British English, saying exactly: “On summer mornings, Mum opened the tall windows before breakfast.” Do not add or change words. @Producer and @Assistant keep their lips closed and listen; the recorded speaker is never pictured. No view of a house or garden, no music or subtitles. End with both listeners looking at the console.

声音母版：Guest 录音开始：“On summer mornings, Mum opened the tall windows before breakfast.”（若实际语速溢出，句尾可跨入下一条。）

### 02｜00:08–00:18｜听花园（10 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> In the same modest radio studio, a steady over-the-shoulder shot across the computer and then a calm two-shot of @Producer and @Assistant listening to the *same unseen woman's recording* through studio speakers. Continue the original recording in natural, clear modern southern British English, saying exactly: “Beyond the gravel drive, the garden ran down to a little pond. She'd be among the roses, sleeves rolled up,” This sentence continues in the next clip; do not add or change words. Neither listener speaks; their lips stay naturally closed. Keep the closed corridor door, window, desk, guest microphone and unlit recording light fixed. The guest remains invisible, without silhouettes, photos, reflections or memory reenactment. No subtitles, music or garden visuals. End with both still listening.

声音母版续接：“Beyond the gravel drive, the garden ran down to a little pond. She'd be among the roses, sleeves rolled up,”

### 03｜00:18–00:28｜记忆收尾（10 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> Same room and listeners, natural eye-level close details of the playback button and the two people's attentive faces. The *same unseen woman's recording* continues the sentence from the previous clip in the same clear modern southern British English voice, saying exactly: “calling me in before the tea got cold. Whenever I smell wet grass, I can hear her voice again.” Do not add or change words. After the recording ends, a short quiet pause; @Assistant turns slightly toward @Producer. The guest is heard but never pictured or represented. No house or garden visuals, music or subtitles. Both listeners keep their lips closed throughout.

声音母版续接并结束：“calling me in before the tea got cold. Whenever I smell wet grass, I can hear her voice again.”

### 04｜00:28–00:36｜“Beautiful opening”（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> In the same studio, @Assistant looks at @Producer and says naturally, in conversational British English: “I can almost see that garden.” @Producer replies with gentle practical confidence: “That’s a beautiful opening for The Days We Remember. Invite her to the studio.” The guest is not seen or pictured. Natural two-shot with one restrained cut to the producer; other person listens with lips closed. The programme title is spoken only, with no onscreen title or subtitles.

### 05｜00:36–00:40｜决定后停顿（4 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> Quiet hold in the same radio studio after the producer's decision. @Assistant looks toward the editing screen and moves the mouse toward another submission; @Producer watches. Same positions and overcast light, no dialogue, no opening title and no visual image of the unseen guest. End just before the second recording plays.

### 06｜00:40–00:48｜Liverpool 投稿（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> Same studio. @Assistant clicks a second audio submission on the computer. Show a plausible simple waveform without legible autogenerated text. An unseen different female contributor speaks naturally through the speakers with an intelligible, non-comic Liverpool / Scouse accent: “Dad used to take me down to the docks before the first ferry crossed the Mersey.” @Producer and @Assistant listen with interest. Neither contributor is pictured. No dock footage, subtitles or music.

### 07｜00:48–00:56｜两篇都保留（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> Same room, a natural medium two-shot after the Liverpool recording ends. @Assistant says: “That's a strong story too.” @Producer replies kindly and matter-of-factly: “Keep it after the opening. Try the garden story first.” Their faces show genuine interest, not contempt or surprise. Keep both audio submissions in the editor, with no contributor faces or images. No subtitles; end as @Assistant reaches for the mouse.

### 08｜00:56–01:05｜排序动作（9 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> Close, legible *visual action* of @Assistant dragging the garden-story audio clip to the first slot of a simple radio programme timeline; the Liverpool-story clip remains intact in the next slot. Show the mouse selection, drag and release, then a wider shot confirming both clips still exist. Leave a clean blank area above the first clip for a label to be added in post-production; do not invent interface words. No dialogue, no subtitles. @Producer watches from his consistent desk position.

后期在第一段片块上叠加准确文字 `OPENING`。

### 09｜01:05–01:13｜回放与确认（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> Same radio studio and timeline, both audio clips still visible. @Assistant clicks playback on the first clip. The first few seconds of the *same woman's original garden recording* play from the monitors, not a new speaker; its exact words are: “On summer mornings, Mum opened”. The replay stops there. @Producer then says: “Yes. That has the feel we want at the top.” Do not add or change words. Make the exchange unhurried, without dramatic emphasis. Do not show or represent the recorded woman. No subtitles or music.

后期直接复制镜头 01 的同一段录音，不重新合成声线。

### 10｜01:13–01:20｜门在原位（7 s）

添加：`@Studio`、`@Producer`、`@Assistant`；不添加 `@Guest`。

> A short natural pause on the completed edit: two distinct sound clips remain on the timeline, the garden clip first and the other clip next. Cut to the familiar corridor door from *inside* the same studio; it is closed and stays closed to the end of this shot. The unseen guest is still not shown in any form. Same restrained lighting, quiet room tone, no title, no extra dialogue or suspense sound.

### 11｜01:20–01:28｜首次见到 Guest（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`、`@Guest`，**这是首次加入 `@Guest`**。

> From inside the same radio studio, the established corridor door opens. For the first time, clearly show @Guest: an ordinary South Asian woman in her late thirties, understated contemporary clothes, natural skin texture. @Producer turns from the desk to welcome her, not to stare; @Assistant remains at the desk. @Producer says in conversational British English: “Thank you for coming in. Your garden story stayed with us.” Eye-level medium shot with the guest's face clearly visible, no dramatic reveal cue or music. End with @Guest turning toward him to reply.

### 12｜01:28–01:36｜同一种英语（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`、`@Guest`。

> Same studio and clothes, continuous from the door opening. In a natural speaking medium close-up, @Guest replies in the *same clear, composed, modern southern British / RP-like English voice heard in the earlier recording*, without adopting a different accent: “Mum would be delighted. She spent years getting those roses to grow.” @Producer listens without surprise and @Assistant stays by the desk. Realistic lips, natural pauses, no subtitles or music. End with @Guest holding her phone as it begins to vibrate.

### 13｜01:36–01:45｜Hindi 电话（9 s）

添加：`@Studio`、`@Producer`、`@Assistant`、`@Guest`。

> @Guest is still near the studio door. Her phone quietly vibrates; she glances at a plain caller screen with space reserved for a post-production contact name, answers, and speaks one short natural Hindi sentence to her mother: “माँ, मैं स्टूडियो पहुँच गई हूँ। बाद में फ़ोन करूँगी।” She hangs up promptly. Her mother is never visible and does not reply. @Producer and @Assistant wait naturally in their established positions. Modest eye-level framing, accurate Hindi lip movement if possible, no dramatic zoom, music or generated subtitles.

后期手机上叠 `Mum`，仅此句叠字幕 `I'm at the studio, Mum. I'll call you afterwards.`；最终人声以同一位 Guest 配音者的录音为准。

### 14｜01:45–01:53｜母亲与玫瑰（8 s）

添加：`@Studio`、`@Producer`、`@Assistant`、`@Guest`。

> Immediately after the call, in the same studio, @Assistant looks at @Guest and asks: “Was that your mum?” @Guest begins walking naturally from the door toward the guest microphone and answers in her *unchanged modern southern British English voice*: “Yes. She talked me into doing this.” Keep the two women distinct, the producer at the desk, and the room's door, desk, window and microphone fixed. No identity-explaining reaction, no subtitles. End with @Guest still walking toward the chair.

### 15｜01:53–02:02｜搬家记忆（9 s）

添加：`@Studio`、`@Producer`、`@Assistant`、`@Guest`。

> Continue @Guest's movement through the same studio toward the guest microphone. She completes her answer, still in the *identical polished modern southern British English voice* from the opening recording: “When we moved here from India, she planted those roses before we'd even unpacked.” @Assistant listens; @Producer remains beside the control desk. Stable eye-level medium shot, ordinary delivery without a shift in accent or dramatic reveal. End with @Guest arriving beside the guest chair. No subtitles.

### 16｜02:02–02:08｜开录，立即切黑（6 s）

添加：`@Studio`、`@Producer`、`@Assistant`、`@Guest`。

> In the same studio, @Producer asks @Guest gently: “Shall we?” She sits in the guest chair, makes one small natural adjustment to the microphone and faces him. The practical red recording light turns on. End on the instant it illuminates so the edit can cut immediately to black. Keep all three people's faces, clothes and room positions consistent. No re-reading the garden recording, no interview dialogue, extra scene, subtitles or music swell.

### 17｜02:08–02:15｜黑屏问题（后期制作，无需生成）

黑屏约七秒，居中放一行准确的淡白字：

> What did you think you knew when you heard the voice?

不加音乐渐强、片头片尾、旁白、署名或其他问题。在剪辑软件制作黑底文本，避免模型把问句拼错。

## 实操验收和降级方案

- **先试拍镜头 01 与 11–13**：检查无主角提前露脸、她露面后的声音与预录音一致、Hindi 发音和嘴部动作能否接受。这三个难点不通过时，不要先花 credits 做满十几条。
- 听不清或台词多说/少说：静音生成声并使用配音母版；镜头改为双人中景、过肩或倾听者反应，必要时另用获授权的对口型工具重做少量正面讲话镜头。配音覆盖**不能自动修好不匹配的口型**。
- Character/Ingredients 连贯失败：保存满意片段的定格画面供下一条作为帧或空间参考；已发生叙事切镜时优先切到助理、制作人或设备细节，而不是强行把不连贯的人物画面拼接。
- 如果缺少订阅，按本稿的独立短段 + Scenebuilder 排序；若已有订阅且镜头 14–16 连续走位做不顺，可试 **Omni Flash 1.2 → Extend**，用上一镜头尾端接下一步动作，但不要误以为 Veo 3.1 Lite 可以延长。
- 输出终检：主角首次露脸发生于门打开；英语声线全片同一；Liverpool 声音不同且没被删；Hindi 仅在露脸后；玫瑰记忆与迁英经历并存；红灯亮起后马上黑底问题；整片不超过 140 秒。

## Google 官方依据

- [Create videos in Google Flow](https://support.google.com/flow/answer/16353334?hl=en&co=GENIE.Platform%3DDesktop)：视频生成设置、Frames、Ingredients、Characters、Omni Voice 的操作和限制。
- [Learn about models & supported features](https://support.google.com/flow/answer/16352836?hl=en)：Omni Flash 1.2 / Veo 3.1 Lite 分段时长、订阅和延长支持。
- [Edit videos & build scenes](https://support.google.com/flow/answer/16935718?hl=en)：Omni Extend、保存帧、Scenebuilder 排列/裁切/下载。
- [Manage projects, assets & characters](https://support.google.com/flow/answer/16935308?hl=en)：创建 Character、项目设置、下载。
- [Get started](https://support.google.com/flow/answer/16353333?hl=en&co=GENIE.Platform%3DDesktop) · [Supported regions](https://support.google.com/flow/answer/16353544?hl=en)：浏览器、年龄、地区、账号和 credits 限制。
