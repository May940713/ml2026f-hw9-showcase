# ml2026f-hw9-showcase

機器學習 115-1　HW09 － FontDiffuser　陳詩樺　112300218

展示網頁：https://may940713.github.io/ml2026f-hw9-showcase/

| 等級 | 字型檔 | 電腦生成字數 | 缺字 |
|---|---|---|---|
| Simple | `MOE112300218.ttf` / `.woff2` | 3,751 | 0 |
| Medium | `Big5_Big5e_112300218.ttf` / `.woff2` | 15,888 | 0 |
| Strong | `noto112300218.ttf` / `.woff2` | 21,387 | 0 |

- 每個字型都包含 1,603 個親手寫的字（InkTrace-Web，工整）；Medium 包含 Simple 的字，Strong 包含三個等級的字
- Strong 的訓練修改：在 RTX 4050 Laptop（6GB）本機訓練，batch size 由 8 改為 4，搭配 gradient accumulation 2（等效 batch 8），5,000 steps
- 網頁使用課程範例：https://github.com/lctung/ml2026f-hw9-showcase
