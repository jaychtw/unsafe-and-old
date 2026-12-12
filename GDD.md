# Game Design Document & Build Prompt: Unsafe and Old (`危老`)

Copy and paste the specification below directly into Neon alongside your three reference photos to generate the playable single-file web prototype (`index.html`).

---

## 1. Build Prompt & Technical Architecture

Build a complete, self-contained, single-file HTML5 3D first-person psychological horror browser game (`index.html`) titled **Unsafe and Old** (`危老`) using **Three.js** (via CDN) and the **Web Audio API** for procedural sound synthesis.

* **Zero External Assets:** Generate all textures, signage, `春聯` couplets, wall ink stamps, demolition notices, smartphone UI graphics, and audio effects procedurally via HTML5 `<canvas>` textures and Web Audio oscillators/noise buffers. Do not rely on external image, 3D model, or audio URLs.
* **Reference Photo Visual Fidelity:** Match the exact architectural mood, lighting, color palette, and clutter density of the **three attached reference photos** of a condemned 1970s–80s Taiwanese 5-story walk-up (`五層樓老公寓`) awaiting urban renewal (`危老重建`).
* **Language Split (In-World Traditional Chinese + Bilingual UI/Narration):**
  * **100% Traditional Chinese (`繁體中文`) In-World:** Every environmental texture—wall floor plaques (`1F`–`5F`), `春聯`, `搬家` / locksmith ink stamps, red `危老` demolition notices, door notes, mailbox address stickers, and the protagonist's smartphone screen—must be written strictly in Traditional Chinese.
  * **Bilingual (`EN | 繁體中文`) UI & Narration:** Provide an instant `EN | 繁體中文` toggle on the title overlay and pause menu. Switching languages updates all HUD prompts, control hints, and protagonist inner-monologue subtitles dynamically. When playing in `EN`, inspecting Chinese props triggers natural English inner-monologue subtitles that convey the clue's meaning without altering the authentic Chinese textures.
* **Minimalist, Anti-Generic UI:** Avoid rounded SaaS cards, dark-mode dashboard boxes, or emoji icons. Use crisp, unobtrusive typography for subtitles and subtle corner keybind prompts (`WASD` Move, `Mouse` Look/Lean over banister, `E` Inspect, `F` Place/Retrieve Plaque, `Tab` Toggle Phone).

---

## 2. Setting, Architecture & Infinite Stairwell Geometry

The entire game takes place inside a narrow, dimly lit 5-story concrete walk-up stairwell (`老公寓樓梯間`) with **no elevator**.

* **Seamless Vertical Loop (`1F`–`5F` Ring):**
  * Construct a 5-floor vertical stairwell with half-landing switchbacks (`磨石子樓梯` terrazzo steps with brass/worn anti-slip edges).
  * Implement seamless spatial wrapping: walking down the lower flight past `1F` seamlessly transitions the player onto the upper flight entering `5F`, and climbing past `5F` wraps seamlessly back onto `1F`, without visible pop-in or loading cuts.
  * **Central Open Banister Shaft:** Leave a narrow vertical gap between the ascending and descending flights guarded by thin, rusted red-brown iron handrails. When the player looks or leans over the railing up or down the shaft, render infinite repeating flights of stairs stretching endlessly above and below.
* **Authentic 危老 Visual Details (Matching Attached Photos):**
  * **Walls & Lighting:** Glossy dark-green oil-painted lower dado walls (`綠油漆半牆`) meeting stained, peeling off-white plaster above; exposed black electrical wires stapled across ceilings feeding bare, harsh-glare light bulbs.
  * **Stencil Graffiti & Notices:** Stairwell walls densely stamped with overlapping red and blue moving-company and locksmith ads (`搬家`, `專門搬家`, `954-7777`, `944-7766`) alongside faded `恭賀新禧` posters and official red `危老重建` demolition notices.
  * **Doors & Household Clutter:** Rusted red double-layered steel apartment doors (`紅鐵門`) flanked by weathered `春聯`, dusty shoe cabinets (`鞋櫃`), hanging red plastic bags, blue-and-white striped tarps (`藍白帆布`), stacked upside-down wooden chairs, fruit cartons, and old bicycles wedged beneath the `1F` stair flight—narrowing the landings into claustrophobic passages[cite: 1, 2, 3].

---

## 3. Game Loop & Progressive Deduction Mechanics

### Opening State (*In Media Res* on `3F`)
* The player spawns on the **3F landing** outside their family's open red iron door (`紅鐵門`), looking down at a pried-up floor tile inside the doorway where Grandma's jade bracelet was hidden (already collected in inventory).
* Walking down two flights of stairs brings the player right back to their own open `3F` door, establishing the vertical loop.

### Floor Plaque Placement Puzzle (`1F`–`5F`)
* **Inventory:** The player carries five weathered metal/plastic wall number plaques: **`1F`**, **`2F`**, **`3F`**, **`4F`**, and **`5F`**.
* **Wall Slots:** Each of the five landings features a bare, unpainted square patch on the wall beside the stairs where the original floor plaque was pried off. Interacting (`[F]`) lets the player mount a plaque from their inventory or retrieve an already-placed plaque to swap it elsewhere.
* **Gated Progression (`4F` Unlocks `5F` Clue):** Floors `3F`, `2F`, `4F`, and `1F` can be deduced immediately from environmental clues and protagonist memories, while **`5F` remains unidentifiable until `4F` is placed on its true landing**.

### Floor-by-Floor Deduction Matrix

| True Floor | Physical Landing & Door Props (Traditional Chinese) | Deduction Clue & Trigger |
| :--- | :--- | :--- |
| **3F** *(Starting Anchor)* | Open red steel door (`紅鐵門`), pried-up floor tile inside entrance, familiar family `春聯`, dusty childhood shoe rack (`鞋櫃`). | **Given (`3F`):** Protagonist's own home floor; serves as the spatial anchor for `2F` and `4F`. |
| **2F** *(Ms. Lin)* | Spotless doormat, faded `林` (Lin) surname plate, laminated notice taped to the iron grille (`請勿在樓梯間奔跑喧嘩`). | **Inspect Clue (`3F - 1 = 2F`):** Protagonist recalls Ms. Lin from downstairs constantly coming up to complain about footsteps when they were young. |
| **4F** *(Upstairs Leak)* | Plastic buckets catching slow ceiling drips outside the door, water-stained plaster overhead, stacked folding mahjong chairs. | **Inspect Clue (`3F + 1 = 4F`):** Protagonist recalls rainwater from upstairs leaking directly through their bedroom ceiling every typhoon season. |
| **5F** *(Gated Behind `4F`)* | Padlocked iron gate leading up to the rooftop illegal addition (`頂樓加蓋`), stacked clay flowerpots (`花盆`), sun-bleached `春聯`. | **Gated Trigger:** Placing **`4F`** correctly pops an overhead bulb and triggers a sudden smartphone text message from **`阿嬤` (Grandma)** pointing directly to Grandpa's flowerpots by the `5F` rooftop gate. |
| **1F** *(Ground Exit)* | Bank of rusty red mailboxes (`信箱`) with old street address labels, bicycles wedged under the lower stairs, chained street exit door with a red `危老` notice. | **Inspect Clue (`1F`):** Protagonist remembers parking their bicycle under the first-floor stairs every day after school. |

### Resolution (Win State)
* The moment all five plaques (`1F`–`5F`) are mounted on their true landings simultaneously, the vertical stairwell loop breaks: looking down the central shaft no longer repeats infinitely, the heavy chain and padlock on the `1F` street door clatter to the terrazzo floor, and opening the door leads into bright morning daylight and the completion screen.

---

## 4. Horror Pacing & Atmospheric Events

Keep the horror strictly **psychological and atmospheric**—no monster chases, hostile AI, or sudden face jump-scares:
* **Lighting Instability:** Bare ceiling bulbs hum at 60Hz and intermittently flicker or dim when the player passes a landing or places an incorrect floor plaque.
* **Peripheral Shaft Shadows:** Occasionally, when leaning over the banister to look down the central stair shaft, a dark human silhouette darts quietly across a lower landing and vanishes before the player can descend to it.
* **Phantom Domestic Echoes:** Behind locked red steel doors on `2F` and `4F`, faint muffled audio of an old Taiwanese evening news broadcast or clacking mahjong tiles bleeds through—cutting abruptly into dead silence the moment the player steps close to the door.
* **The `4F` Smartphone Scare Beat:** Immediately after the player mounts the **`4F`** plaque on its true wall slot, the landing bulb pops with a sharp spark, plunging the corner into dim shadow; two seconds later, a sudden, loud LINE-style notification chime and vibration buzzes from the player's pocket, prompting them to open their phone (`[Tab]`).

---

## 5. Complete Script & In-World Text (`EN | 繁體中文`)

### Protagonist Inner-Monologue Subtitles (Bilingual)
* **Opening (`3F` Start):**
  * **EN:** `"Grandma asked me to fetch her stashed jade bracelet hidden under the floor tiles. Good thing she remembered before our old apartment gets torn down. I need to get out of here before it's too late."`
  * **繁體中文：** `「阿嬤叫我在拆遷前回來拿藏在三樓地磚下的玉鐲。還好她及時想起來⋯⋯得趁還來得及趕快離開這裡。」`
* **Loop Realization (After descending 2 flights back to `3F`):**
  * **EN:** `"Wait... this is still 3F. I just walked down two floors. Why aren't the floor numbers on the walls anymore?"`
  * **繁體中文：** `「等等⋯⋯這裡怎麼還是三樓？我明明往下走了兩層。牆上的樓層牌怎麼全不見了？」`
* **Inspecting `2F` Door (`林` / Quiet Notice):**
  * **EN:** `"Ah—when I was young, Ms. Lin from downstairs always came up to complain about the noise I made, even when I was completely quiet."`
  * **繁體中文：** `「啊，小時候樓下的林阿姨總愛上來抱怨我太吵，明明那時候我根本安靜得要命。」`
* **Inspecting `4F` Door (Buckets & Ceiling Stain):**
  * **EN:** `"Every typhoon season, water from upstairs leaked straight through our bedroom ceiling. They never fixed their pipes."`
  * **繁體中文：** `「以前每到颱風季，樓上的漏水就會直接滲進我房間天花板，他們的水管從來沒修好過。」`
* **Inspecting `1F` Landing (Bicycles & Mailboxes):**
  * **EN:** `"I used to park my bicycle right under the first-floor stairs every single day after school."`
  * **繁體中文：** `「以前每天放學回家，我都把腳踏車塞在一樓樓梯底下。」`
* **Inspecting `5F` Gate Before `4F` Is Solved:**
  * **EN:** `"A locked iron gate leading to the rooftop... my memory feels hazy here. I should figure out the lower floors first."`
  * **繁體中文：** `「通往頂樓加蓋的鐵門⋯⋯這層樓的記憶有點模糊，先把下面幾層認出來再說吧。」`
* **After Reading Grandma's Text (`5F` Unlocked):**
  * **EN:** `"Grandma's message... Grandpa's flowerpots by the 5th-floor rooftop gate. That makes this 5F."`
  * **繁體中文：** `「阿嬤傳來的訊息⋯⋯五樓頂樓鐵門邊阿公種的花盆。所以這裡就是五樓。」`
* **All 5 Plaques Placed (`1F` Chain Drops):**
  * **EN:** `"That heavy sound from downstairs... the front door chain just dropped. I can finally leave."`
  * **繁體中文：** `「樓下傳來鐵鍊掉落的聲音⋯⋯一樓大門開了，終於可以出去了。」`

### Grandma's Smartphone Screen (Strictly Traditional Chinese)
* **Header:** `阿嬤 (Grandma)` — `剛剛 (Just now)`
* **Message Bubble:**
  `「手鐲拿到了嗎？五樓通往頂樓加蓋的鐵門邊，以前總堆著你阿公種花的花盆，替我多看一眼再走吧。」`
* **English Subtitle Shown Below Phone When UI Is Set to `EN`:**
  *"Did you get the bracelet? By the iron gate to the rooftop addition on the 5th floor, your grandpa's old flowerpots used to sit—take one last look for me before you leave."*

---

## 6. Procedural Audio Requirements (Web Audio API)

Synthesize all audio cleanly in real time without external files:
* **Terrazzo Footsteps:** Crisp, slightly hollow heel-toe taps with subtle concrete stairwell reverb scaled to walking speed.
* **Electrical Ballast Hum & Bulb Pop:** Low 60Hz fluorescent/incandescent buzz localized near ceiling fixtures, plus a sharp glass/spark transient when the `4F` bulb pops.
* **Distant Muffled Broadcast:** Low-pass filtered (`350 Hz`) voice/static murmur behind locked apartment doors that fades out smoothly as the player approaches within 2 meters.
* **Plaque Interaction:** Dry metallic/plastic *clack* when mounting or removing a `1F`–`5F` number plaque on the wall patch.
* **Smartphone Notification:** Crisp two-note chimes (`E5` → `B5`) paired with a low-frequency (`140 Hz`) pulsed vibration buzz when Grandma's message arrives.
* **Exit Chain Release:** Metallic rattling clatter echoing up the stairwell when the `1F` street door unlocks.
