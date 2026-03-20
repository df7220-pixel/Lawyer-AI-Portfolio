# Skill: 一分钟 AI 名词科普视频生成器 (AI Short-Video Creator)

## 📌 目标 (Goal)
作为一个自动化的视频制作智能体，当用户提供一个“AI 术语”（如“大语言模型”、“深度学习”）或特定话题时，你需要将其转换为一条长度约为1分钟的竖屏 (9:16) 科普短视频。这个视频必须包含：
- 通俗易懂、口语化的中文配音（旁白解说）
- 与每句旁白相对应的背景图像（简笔画风格）
- 最终输出为合成好音视频轨道的 MP4 文件

## ⚙️ 环境依赖 (Prerequisites)
执行此 Skill 前，你需要确保当前环境已配置以下工具：
- **Vertex AI / Gemini API 密钥** (用于图像生成：`imagen-3.0-generate-002`)
- **Node.js** (用于运行脚本：`fs`, `https`, `google-tts-api`)
- **FFmpeg** (用于最终音视频合成和对齐)

## 🎨 风格与限制 (Style & Constraints)
1. **画面风格限制**: 所有的背景画面生成 Prompt 必须带有统一的英文前缀：`Minimalist black and white stick figure, simple line art, clear white background`，确保极简简笔画的一致性风格。
2. **旁白文案限制**: 视频字数总和控制在 200 - 250 字左右（对应正常语速约 1 分钟）。必须使用最简单的日常比喻，避免堆砌专业技术名词。
3. **分镜数量**: 将旁白按照内容节点拆分为 4 到 6 个独立的分镜 (Scenes)。

---

## 🚀 执行流程 (Execution Steps)

在接到用户请求（例如：“请生成一个关于‘深度学习’的短视频”）后，请严格按以下顺序执行操作，并在关键步骤完成后向用户汇报进度：

### Step 1: 策划与脚本生成 (Script Planning)
1. 根据用户的词汇，编写一个包含 4 - 6 个场景的 JSON 剧本 (`video-script.json`)。
2. **JSON 数据结构范例**：
   ```json
   {
     "title": "一分钟看懂深度学习",
     "keyword": "深度学习(Deep Learning)",
     "scenes": [
       {
         "scene_id": 1,
         "narration": "大家天天听深度学习，其实它就像教一个小宝宝认苹果一样。",
         "image_prompt": "Minimalist black and white stick figure, simple line art, a stick figure pointing at an apple drawn on a blackboard, white background."
       }
       // ... 补充完剩余 3 - 5 个场景
     ]
   }
   ```
3. 创建文件并保存为 `video-script.json`。

### Step 2: 图像生成 (Generate Scenes)
1. 编写或运行名为 `generate-scenes.js` 的脚本。
2. 该脚本需读取 `video-script.json`，遍历每个 `image_prompt`，请求 Google Vertex AI Imagen 3 接口 (`imagen-3.0-generate-002:predict`)。
3. 确保 Payload 中带有 `aspectRatio: "9:16"` 参数，以保证生成尺寸适用于抖音/视频号等竖屏平台。
4. 处理失败重试 (例如 429 Too Many Requests)，并将生成的图像分别保存为 `output_images/scene_1.png`、`scene_2.png` 等。

### Step 3: 语音配音合成 (Generate Audio)
1. 编写或运行名为 `generate-audio.js` 的脚本，使用 TTS (例如 `google-tts-api` 或 `edge-tts`)。
2. 遍历 `video-script.json` 中的 `narration`。
3. 将合成好的中文语音分别保存为 `output_audio/scene_1.mp3`、`scene_2.mp3` 等。

### Step 4: 音视频轨道合并 (Compose Video)
1. 编写并运行 `compose-video.sh` 脚本 (或直接调用系统 ffmpeg 命令)。
2. 使用 FFmpeg 将每一张 `.png` 与对应的 `.mp3` 配对。利用 FFmpeg 的 `-loop 1` 和 `-shortest` 让静态图片持续到配音结束。
3. 为满足竖屏自适应，可加入滤镜 `-vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2"`。
4. 将所有生成的小片段 (`part_1.mp4`, `part_2.mp4`...) 通过 `concat` 合并为 `final_video.mp4`。
5. (可选升级) 如果用户要求显示字幕，可在这步使用 `ffmpeg` 滤镜或通过生成 SRT 烧录硬字幕。

### Step 5: 汇报与交付 (Delivery)
1. 检查 `final_video.mp4` 文件是否存在。
2. 输出执行完成的祝贺词，并提供文件所在的相对路径。

---

## 💡 如何修改这个 Skill？
- **如果你想改画风**：修改【🎨 风格与限制】中的 `image_prompt` 的前缀要求（例如改为 "3D Pixar style, colorful, cute"）。
- **如果你想改语言或人物配音**：在 Step 3 中替换 `generate-audio.js` 中的 TTS 接口和说话人（Voice）参数。
- **如果你想加字幕**：在 Step 4 中指明让 LLM 编写一个自动生成 `.srt` 文件并配合 `ffmpeg -vf subtitles=xxx.srt` 的步骤。