# ml2026f-hw9-showcase

機器學習 115-1　HW09 － FontDiffuser（學號 112300218）

展示網頁：https://may940713.github.io/ml2026f-hw9-showcase/

網頁使用課程範例 [lctung/ml2026f-hw9-showcase](https://github.com/lctung/ml2026f-hw9-showcase)，字型換成自己的手寫字體。

| 等級 | 字型檔 | 電腦生成字數 | 缺字 |
|---|---|---|---|
| Simple | `MOE112300218.ttf` / `.woff2` | 3,751 | 0 |
| Medium | `Big5_Big5e_112300218.ttf` / `.woff2` | 15,888 | 0 |
| Strong | `noto112300218.ttf` / `.woff2` | 21,387 | 0 |

- 每個字型都包含稿紙上的 1,603 個手寫字；Medium 含 Simple 生成的字，Strong 含三個等級生成的字。
- Strong 的訓練修改：在自己的電腦（RTX 4050 Laptop，6GB）上訓練，將 batch size 8 改為 batch size 4 × gradient accumulation 2，共 5,000 steps。
