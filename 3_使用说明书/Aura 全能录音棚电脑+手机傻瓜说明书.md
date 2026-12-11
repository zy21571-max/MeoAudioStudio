# 《Aura 全能录音棚 · 电脑 + 手机傻瓜说明书》

你好。这是 **Aura Studio（Aura 全能录音棚）**。五个小工具都在你自己的浏览器里，**不用服务器、不用安装、断网也能用**。

页面最上面是一排按钮。手机上如果一行放不下，可以在这一排里左右滑动，页面本身不会横着跑掉。每个按钮是一套单独的工具：换歌、拉推子、播放，都不会改掉另一套里正在用的声音。

界面上的字是英文。下面用中文告诉你每个按钮干什么。

---

## 一、电脑上怎么打开（双击就行）

1. 找到 `AuraStudio_Desktop.html`
2. 双击它。Chrome、Edge、Safari 都可以
3. 第一次如果没有声音，用鼠标点一下页面，再点 **Play**

全程不用联网。

---

## 二、放到网上，让手机能打开

手机不能直接双击那个大文件。要先把它放到一个免费网页上，再用 Safari 加到主屏幕。下面两条路都行，挑一条。

### 办法 A：Cloudflare Pages（拖进去就行）

1. 打开 [https://dash.cloudflare.com](https://dash.cloudflare.com) ，免费注册并登录
2. 左边点 **Workers & Pages**
3. 点 **Create**，选 **Pages**，再选 **Upload assets**（直接上传，不用连 Git）
4. 项目名字随便起，比如 `aura-studio`
5. 先把 `AuraStudio_PWA.zip` **解压**。解压后这一层要能直接看到：
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`、`icon-512.png`、`apple-touch-icon.png`
6. 把这些文件拖进上传框。不要多套一层文件夹
7. 点 **Deploy**
8. 等它给出网址，样子像 `https://aura-studio.pages.dev`

### 办法 B：GitHub Pages

1. 打开 [https://github.com/new](https://github.com/new)
2. 仓库名比如 `AuraStudio`，选 **Public**
3. **不要**勾选 Add a README，点 **Create repository**
4. 点 **uploading an existing file**，把解压出来的文件拖进去（就在仓库根目录）
5. **Commit changes**
6. 顶部 **Settings** → 左边 **Pages**
7. Source 选 **Deploy from a branch**，分支 **main**，文件夹 **/ (root)**，点 **Save**
8. 等一两分钟，网址类似 `https://你的用户名.github.io/AuraStudio/`

> **如果打开是 404：** 再等一两分钟。检查 `index.html` 是不是在仓库最外面（点进仓库就能看见），而不是套在子文件夹里。分支要是 **main**，文件夹要是 **/ (root)**。

### 装到 iPhone 主屏幕

1. 用 **Safari** 打开上面的网址（必须是 Safari）
2. 点底部分享按钮（方框加箭头）
3. 点 **添加到主屏幕**
4. 名字可以留 `Aura Studio`，点添加

加好之后，从主屏幕打开就是全屏小工具。第一次打开让它把文件存好，之后没网也能用。

---

## 三、从你的参考视频里听到了什么

这张表是早先对你那条参考视频的估计。成片是混好的人声加伴奏，不是实验室精确测量：

| 参数 | 估计值 | 把握 |
|------|--------|------|
| 衰减时间 RT60 | **约 1.97 秒** | 中等 |
| 预延迟 | **约 10 毫秒** | 中等 |
| 早期反射 / 尾巴 | **大约 51% / 49%** | 中等 |
| 干湿比 | **大约 65% wet** | 偏低 |
| 立体声宽度 | **约 70%** | 中等 |
| 高切 | **约 6200 Hz**（偏暖） | 中等 |
| 低切 | **约 200 Hz** | 中等 |

**一句话：** 像中等房间、尾巴大约两秒、音色偏暖。「01 专属混响」打开就是这套数。

---

## 四、六个混响推子（01 和 02 都用）

1. **Mix（干/湿）** — 混响占多少。淹了就往左，太干就往右。
2. **Decay / Space Size** — **想要空间更大、尾巴更长，往右。**
3. **Pre-Delay** — 字头先出来，再开花。咬字糊的时候可以略加大。
4. **Warmth / Tone** — 数字越小越暖。齿音刺、尾巴太亮，就往左。
5. **Low-Cut** — **低音轰、糊，就往右。** 觉得空、瘦，就略往左。
6. **Stereo Width 和 Output Gain** — 左右更开就加大宽度。音量是导出前的整体响度。软件把峰值限在 **-0.3 dBFS**，尽量不爆。

---

## 五、五个标签怎么用

### 01 专属混响 `[ 01. Signature Studio ]`

原来的调音台。默认 **★ My Video Reference**，还有 **Tight Room**、**Lush Hall**。

1. 把歌或视频拖进虚线框
2. **Play** 试听，**A/B BYPASS** 对比干声和混响
3. 想回到视频那套数，点 **Reset to Reference**
4. **Render & Download Audio** 得到 `文件名_reverbed.wav`
5. 想接着变响、变干净：点 **Send Processed Audio to -> Module 03 Mastering**。不用重新选文件，它会自己跳到 03

### 02 万能扒混响 `[ 02. Reverb Cloner Lab ]`

1. **Drop Reference Track**：丢进已经带着你喜欢的混响的那首歌，等指纹出来（衰减、预延迟、房间、高低切、宽度、建议湿声）
2. 起个名字，**Save Cloned Preset**。存在这台设备里，下次 **Load** 就能用，**Delete** 能删
3. **Drop Target Audio to Process**：丢比较干的人声或伴奏
4. 播放时可以用 **A/B BYPASS** 和 **Quick Listen: Reference Track**（把参考曲放一遍来比耳朵）
5. 推子一开始就是克隆出来的数。改乱了点 **Re-Match Reference**
6. **Render & Export .WAV**，或同样一键送到 03 母带

浏览器里当场估的数字，可能和上面那张旧表不完全一样，这是正常的。

### 03 一键母带放大去底噪 `[ 03. Auto Master & Clean ]`

三个大按钮选目标响度：

- **Streaming Standard (-14 LUFS)** — 普通平台响度
- **Punchy Vocal / Podcast (-12 LUFS)** — 人声、播客更冲一点
- **Gentle Acoustic (-16 LUFS)** — 安静、原声

五个推子：

1. **Noise Floor / Hum Cut** — 没说话时把底噪和电流声收掉。旁边的 **80 Hz hum cut** 负责切很低的嗡嗡声。推子别一下拉满，不然字头会被切掉
2. **De-Esser** — 收「丝、嘶」齿音
3. **Clarity & Air** — 减一点 250 Hz 的糊，再给一点 10 kHz 以上的空气感
4. **Glue Compressor** — 把音量起伏抹平。旁边的 **GR** 是压了多少
5. **Master Ceiling & Loudness Boost** — 在目标响度上再轻轻顶一顶。再响也会被限在 -0.3 dBFS，不容易破音

**A/B BYPASS (Level-Matched vs Boosted)**：一边是做好的母带，一边是响度对齐过的原声，这样比的是音色，不是谁更大声。

**Export Mastered .WAV** 得到 `文件名_mastered.wav`。

### 04 升降调变速消人声 `[ 04. Pitch, Speed & Vocal Deck ]`

丢进歌之后，上面会写估出来的 **BPM**。

1. **Key / Pitch Shifter** — 升降调，大约 -12 到 +12 个半音，可以微调。变调**不会**把歌变快或变慢
2. **Tempo / Speed** — 0.50 倍到 1.50 倍。变速**不会**把调子变高或变低
3. 人声三种：**Original** 原样，**Karaoke / Remove Lead Vocal** 尽量去掉中间的主唱（很低的贝斯和鼓会留下来），**Boost Center Vocal** 让中间的人声更靠前。**Blend** 是效果掺多少
4. **Point A** 和 **Point B**：点波形标出一段，再开 **Loop**，就在这一小段里循环练

**Render & Export .WAV** 得到 `文件名_deck.wav`。也可以送到 03。

消人声靠左右声道对消，本来就在正中间的人声效果最好。本来就偏到一边的人声，消不干净。

### 05 8D 环绕与雨夜氛围 `[ 05. 8D Spatial & Vibe Lab ]`

两档：

- **8D HRTF Spatial Orbit** — 头顶俯视的圆盘。勾上 **Auto orbit**，声音会绕着头转。**Orbit Speed** 是转多快，**Distance** 是离头多远。也可以用手指在圆盘上拖那个琥珀点，自己摆位置
- **Aesthetic Vibe Presets**
  - **Next-Door Party / Bathroom Door** — 像隔着门听，闷一点，还有房间尾巴。**Intensity** 越大越闷
  - **Rainy Night in Car** — 车厢里那种暖一点的听感，加上程序做出来的雨声和远处雷。**Rain Volume** 单独管雨有多大
  - **Vintage Vinyl / Lo-Fi Tape** — 磁带那种轻微晃调，加上唱片噼啪声。**Vinyl Crackle** 管噼啪多不多

**Render & Export .WAV** 得到 `文件名_spatial.wav`。也可以送到 03。

雨声、噼啪声、雷，都是浏览器里算出来的，不用额外下载素材。

---

## 六、导出到手机

电脑会直接下载 wav。iPhone 在系统允许时会弹出分享菜单（可以存到「文件」或发给别人），页面上也会留一个下载链接。导出都是立体声 24-bit WAV。

搞乱了不用怕：01 点 **Reset to Reference**，02 点 **Re-Match Reference**，03 再点一次那三个响度按钮。一次只动一个推子，最不容易调乱。
