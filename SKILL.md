---
name: nnbodysuit
description: 恩恩的緊身衣參考庫：以劍星（Stellar Blade）為主要範本，整理中西方奇幻與科幻 3A 遊戲的緊身衣、駕駛服、甲下內襯設計，拆成底衣、分割線、材質、發光線、配色、盔甲逐片組裝六類積木，附 28 條英文提示詞和隨機抽籤規則；另有女泳裝系列 12 項和比基尼系列 12 項（只有女泳裝 1～6 符合遮蓋規則，其餘要岡育解除遮蓋規則才用）。用在「Boss 現身咆哮後，鏡頭轉到恩恩，內層緊身衣上逐片穿甲」或爆衣後留下的內襯。使用者說「用 nnbodysuit」「緊身衣」「內層緊身衣穿甲」「穿甲」「泳裝」「比基尼」時使用。
---

# nnbodysuit：緊身衣參考庫

給恩恩的 AI 照片和短影音用。緊身衣在這裡有兩個角色：

1. **內層緊身衣＋盔甲逐片組裝**：Boss 現身咆哮後，鏡頭轉到恩恩身上，她身上是一件貼身緊身衣，盔甲一片一片飛來扣上。
2. **爆衣魔法後留下的內襯**：外層盔甲炸裂後，留下的就是這件緊身衣（接 nnmagic 爆衣魔法）。

以劍星的奈米服為主要範本，其他遊戲補東方勁裝、甲下內襯、裝甲內襯等變化。

## 一、硬規則（每次都要遵守）

1. **遮好**：緊身衣一定遮住上身、臀部和大腿，褲管一路延伸到靴子。固定寫 `covering her torso, hips and thighs, full-length legs down to her boots, no high-cut`。
2. **不透明**：不寫 see-through、sheer、transparent、mesh、lace。網紗、薄紗、膚色拼接都不收。
3. **不裸露、不像內衣**：不寫 naked、nude、exposed skin、lingerie、bikini、bodystocking。胸口不開大洞，腰側不挖空。
4. **不高衩**：腿部開口不往上收，臀部兩側不開衩。
5. **真人寫實、不美肌**：`photorealistic, natural skin texture, no beauty filter, no retouching`。
6. **臉不能換**：變身、穿甲、爆衣時一律加 `same face throughout, her expression shifts gradually`。恩恩第一次入鏡是側臉特寫，之後角度可以換，但身體和視線朝 Boss（nnreels 硬規則第 4、12 條，站位見 nnblocking）。
7. **提示詞不寫遊戲名、角色名、服裝商品名**：用設計語言描述，例如寫 `a glossy emerald-green high-collar bodysuit with white forearm guards`，不寫遊戲或角色的名字。
8. **慢慢變化**：盔甲逐片扣上，寫 `one piece at a time`、`in sequence`，不要一瞬間整套出現。
9. 成品照 nnreels 硬規則第 8 條：先接好整支，再用 RIFE 補幀到 48fps，輕量輸出。
10. **J 罩杯曲線要看得出來**（nnreels 硬規則第 7 條，2026-12-30 岡育加）：緊身衣全包也一樣，曲線靠布料貼身和盔甲順著身形塑形表現，不靠露膚；胸口照樣用不透明高領布料遮好。小滴生成加 `her J-cup curves clearly shaping the opaque high-neck fabric, sculpted armor following her curves`；給 Muse 不寫罩杯，改寫 `pronounced hourglass silhouette, fitted suit and sculpted armor following her curves`（盡量，不保證）。
11. **泳裝和比基尼**：第十一、十二節的女泳裝 7～12 和比基尼 1～12 跟第 1、3、4 條衝突，只有岡育明確解除遮蓋規則時才用；預設只用女泳裝 1～6。

## 二、用在哪一段

分鏡和秒數以 nnreels 硬規則為準（Boss 先現身咆哮，鏡頭轉到恩恩側臉，拉遠全身後變身，25 秒內結束在變身完成）。本技能只負責變身那段的緊身衣：

- **A 爆衣附魔**：外層盔甲先裂再慢慢剝落，留下貼身緊身內襯，魔法光紋亮起。
- **B 內緊身衣穿甲**：原本外衣化成光點散去，露出內層緊身衣，盔甲逐片飛來扣上（見第七節）。

## 三、參考設計

「採用」欄寫這套可以借哪些設計語言；「不採用」欄寫違反第一節硬規則、不能照抄的地方。設計特點以連結頁面的文字和頁面圖片為準。

### 主要範本：劍星（Stellar Blade）

| 編號 | 服裝 | 設計特點 | 採用 | 不採用 | 來源 |
|---|---|---|---|---|---|
| 1 | 第 7 空降小隊行星空降服（Planet Diving Suit 7th，開場預設服） | 亮面祖母綠全身緊身衣，白色前胸片和白色長護臂，露肩但有綠色肩帶，高領，胸口和腰側有綠色發光圓點，大腿外側白色直條和直排字樣，一體式長靴 | 亮面綠＋白配色、白色護臂、發光圓點、大腿直條 | 露肩可以保留，但胸口要蓋滿 | [連結](https://stellarblade.wiki.fextralife.com/Planet_Diving_Suit_(7th)) |
| 2 | 第 2 空降小隊行星空降服（Planet Diving Suit 2nd） | 全黑亮面緊身衣，長袖連手套，高領，黃色細線像電路一樣從前胸延伸到小腿，腰側有橘色發光六角燈，大腿直排字樣 | 黑＋黃電路細線、腰側發光模組，**最適合當內層緊身衣** | 無 | [連結](https://stellarblade.wiki.fextralife.com/Planet_Diving_Suit_(2nd)) |
| 3 | 原型行星空降服（Prototype Planet Diving Suit） | 黑色無袖高領緊身衣，前胸中央一條綠色發光直線，黃色細線勾邊，腰側和大腿外側有扣環零件，腳踝發光環 | 前胸中央發光直線、黃色勾邊、腳踝光環 | 腰側和腋下的膚色拼接、側腰挖空 | [連結](https://stellarblade.wiki.fextralife.com/Prototype_Planet_Diving_Suit) |
| 4 | 第 3 空降小隊行星空降服（Planet Diving Suit 3rd） | 和第 3 項同一件內層緊身衣，外面加一件棕色短版皮外套，領口有毛 | 外層短外套＋內層緊身衣的疊穿，外套可以在變身時脫掉 | 同第 3 項的膚色拼接 | [連結](https://stellarblade.wiki.fextralife.com/Planet_Diving_Suit_(3rd)) |
| 5 | 太空探索內襯服（Orca Exploration Suit） | 官方設定是「穿在太空衣裡面」的內襯，黑色緊身褲配白色斜向色塊 | 「穿在外層裝備底下的內襯」這個概念 | 紫色短外套、胸口和腰部挖空、大腿側開衩 | [連結](https://stellarblade.wiki.fextralife.com/Orca_Exploration_Suit) |

劍星服裝總表：[Nano Suits](https://stellarblade.wiki.fextralife.com/Nano_Suits)。表上還有白色忍者服、神經連結服等，但頁面寫明露出較多或圖片顯示高衩、綁帶，所以不收。

### 西方科幻與奇幻

| 編號 | 遊戲／服裝 | 設計特點 | 採用 | 不採用 | 來源 |
|---|---|---|---|---|---|
| 6 | 密特羅德 零式戰鬥服（Zero Suit） | 穿在動力服底下的藍色全身緊身衣，強調活動方便，身上有外星文明的紋樣，背後有淡紅色發光標記 | 「裝甲底下的內襯」概念、背後發光標記 | 部分版本剪裁偏露，只借概念 | [連結](https://www.metroidwiki.org/wiki/Zero_Suit) |
| 7 | 密特羅德 動力服重新裝備 | 在任天堂明星大亂鬥中，只穿零式戰鬥服時可以發動最後一擊，重新穿回動力服 | 「從內襯變回全身裝甲」的變身方向 | 無 | [連結](https://supersmashbros.fandom.com/wiki/Power_Suit_Samus) |
| 8 | 質量效應 N7 護甲 | 說明文字寫護甲是「布質護甲和緩衝襯墊的雙層結構」，外面再加輕量陶瓷板 | 內襯＋外層硬板的兩層結構 | 無 | [連結](https://masseffect.fandom.com/wiki/N7_Armor) |
| 9 | 地平線 期待的黎明 Nora Brave 服裝 | 底層是亞麻內襯，外面是獸皮上衣和肩上的毛皮，護腕由獸皮、毛皮墊、機械板三層組成，用編織繩固定 | 部落風內襯＋機械零件用繩子綁上的組裝方式 | 無 | [連結](https://horizon.fandom.com/wiki/Nora_Brave) |
| 10 | 蓓優妮塔（Bayonetta） | 官方設計部落格：主題色是黑色，長髮纏繞全身當裝飾和保護，強調修長四肢 | 黑色緊身輪廓、頭髮纏繞手臂的線條 | 召喚時頭髮離開身體、服裝變少的設定 | [連結](https://www.platinumgames.com/official-blog/article/1278) |
| 11 | 尼爾：自動人形 2B | 維基百科：設計走俐落的黑色，被評為高級訂製服風格，但也因偏性感、像戀物服裝而有爭議 | 只借「俐落黑色」和精緻剪裁 | 整體造型不照抄 | [連結](https://en.wikipedia.org/wiki/2B_(Nier:_Automata)) |
| 12 | 鬥陣特攻 D.Va | 維基百科：粉紅色是核心設計，出現在預設造型的緊身衣上；設定是機甲受損時駕駛可以彈出，在外面作戰 | 駕駛服概念、單一主題色貫穿全身 | 無 | [連結](https://en.wikipedia.org/wiki/D.Va_(Overwatch)) |

### 東方武俠與甲下內襯

| 編號 | 遊戲／服裝 | 設計特點 | 採用 | 不採用 | 來源 |
|---|---|---|---|---|---|
| 13 | 永劫無間 | 官方美術復盤：走「硬派寫實」，頭身比 7.5～8，袖子、肩膀、胯部都要方便大幅動作，避免大袖、長裙 | 寫實東方勁裝、利於動作的剪裁 | 無 | [連結](https://www.gcores.com/articles/155405) |
| 14 | 逆水寒 俠客行時裝 | 官方公告：「一襲勁裝疾服」，黑色主題，厚實布料上用銀線繡水浪、祥雲，皮革手套和腰帶 | 黑色勁裝、銀色刺繡紋樣、皮革腰帶 | 無 | [連結](https://h.163.com/news/official/20241106/37231_1191650.html) |
| 15 | 劍網3 天極套 | 官方介紹：「干練勁裝」把繩、帶、暗器做成實體；唐門「玄衣裹身」；蒼雲「金線沿玄甲縫隙游走」 | 勁裝上的繩帶細節、盔甲縫隙裡的金線 | 部分門派有薄紗袖，不收 | [連結](https://jx3.17173.com/content/04082025/163311427.shtml) |
| 16 | 逆水寒手游 服裝製作 | 官方訪談：以宋代為背景，追求東方美學，按現實邏輯還原一針一線，重視材質和布料解算 | 真實布料質感、縫線細節 | 無 | [連結](https://www.gameres.com/901203087.html) |
| 17 | 黑神話：悟空 行者套裝 | 開局基本裝備，分成頭巾、衣、腕纏、腿纏四件，材料是紗線 | 布衣加腕纏、腿纏的東方底層 | 無 | [連結](https://www.ign.com/wikis/black-myth-wukong/Pilgrim_Set) |
| 18 | 中世紀甲下襯衣（非遊戲，歷史資料） | 絎縫的襯衣穿在鎖子甲或板甲底下，貼身剪裁以配合外層甲，早期是套頭穿 | 絎縫菱格紋、甲下內襯的概念 | 無 | [連結](https://myarmoury.com/feature_spot_quilted.php) |
| 19 | 鳴潮 | 報導：服裝、顏色、輪廓會交代角色來自哪個地區；璜龍角色的服裝連到當地文化 | 用配色和紋樣交代世界觀 | 無 | [連結](https://www.thegamer.com/wuthering-waves-evolving-world-character-design-music-storytelling/) |
| 20 | 崩壞：星穹鐵道 仙舟羅浮 | 報導：設計靈感來自先秦「求仙」神話和黃金時代科幻，目標是同時有復古和未來感 | 東方古典＋科幻的混搭方向 | 無 | [連結](https://www.siliconera.com/honkai-star-rail-xianzhou-luofu-inspired-by-pre-qin-dynasty-myth-golden-era-sci-fi/) |

## 四、積木 1：底衣與分割線

| 編號 | 中文 | 英文提示詞 |
|---|---|---|
| 1 | 高領長袖一體式（劍星第 2 空降服型） | `a seamless high-collar, long-sleeve full-body bodysuit with integrated gloves and boots` |
| 2 | 高領露肩肩帶式（劍星第 7 空降服型） | `a high-collar bodysuit with open shoulders held by slim straps, long fitted sleeves starting below the shoulder` |
| 3 | 前胸中央拉鍊線 | `a single vertical seam line running down the center of the chest from collar to waist` |
| 4 | 前胸白色胸片 | `a contrasting chest panel shaped like a narrow shield over the sternum` |
| 5 | 大腿外側直條 | `a straight contrasting stripe running down the outside of each leg from hip to ankle` |
| 6 | 小腿斜向色塊 | `diagonal contrasting panels wrapping the calves` |
| 7 | 腰封分割 | `a fitted waistband panel dividing the torso and hips, with small buckles at the sides` |
| 8 | 東方勁裝交領 | `a fitted crossed-collar martial jacket bodysuit with wrapped forearm bindings and a wide belt` |
| 9 | 絎縫甲下襯 | `a fitted quilted under-armor suit with a subtle diamond-stitched pattern` |
| 10 | 駕駛服立領 | `a pilot bodysuit with a stand-up collar, padded shoulders and a harness strap across the chest` |

每一條後面都接：`covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque`。

## 五、積木 2：材質

| 編號 | 中文 | 英文提示詞 | 對應 nnelement |
|---|---|---|---|
| 1 | 亮面塗層（劍星主要質感） | `glossy coated stretch fabric with soft specular highlights` | 5 石油（黑色虹彩光澤） |
| 2 | 霧面科技布 | `matte technical stretch fabric with fine woven texture` | 無 |
| 3 | 碳纖維紋 | `dark carbon-fiber weave texture` | 無 |
| 4 | 緞面東方布 | `smooth satin with subtle woven cloud patterns` | 10 珍珠（柔和虹彩） |
| 5 | 絎縫亞麻 | `quilted linen padding with visible stitching` | 無 |
| 6 | 皮革拼接 | `supple leather panels with fine stitching` | 無 |
| 7 | 液態金屬光澤 | `liquid chrome sheen flowing over the fabric` | 11 鍍鉻 |
| 8 | 黑曜石亮面 | `glossy black volcanic-glass finish with sharp reflections` | 7 黑曜石 |
| 9 | 玉石光澤點綴 | `polished jade-like inlays on the collar and belt` | 2 翡翠 |
| 10 | 蛋白石變彩 | `shimmering shifting rainbow sheen across the surface` | 8 蛋白石 |

材質只改變表面質感，不改變遮蓋範圍。透明類材質（水晶、鑽石）只當鑲嵌點綴，不當底衣。

## 六、積木 3：發光線與能量線

| 編號 | 中文 | 英文提示詞 |
|---|---|---|
| 1 | 電路細線 | `thin glowing circuit-like lines tracing from her chest down to her calves` |
| 2 | 前胸中央直線 | `a single glowing vertical line down the center of her chest` |
| 3 | 發光圓點 | `small glowing round nodes on her collar, chest and hips` |
| 4 | 腰側模組燈 | `glowing hexagonal modules on both sides of her waist` |
| 5 | 腳踝光環 | `a thin glowing ring around each ankle` |
| 6 | 背後發光標記 | `a faint glowing emblem on her upper back` |
| 7 | 盔甲縫隙金線 | `gold light running along the seams between armor plates` |
| 8 | 銀色刺繡流光 | `silver embroidered wave and cloud patterns that shimmer faintly` |
| 9 | 能量由下往上流動 | `pulses of light traveling upward along the suit lines as it powers on` |
| 10 | 生物發光脈絡 | `softly glowing veins of living light spreading across the suit` |

發光線的顏色跟第八節配色一起決定。

## 七、積木 4：盔甲逐片組裝（內層緊身衣＋穿甲）

組裝順序固定由下往上、由內而外，每片扣上時接縫亮一下：

| 順序 | 部位 | 英文提示詞 |
|---|---|---|
| 1 | 內層緊身衣亮起 | `the lines on her bodysuit light up one by one, marking where each armor piece will attach` |
| 2 | 靴子與護脛 | `armored boots and shin guards fly in and lock onto her lower legs with a flash at the seams` |
| 3 | 護膝與腿甲 | `knee guards and thigh plates snap into place over the bodysuit` |
| 4 | 腰帶與腰甲 | `a segmented belt and hip plates close around her waist` |
| 5 | 護臂與手套 | `bracers and armored gloves slide onto her forearms and clamp shut` |
| 6 | 胸甲 | `a chest plate settles over her torso and locks onto the collar ring` |
| 7 | 肩甲 | `shoulder pauldrons drop onto her shoulders and lock with a pulse of light` |
| 8 | 完成 | `the armor seams glow once, then settle into a steady light, fully armored over her bodysuit` |

寫成一段影片提示詞時：

```
she stands in her fitted bodysuit, the lines on it light up one by one; then armor pieces fly in one at a time in sequence: boots and shin guards, knee guards and thigh plates, belt and hip plates, bracers and gloves, chest plate, shoulder pauldrons, each locking on with a flash at the seams; finally the seams glow once and settle into a steady light. Same face throughout, her expression shifts gradually from calm to determined. Covering her torso, hips and thighs, no high-cut, fully opaque, rigid shapes, no morphing, no flicker.
```

反向就是爆衣附魔：盔甲先出現發光裂痕，再一片一片慢慢剝落，留下同一件緊身衣（nnmagic 爆衣魔法安全寫法）。

盔甲樣式沿用 nnequipment 的廓形：輕裝（皮甲、綁腿）、皮裝、重裝（西方板甲、東方明光鎧、山文甲、日式大鎧）。

## 八、積木 5：配色

| 編號 | 中文 | 英文提示詞 | 參考 |
|---|---|---|---|
| 1 | 祖母綠＋白 | `emerald green with crisp white panels, green glow` | 劍星第 7 空降服 |
| 2 | 黑＋黃 | `glossy black with thin yellow circuit lines, orange glow` | 劍星第 2 空降服 |
| 3 | 黑＋綠＋暗黃 | `black with green and dark yellow accents, green glow` | 劍星原型空降服 |
| 4 | 深藍 | `deep blue with pale red glowing markings` | 零式戰鬥服 |
| 5 | 粉紅＋白 | `pink and white pilot colors` | D.Va |
| 6 | 全黑 | `sleek all black with subtle sheen` | 蓓優妮塔、2B |
| 7 | 黑＋銀 | `black with silver embroidered patterns` | 逆水寒俠客行 |
| 8 | 玄黑＋金 | `dark iron black with gold lines along the seams` | 劍網3 蒼雲 |
| 9 | 亞麻＋獸皮棕 | `natural linen beige with brown hide and fur accents` | 地平線 Nora Brave |
| 10 | 珍珠白＋金 | `pearl white with gold trim, warm golden glow` | 自訂，配合 nnelement 珍珠、黃金 |

## 九、隨機抽籤規則

每次抽緊身衣時，五個池子各抽一個：

1. **底衣**（第四節，10 項）
2. **材質**（第五節，10 項）
3. **發光線**（第六節，10 項）
4. **配色**（第八節，10 項）
5. **變身方式**：擲硬幣，1＝A 爆衣附魔，2＝B 內緊身衣穿甲。抽到 B 時，再從 nnequipment 抽盔甲廓形。

抽法照 nnreels：用亂數、骰子或手機亂數 App，不固定種子；使用者指定就照指定。

組合寫法：

```
[底衣], made of [材質], [配色], [發光線], covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque
```

衝突處理：

- 抽到底衣 8（東方勁裝）或 9（絎縫襯）時，材質如果抽到亮面塗層或液態金屬，改用緞面、絎縫亞麻或皮革，保持布料感。
- 材質抽到透明類點綴時，只放在領口、腰帶、護腕。
- 發光線顏色以配色為準。

## 十、英文提示詞片段（28 條）

照片用 1～16，影片變身用 17～28。每條都可以直接接在恩恩外型後面。

| 編號 | 用途 | 英文提示詞 |
|---|---|---|
| 1 | 照片 | `a glossy emerald-green high-collar bodysuit with white chest panel and white forearm guards, small green glowing nodes on the chest and hips, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 2 | 照片 | `a glossy black long-sleeve high-collar bodysuit with thin yellow circuit-like lines running from chest to calves, glowing orange hexagonal modules at the waist, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 3 | 照片 | `a black sleeveless high-collar bodysuit with a glowing green vertical line down the center of the chest, thin yellow piping along the seams, glowing rings at the ankles, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 4 | 照片 | `a black high-collar bodysuit with green center line and yellow piping, worn under a cropped brown leather jacket with a fur collar, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 5 | 照片 | `a deep blue full-body undersuit with subtle alien markings and a faint red glowing emblem on the upper back, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 6 | 照片 | `a pink and white pilot bodysuit with a stand-up collar and padded shoulders, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 7 | 照片 | `a sleek all-black fitted bodysuit with long hair wrapped around her arms like ribbons, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 8 | 照片 | `a fitted black martial bodysuit with silver embroidered waves and clouds, leather gloves and a wide leather belt, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 9 | 照片 | `a fitted dark martial bodysuit with wrapped forearm bindings, cords and small hidden-weapon pouches on the belt, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 10 | 照片 | `a fitted quilted under-armor suit with diamond stitching, leather straps ready to hold armor plates, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 11 | 照片 | `a linen-beige fitted undersuit with brown hide panels, fur shoulder trim and machine-metal bracers tied on with braided cord, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 12 | 照片 | `a matte charcoal bodysuit with dark carbon-fiber texture and a segmented belt, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 13 | 照片 | `a pearl-white satin bodysuit with gold trim and softly glowing golden lines, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 14 | 照片 | `a glossy black bodysuit with a liquid chrome sheen and thin cyan light lines, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 15 | 照片 | `a deep green satin bodysuit with polished jade inlays on the collar and belt, faint jade-green glow, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 16 | 照片 | `a dark iron-black fitted bodysuit with gold lines tracing where armor seams will sit, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` |
| 17 | 影片：穿甲 | `the lines on her bodysuit light up one by one, marking where each armor piece will attach, same face throughout` |
| 18 | 影片：穿甲 | `armored boots and shin guards fly in and lock onto her lower legs with a flash at the seams` |
| 19 | 影片：穿甲 | `knee guards and thigh plates snap into place over the bodysuit, one side then the other` |
| 20 | 影片：穿甲 | `bracers and armored gloves slide onto her forearms and clamp shut` |
| 21 | 影片：穿甲 | `a chest plate settles over her torso and locks onto the collar ring, shoulder pauldrons drop onto her shoulders` |
| 22 | 影片：穿甲 | `the armor seams glow once, then settle into a steady light, fully armored over her bodysuit, same face throughout` |
| 23 | 影片：東方穿甲 | `dark lamellar armor plates with gold-lined seams assemble piece by piece over her fitted martial bodysuit, tied down with cords` |
| 24 | 影片：部落穿甲 | `machine-metal plates and hide guards are pulled onto her linen undersuit by braided cords, locking one by one` |
| 25 | 影片：爆衣附魔 | `her outer armor first shows glowing cracks, then slowly peels away piece by piece in slow motion, leaving only a torn, battle-worn fitted inner bodysuit that stays covering her torso, hips and thighs, no high-cut, same face throughout` |
| 26 | 影片：爆衣附魔 | `glowing power lines race along her fitted bodysuit and her weapon blazes with light, a towering aura rising around her` |
| 27 | 影片：轉場 | `the camera turns from the roaring boss back to her side profile, wind from the roar blowing her hair forward` |
| 28 | 影片：收尾 | `fully armored, she walks forward toward the boss, the suit lines glowing steadily, same face throughout, rigid shapes, no morphing, no flicker` |

## 十一、女泳裝系列（12 項，2026-12-30 新增）

可以接奇幻盔甲：泳裝當內層，盔甲照第七節逐片扣上；或爆衣後留下泳裝式內襯。「遮蓋規則」欄：✅＝符合第一節硬規則和 nnreels 硬規則第 3 條，可以直接用；❌＝跟遮蓋規則衝突，**只有岡育明確解除遮蓋規則時才用**。

| 編號 | 中文 | 說明 | 英文提示詞 | 遮蓋規則 | 來源 |
|---|---|---|---|---|---|
| 1 | 長袖全身潛水衣 | 從脖子包到腳踝的整件式潛水衣，霧面橡膠質感 | `a sleek full-length neoprene wetsuit with long sleeves and a high zip collar, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` | ✅ | [Wetsuit](https://en.wikipedia.org/wiki/Wetsuit) |
| 2 | 全身競速泳衣 | 高科技壓縮布料的全身款競速泳衣，表面有拼接焊線 | `a full-body competition racing swimsuit of glossy compression fabric with bonded seams, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` | ✅ | [LZR Racer](https://en.wikipedia.org/wiki/LZR_Racer) |
| 3 | 高領長袖防曬連身泳衣＋長泳褲 | 衝浪防曬衣的高領長袖上身，接同色全長泳褲 | `a high-neck long-sleeve rash-guard swimsuit with matching full-length swim leggings, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` | ✅ | [Rash guard](https://en.wikipedia.org/wiki/Rash_guard) |
| 4 | 全包式泳裝 | 長版上衣加全長泳褲，包到手腕和腳踝（不寫頭巾） | `a full-coverage swimsuit with a long fitted tunic top and full-length swim leggings, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` | ✅ | [Burkini](https://en.wikipedia.org/wiki/Burkini) |
| 5 | 鱗片紋全身泳衣 | 魚鱗壓紋、虹彩光澤的全身泳衣，像人魚皮 | `a full-length high-neck swimsuit with embossed iridescent fish-scale texture, long sleeves, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` | ✅ | 奇幻自訂 |
| 6 | 水晶鑲邊高領連身泳衣＋長泳褲 | 高領泳衣的領口和腰線鑲水晶，接全長泳褲 | `a high-neck long-sleeve swimsuit with crystal trim along the collar and waistline, matching full-length swim leggings, covering her torso, hips and thighs, full-length legs down to her boots, no high-cut, fully opaque` | ✅ | 奇幻自訂 |
| 7 | 及膝競速泳衣 | 包到膝蓋的競速泳衣 | `a kneeskin competition swimsuit of matte compression fabric, covering her torso, hips and thighs down to the knees, fully opaque` | ❌ 只符合 nnreels 第 3 條；不符合本庫第 1 條「褲管延伸到靴子」 | [Swimsuit（kneeskin）](https://en.wikipedia.org/wiki/Swimsuit) |
| 8 | 短袖短褲潛水衣 | 短袖、短褲管的潛水衣 | `a short-sleeve spring wetsuit with short legs` | ❌ 大腿露出 | [Wetsuit（spring suit）](https://en.wikipedia.org/wiki/Wetsuit) |
| 9 | 經典連身泳衣 | 最常見的一件式泳衣 | `a classic one-piece tank swimsuit` | ❌ 腿部開口、大腿露出 | [One-piece swimsuit](https://en.wikipedia.org/wiki/One-piece_swimsuit) |
| 10 | 挖背競技連身泳衣 | 背後 Y 字挖背的競技泳衣 | `an athletic racerback one-piece swimsuit` | ❌ 背部挖空、大腿露出 | [One-piece swimsuit（racerback）](https://en.wikipedia.org/wiki/One-piece_swimsuit) |
| 11 | 鱗甲連身泳衣 | 金屬小鱗片排成的連身泳衣，可直接接盔甲 | `a one-piece swimsuit made of small overlapping metal scales with a high neck` | ❌ 大腿露出 | 奇幻自訂 |
| 12 | 珍珠鑲邊人魚連身泳衣 | 珍珠和貝殼鑲邊的連身泳衣 | `a one-piece swimsuit with pearl and seashell trim, soft pearlescent sheen` | ❌ 大腿露出 | 奇幻自訂 |

## 十二、比基尼系列（12 項，2026-12-30 新增）

**整個系列都跟遮蓋規則衝突**（露出腹部和大腿，也違反第一節第 3 條「不寫 bikini」），全部 ❌，只有岡育明確解除遮蓋規則時才用。可以接盔甲：盔甲照第七節扣在外面。

| 編號 | 中文 | 說明 | 英文提示詞 | 來源 |
|---|---|---|---|---|
| 1 | 三角比基尼 | 兩片三角形上身＋綁帶下身，最早的比基尼樣式 | `a classic triangle bikini` | [Bikini](https://en.wikipedia.org/wiki/Bikini) |
| 2 | 細帶比基尼 | 細繩綁帶、布料最少的款式 | `a string bikini` | [Bikini variants](https://en.wikipedia.org/wiki/Bikini_variants) |
| 3 | 平口抹胸比基尼 | 一圈平口布包住胸口，沒有肩帶 | `a bandeau bikini` | [Bikini variants](https://en.wikipedia.org/wiki/Bikini_variants) |
| 4 | 背心式比基尼（坦基尼） | 上身是包到腹部的背心，下身是比基尼褲 | `a tankini with a fitted tank top and bikini bottoms` | [Bikini variants](https://en.wikipedia.org/wiki/Bikini_variants) |
| 5 | 細肩帶小可愛比基尼 | 上身是細肩帶小可愛 | `a camikini with a camisole top and bikini bottoms` | [Bikini variants](https://en.wikipedia.org/wiki/Bikini_variants) |
| 6 | 四角褲比基尼 | 比基尼上身配四角短褲 | `a bikini top with boy-short bottoms` | [Bikini variants（granny bikini）](https://en.wikipedia.org/wiki/Bikini_variants) |
| 7 | 繞頸綁帶比基尼 | 上身用繞過脖子的綁帶固定 | `a halterneck bikini` | 自訂 |
| 8 | 高腰比基尼 | 下身褲頭拉到肚臍附近 | `a high-waisted bikini` | 自訂 |
| 9 | 運動款比基尼 | 運動內衣式上身，寬肩帶 | `a sporty bikini with a crop-top style top and wide straps` | 自訂 |
| 10 | 鎖子甲比基尼 | 奇幻作品常見的金屬比基尼盔甲 | `a fantasy chainmail bikini armor` | [Chainmail bikini](https://en.wikipedia.org/wiki/Chainmail_bikini) |
| 11 | 水晶鑲邊比基尼 | 邊緣鑲水晶、會折光 | `a bikini with crystal trim that catches the light` | 奇幻自訂 |
| 12 | 珍珠貝殼比基尼 | 人魚風的貝殼上身和珍珠串 | `a mermaid-style seashell bikini with pearl strands` | 奇幻自訂 |

### 和遮蓋規則衝突的項目（一覽）

- 女泳裝：7 及膝競速泳衣（只違反本庫第 1 條的全長褲管）、8 短袖短褲潛水衣、9 經典連身泳衣、10 挖背競技連身泳衣、11 鱗甲連身泳衣、12 珍珠鑲邊人魚連身泳衣。
- 比基尼：1～12 全部。
- 可以直接用的只有女泳裝 1～6。
- 第一節硬規則和 nnreels 硬規則第 3 條（爆衣留下的內襯遮住上身、臀部和大腿、不高衩）、變身 B 的緊身衣要完整遮住上身、臀部和大腿，都**沒有改**。抽籤時預設只抽女泳裝 1～6。

## 十三、和其他 nn 技能的關係

- **nnmagic**：爆衣魔法後留下的內襯，改用本庫抽到的緊身衣描述，但保留 nnmagic 的安全寫法。
- **nnelement**：材質對照見第五節。
- **nnequipment**：穿甲時的盔甲廓形。
- **nnreels**：之後要併入時再新增緊身衣池子（池子 T 已經給 nnblocking 站位角度用了）。目前 nnreels 沒有本庫的副本。
- **nnblocking**：站位和鏡頭角度。

## 來源

見 `sources/references.md`。
