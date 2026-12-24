# TFS-Fruit v2

Image–text dataset of fruits and vegetables labelled by product and origin, for few-shot recognition.
It extends the TFS-Fruit dataset used in

**RAC: Few-shot fruit recognition through CLIP-based ambiguity reduction**, Neural Networks 200 (2026) 108760.
[Paper](https://doi.org/10.1016/j.neunet.2026.108760)

![Samples](assets/samples.jpg)

## Overview

| | |
|---|---|
| Images | 14,330 (JPEG, longest side up to 1024 px) |
| Classes | 74 product–origin pairs: 18 classes in 9 pairs following the paper, plus 56 additional classes |
| Text | one English and one Vietnamese prompt per image (`annotations/prompts.csv`) |
| Splits | train 10,033 / test 4,297 (70/30), plus 1-, 2-, 4-, 8- and 16-shot subsets in 4 folds |

Every image is a real photograph; there are no augmented or synthetic copies. Each class holds at most 500 images, as in the paper.

## The 9 pairs

Each pair contains the same product from two origins (classes A and B). The pairs follow the paper; 3,003 images are available for them so far.

| Pair | Product | Class A | Class B |
|---:|---|---|---|
| 1 | Potato | `dalat_potato` (Da Lat) – 500 | `china_potato` (China) – 243 |
| 2 | Apple | `japan_apple` (Japan) – 378 | `china_apple` (China) – 339 |
| 3 | Grape | `vietnam_grape` (Vietnam) – 253 | `china_grape` (China) – 48 |
| 4 | Watermelon | `longan_watermelon` (Long An) – 194 | `china_watermelon` (China) – *no images yet* |
| 5 | Orange | `hoabinh_orange` (Hoa Binh) – 488 | `china_orange` (China) – 50 |
| 6 | Pomelo | `bentre_pomelo` (Ben Tre) – 119 | `china_pomelo` (China) – *no images yet* |
| 7 | Longan | `hungyen_longan` (Hung Yen) – *no images yet* | `thailand_longan` (Thailand) – *no images yet* |
| 8 | Mango | `dongthap_mango` (Dong Thap) – 207 | `philippines_mango` (Philippines) – 184 |
| 9 | Dragon fruit | `binhthuan_dragon_fruit` (Binh Thuan) – *no images yet* | `china_dragon_fruit` (China) – *no images yet* |

6 of these classes (`china_watermelon`, `china_pomelo`, `hungyen_longan`, `thailand_longan`, `binhthuan_dragon_fruit`, `china_dragon_fruit`) have an empty folder for now; images will be added in a later release.

## Structure

```
TFS-Fruit-v2/
├── images/
│   └── <product>/<class>/<class>_0001.jpg
├── annotations/
│   ├── metadata.csv      # labels, one row per image
│   ├── prompts.csv       # text prompts, one row per image
│   └── classes.csv       # class ids, pair ids and image counts
└── splits/
    ├── train.txt  test.txt
    └── fewshot{1,2,4,8,16}_fold{0,1,2,3}.txt
```

`metadata.csv` columns: `image_path`, `class_id`, `class_name`, `pair_id` (1–9 for the paired classes, 0 for the additional ones), `category`, `origin`, `split`, `width`, `height`.

`prompts.csv` columns: `image_path`, `class_name`, `prompt_en`, `prompt_vi`. For example, for `dalat_potato`:

> A photo of a potato from Da Lat, Vietnam.
>
> Ảnh chụp khoai tây có xuất xứ Đà Lạt.

Each line of a split file is `image_path class_id`. The few-shot files take the first *k* training images of each class from a fixed random order per fold; classes without images are skipped.

## Additional classes

| ID | Class | Product | Images | Train | Test |
|---:|---|---|---:|---:|---:|
| 18 | bentre_amaranth | amaranth | 118 | 83 | 35 |
| 19 | america_apple | apple | 381 | 267 | 114 |
| 20 | netherlands_apple | apple | 98 | 69 | 29 |
| 21 | newzealand_apple | apple | 500 | 350 | 150 |
| 22 | southafrica_apple | apple | 109 | 76 | 33 |
| 23 | vietnam_apple | apple | 49 | 34 | 15 |
| 24 | lamdong_asparagus | asparagus | 217 | 152 | 65 |
| 25 | laocai_banana | banana | 218 | 153 | 65 |
| 26 | binhduong_bok_choy | bok choy | 50 | 35 | 15 |
| 27 | haiduong_cabbage | cabbage | 68 | 48 | 20 |
| 28 | dalat_carrot | carrot | 296 | 207 | 89 |
| 29 | quangngai_chive | chive | 204 | 143 | 61 |
| 30 | sonla_corn | corn | 226 | 158 | 68 |
| 31 | tiengiang_cucumber | cucumber | 203 | 142 | 61 |
| 32 | ninhthuan_eggplant | eggplant | 107 | 75 | 32 |
| 33 | lyson_garlic | garlic | 219 | 153 | 66 |
| 34 | america_grape | grape | 496 | 347 | 149 |
| 35 | japan_grape | grape | 141 | 99 | 42 |
| 36 | korea_grape | grape | 275 | 193 | 82 |
| 37 | southafrica_grape | grape | 147 | 103 | 44 |
| 38 | daklak_green_bean | green bean | 322 | 225 | 97 |
| 39 | hungyen_guava | guava | 246 | 172 | 74 |
| 40 | bentre_jackfruit | jackfruit | 202 | 141 | 61 |
| 41 | tiengiang_lime | lime | 240 | 168 | 72 |
| 42 | travinh_loofah | loofah | 177 | 124 | 53 |
| 43 | hungyen_lychee | lychee | 170 | 119 | 51 |
| 44 | korea_melon | melon | 118 | 83 | 35 |
| 45 | bacgiang_mushroom | mushroom | 62 | 43 | 19 |
| 46 | nghean_muskmelon | muskmelon | 160 | 112 | 48 |
| 47 | cantho_mustard_greens | mustard greens | 101 | 71 | 30 |
| 48 | angiang_okra | okra | 87 | 61 | 26 |
| 49 | america_orange | orange | 322 | 225 | 97 |
| 50 | australia_orange | orange | 41 | 29 | 12 |
| 51 | japan_orange | orange | 187 | 131 | 56 |
| 52 | korea_orange | orange | 50 | 35 | 15 |
| 53 | vietnam_orange | orange | 59 | 41 | 18 |
| 54 | gialai_passion_fruit | passion fruit | 288 | 202 | 86 |
| 55 | langson_peach | peach | 228 | 160 | 68 |
| 56 | china_pear | pear | 110 | 77 | 33 |
| 57 | dalat_persimmon | persimmon | 378 | 265 | 113 |
| 58 | quangninh_pineapple | pineapple | 195 | 137 | 58 |
| 59 | india_pomegranate | pomegranate | 189 | 132 | 57 |
| 60 | hagiang_potato | potato | 23 | 16 | 7 |
| 61 | other_potato | potato | 500 | 350 | 150 |
| 62 | thanhhoa_pumpkin | pumpkin | 191 | 134 | 57 |
| 63 | vinhlong_shallot | shallot | 447 | 313 | 134 |
| 64 | baria_soursop | soursop | 236 | 165 | 71 |
| 65 | china_strawberry | strawberry | 138 | 97 | 41 |
| 66 | dalat_strawberry | strawberry | 500 | 350 | 150 |
| 67 | korea_strawberry | strawberry | 209 | 146 | 63 |
| 68 | mocchau_strawberry | strawberry | 199 | 139 | 60 |
| 69 | vinhlong_sweet_potato | sweet potato | 173 | 121 | 52 |
| 70 | tayninh_tamarind | tamarind | 219 | 153 | 66 |
| 71 | laocai_tangerine | tangerine | 110 | 77 | 33 |
| 72 | dalat_tomato | tomato | 222 | 155 | 67 |
| 73 | hanoi_water_spinach | water spinach | 106 | 74 | 32 |

## Usage

```python
import pandas as pd
from PIL import Image

df = pd.read_csv("annotations/metadata.csv").merge(
    pd.read_csv("annotations/prompts.csv"), on=["image_path", "class_name"])
pairs = df[df.pair_id > 0]
row = pairs[pairs.split == "train"].iloc[0]
image, text, label = Image.open(row.image_path), row.prompt_en, row.class_id
```

## Notes

- Images were taken with mobile phones or collected from public web pages. Exact duplicates were removed, mislabelled images were removed after manual review, and near-identical images were kept in the same split.
- The splits and image counts were created for this release and differ from those used in the paper, so results are not directly comparable.
- Prompts are generated from the class labels with a fixed template.
- Camera metadata, including location, has been removed from all images.

## Terms of use

The dataset is provided for non-commercial research only. Copyright in third-party images remains with their owners. To request the removal of an image, please open an issue.

## Citation

```bibtex
@article{trananh2026rac,
  title   = {RAC: Few-shot fruit recognition through CLIP-based ambiguity reduction},
  author  = {Tran-Anh, Dat and Vu Ba, Thang and Dao, Ngan Hoang and Bui Quoc, Bao and Vu Hoai, Nam and Ngo Quoc, Tao and Nguyen Huu, Quynh},
  journal = {Neural Networks},
  volume  = {200},
  pages   = {108760},
  year    = {2026},
  doi     = {10.1016/j.neunet.2026.108760}
}
```
