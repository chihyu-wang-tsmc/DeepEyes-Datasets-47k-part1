# DeepEyes-Datasets-47k-part1（DeepEyes-47K，第 1／2 個）

這個 repo 放：`README.md`、`data_0.1.2_visual_toolbox_v2.parquet` part00～part19、`data_thinklite_reasoning_acc.parquet` part00～part32、`data_v0.8_visual_toolbox_v2.parquet` part00～part27。

DeepEyes-47K 整份 4.84 GB，分成 2 個 repo，每個約 4 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 能放大局部再回答的多輪看圖題 |
| 訓練步驟 | 圖文 RL |
| 規模 | 約 4.7 萬題 |
| 用到的訓練框架 | verl-recipe 的 DeepEyes |
| 授權 | Apache-2.0 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `DeepEyes-Datasets-47k/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[ChenShawn/DeepEyes-Datasets-47k](https://huggingface.co/datasets/ChenShawn/DeepEyes-Datasets-47k)，revision `5546681e28fa2eda9f60a9ea9dd0cf291216ded3`，2026-12-18 下載，收錄 4 個檔案、4,844,921,096 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`DeepEyes-Datasets-47k/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 289 | part1 |
| `data_0.1.2_visual_toolbox_v2.parquet` | 990,263,397 | part1:00-19 |
| `data_thinklite_reasoning_acc.parquet` | 1,656,152,904 | part1:00-32 |
| `data_v0.8_visual_toolbox_v2.parquet` | 2,198,504,506 | part1:00-27,part2:28-42 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/DeepEyes-Datasets-47k-part1) | `README.md`、`data_0.1.2_visual_toolbox_v2.parquet` part00～part19、`data_thinklite_reasoning_acc.parquet` part00～part32、`data_v0.8_visual_toolbox_v2.parquet` part00～part27 | 4.09 GB |
| [part2](https://github.com/chihyu-wang-tsmc/DeepEyes-Datasets-47k-part2) | `data_v0.8_visual_toolbox_v2.parquet` part28～part42 | 759.9 MB |

## 還原

全部 2 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 2); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/DeepEyes-Datasets-47k-part$i.git; done
mkdir -p DeepEyes-Datasets-47k-full
for i in $(seq 1 2); do cp -r DeepEyes-Datasets-47k-part$i/DeepEyes-Datasets-47k DeepEyes-Datasets-47k-full/; done
cp DeepEyes-Datasets-47k-part1/{MANIFEST.tsv,SHA256SUMS} DeepEyes-Datasets-47k-full/
cd DeepEyes-Datasets-47k-full
for p in $(find DeepEyes-Datasets-47k -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `DeepEyes-Datasets-47k/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./DeepEyes-Datasets-47k")` 讀，或直接讀裡面的檔案。
