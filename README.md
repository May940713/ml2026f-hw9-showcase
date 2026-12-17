# ml2026f-hw9-showcase

機器學習 115-1　HW09 － FontDiffuser　手寫字體作品集（學號 112300218）

🔗 **展示網頁：https://may940713.github.io/ml2026f-hw9-showcase/**

用自己在 InkTrace-Web 寫的硬筆（工整）字微調 FontDiffuser，推論出沒寫過的字，再向量化、打包成字型。

## 字型

| 等級 | 推論字表 | 推論字數 | 字型檔（含手寫字） | 字型總字數 |
|---|---|---|---|---|
| Simple baseline | 教育部常用 4808 字 − 寫過的字 | 3,751 | `fonts/MOE112300218.ttf` / `.woff2` | 5,151 |
| Medium baseline | Big5 + Big5E − 常用字 − 寫過的字 | 12,137 | `fonts/Big5112300218.ttf` / `.woff2` | 17,288 |
| Strong baseline | 思源黑體 − Big5 − Big5E − 常用字 − 寫過的字 | 5,499 | `fonts/noto112300218.ttf` / `.woff2` | 22,787 |

- 親手寫的字：千字文 1,000 字，加上其他、英文數字、注音符號稿紙，共 1,398 字（重複的字以千字文為準）
- `.ttf`：安裝到電腦，在 Word 等軟體使用
- `.woff2`：網頁使用（展示網頁就是用它顯示）

## 流程

1. **書寫**：InkTrace-Web，只用「工整」（硬筆），訓練只用千字文
2. **訓練（微調）**：本機 Windows，RTX 4050 Laptop（6GB），5,000 steps，約 2.5 小時
   - Strong baseline 的修改：原設定 batch size 8 在 6GB 顯示卡上記憶體不足（每步 7.4 秒，預估 10 小時），
     改成 **batch size 4 × gradient accumulation 2**（等效 batch 8），每步約 1.6 秒
3. **推論**：DPM-Solver++，20 steps，每字約 2.4 秒；風格參考圖用筆畫多的「讓」
4. **向量化**：potrace（PNG → SVG）→ picosvg（去除黑塊）
5. **打包**：合併成 SVG 字型 → FontForge 輸出 TrueType / WOFF2，OS/2 代碼頁 950
   - 額外調整：字以格子中心放大 1.5 倍（原本只佔格子約 45%，字距太寬）、行高改為 1.05 em、
     補半形/全形空白、英數改為比例寬度

## 參考

- 作業說明：[ml2026f_hw09](https://docs.google.com/presentation/d/1YJhdorZ0mL24J-T_8oIDucnNN3gEsArl/edit?usp=sharing)
- 講義：[09-0_FontDiffuser](https://docs.google.com/presentation/d/1-OBg5ZAQqF69crPSnVddxusBbO_6hPWU/edit?usp=sharing)
- 論文：FontDiffuser: One-Shot Font Generation via Denoising Diffusion with Multi-Scale Content Aggregation and Style Contrastive Learning（AAAI 2024）
- 原始專案：[yeungchenwa/FontDiffuser](https://github.com/yeungchenwa/FontDiffuser)
