# Animating-Kanji-through-Time

**Live app:** https://mjr222.github.io/Animating-Kanji-through-Time/

## Description
This extension animates the history of selected Chinese (Han) characters (漢字/汉字, "hanzi") that are used in Japanese as 漢字 ("kanji"). Each character is shown in two of its ancient Chinese forms, oracle bone script and seal script, and in its modern Japanese form with Japanese stroke order and readings. Many modern Japanese forms match present-day traditional Chinese forms, but some differ, for example the Japanese simplified forms (新字体) standardized after World War II. This animator does not show the exact process by which Chinese characters were adopted into Japanese; instead, it shows how each character's shape changed over time, ending in its modern Japanese form. I focused on modern Japanese rather than Chinese because I am more comfortable with the language and its history.
 
### Script stages shown
- Oracle bone script (甲骨文字): late Shang dynasty, c. 1250–1050 BCE. Carved on turtle shells and animal bones for divination; the oldest substantial body of Chinese writing.
- Seal script (篆書): small seal script (小篆) was standardized under the Qin dynasty (221–206 BCE), developing from earlier Zhou-dynasty scripts.
- Regular script (楷書): emerged around the late Han dynasty (c. 2nd–3rd century CE) and matured by the Tang dynasty (7th century CE). The modern Japanese standard forms used here follow the Jōyō Kanji list (常用漢字表, 2010).
 
Where no oracle bone form is shown, the earliest form available in my references is used instead: bronze script (金文) for 和, and seal script for 色.
 
### Method 
The oracle bone, bronze, and seal forms were traced from reference images on Chinese Etymology (hanziyuan.net) and simplified into straight-line paths, so they approximate the shapes of the originals rather than reproducing them exactly. 見's oracle bone form (hanziyuan.net reference J20944) was further simplified by hand. The modern forms and their stroke order come from KanjiVG.
 
### Features
- **Shape slider:** moves each character through three stages: its earliest form (low), seal script (middle), and modern Japanese form (high).
- **Stroke order:** modern forms animate stroke by stroke in standard Japanese stroke order. Ancient forms appear all at once, since their original stroke order is not recorded.
- **Built-in `kanji(name, stage, center, size, start)` function:** user code can draw any supported kanji at any position, size, and start time, so users can write their own kanji drawings. A companion `kanji_duration(name, stage)` function gives how long a character takes to write, so characters can be written one after another.
- **Drawing menu entries:** 木 → 林 → 森 (tree, grove, forest), 目 + 人 → 見 (eye + person = see), 十人十色 (a four-character idiom, lit. "ten people, ten colors," meaning that everyone is different), 令和 (Reiwa, Japan's current era name)[1], 木を見て森を見ず (a finale that writes the proverb's kanji in order, with gaps where the kana go), and a Kanji playground where users can swap in any supported character.
- Each example uses a recursive row helper that writes a list of kanji left to right, starting each one when the previous one finishes.
- Characters that share components are shown side by side (木, 林, and 森; 目, 人, and 見), so users can see how compounds are built from simpler characters.
- Each example's comments explain what to notice (for example, that 十 was a single vertical line in oracle bone script) and credit the sources.
- **Caption panel:** shows the current stage's name and date, plus the readings and meaning of each kanji in the current drawing.
- **Save image:** downloads the current drawing as a PNG.
 
## Background/Motivation
Having studied Japanese for 10 years, and now being involved in projects documenting neographies (new scripts) with the Script Encoding Initiative at UC Berkeley, scripts and writing systems have stayed close to my heart from middle school through college. Alongside that is my interest in language change: how it is reflected in a language's writing system and vice versa, and how neighboring countries influence each other's ways of expression. Through this extension, I hope to highlight the complexity and beauty of a logographic script's characters, and how their modern forms were reached through centuries of change and adoption. Every time we look at a character, we are looking at history, but the modern form hides those details, along with the story of how the characters were adopted from China.
 
This is why I selected characters centered around the proverb 「木を見て森を見ず」 (lit. "looking at the trees and not seeing the forest"), which means losing sight of the big picture by focusing too much on small details. It has close equivalents in several European languages, such as the English "can't see the wood for the trees" (recorded as early as 1546), and is commonly thought to have entered Japanese from a Western proverb. I think this proverb also ties in with two core concepts of this course: tree recursion and abstraction. Abstraction lets us work with a whole tree without thinking about every branch below it, but focusing too closely on a single node can make us lose sight of the "forest" of the whole process. Whether in this course or in the trying times of the modern day, I hope this proverb reminds my peers not to get "lost in the sauce," and to re-evaluate their goals and passions and work backwards from there.
 
## Future Work
I hope to continue working on this extension by adding more characters and more detailed background on each character's origins and evolution. While I focused on kanji this time because I am more confident in my Japanese, I hope to research and add the evolution of characters in simplified and traditional Chinese, since China is the birthplace of these characters, as well as Korean Hanja. I also see this as a useful tool for beginners learning kanji, hanzi, or hanja, so I would like to add game features: matching saved characters to complete a 四字熟語 (four-character idiom), matching oracle bone and seal forms to their modern forms, and "drawing" a character from a given reading (kana or pinyin) or English translation. Another extension I would like to build soon is visualizing how the Japanese phonetic scripts, hiragana and katakana, were derived from Chinese characters (for example, カ from 加 and き from 幾). As the number of characters grows, I will also need intuitive ways to group them, such as by radical or pronunciation. Other features I plan to add: coloring each character by its components (for example, the two 木 in 林), smooth morphing or crossfading between stages, drawing the kana in the 木を見て森を見ず finale, and a vertical (縦書き) layout option, since both traditional Japanese and oracle bone inscriptions were usually written top to bottom.
 
## Notes
[1] Reiwa began on May 1, 2019, with the accession of Emperor Naruhito. The name was taken from the preface to a group of plum-blossom poems in the Man'yōshū (万葉集), Japan's oldest surviving poetry anthology, making it the first era name drawn from a Japanese classic rather than a Chinese one, although that preface itself echoes earlier Chinese literature. Japan's Ministry of Foreign Affairs explained its meaning in English as "beautiful harmony." 令 is also notable because its printed (Mincho) form and its common handwritten form, whose bottom looks like マ, differ, and both are considered correct.
 
## Characters Selected
木、林、森、人、目、見、十、色、令、和
 
## References
  1. Apel, Ulrich, and contributors. KanjiVG. https://kanjivg.tagaini.net (stroke order data; CC BY-SA 3.0).
  2. Agency for Cultural Affairs (文化庁). 常用漢字表 [Jōyō Kanji List]. 2010.
  3. Prime Minister's Office of Japan (首相官邸). Announcement of the new era name 「令和」. April 1, 2019.
  4. Sears, Richard. Chinese Etymology 字源. https://hanziyuan.net.
  5. Shirakawa Shizuka (白川静). 常用字解 [Jōyō Jikai]. 2nd ed. Heibonsha, 2012.
  6. Wiktionary. "Glyph origin" sections for individual characters. https://en.wiktionary.org
  
## Credits
- Ancient forms: simplified line tracings based on Richard Sears' Chinese Etymology (hanziyuan.net)
- Modern forms and stroke order: KanjiVG (kanjivg.tagaini.net), CC BY-SA 3.0
- Built for CS 61A (Fall 2026), Animator project.
