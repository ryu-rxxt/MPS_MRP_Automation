# Public Archive Guide

**English** | [한국어](README.ko.md)

This directory separates public archive copies from the default runnable version to prevent files from different versions from being mixed.

## File Guide

- `pre_relative_path/Final_Code_original_public.ipynb`: preserves the code and stored output of the notebook kept outside the 2023 submission archive before its paths were changed. Only the personal Windows path was replaced with `[REDACTED]` for public release. The inputs from the same version are stored in the root-level `data/` directory.
- `submission_2023/Final_Project_2023_public.zip`: public copy of the 2023 submission originally stored as `Final Project.zip`. Only personal notebook paths and Excel document metadata were cleaned.

The unmodified original binaries used for this release are not included in this repository and are retained in the local `talkdrive.zip` archive. The SHA-256 values below identify those original files before public cleanup.

## Original SHA-256 Values Before Public Cleanup

### File set outside the 2023 submission archive

| File | SHA-256 |
|---|---|
| `Final Code.ipynb` | `f2837bbc182741f0303acf0c45a684a61e221a7509d5cf126be813154b2d375f` |
| `data_input.xlsx` | `87872929158ba3c9f97d61a5048aea5a373e33ef8185f47400841315a6d9dc4b` |
| `a_input.xlsx` | `f9ed3f70cb0033fd753324e60632f2d4e878ae3509170788c337dc49031ecb92` |
| `b_input.xlsx` | `8dc2ae6ed7536a318e346129fd97866cd1b2e2d4916beacbc14b5696bfb6f268` |
| `c_input.xlsx` | `61128748449abcf6debbfc487674efd4fe4c3a9bb9c80f32184372b783c0b97f` |
| `mrp_input.xlsx` | `1a3ca859725b41674855e07fdceefc8cdc2da4ad0fa09d2698bb1990eb497f87` |

### 2023 submission file set

| File | SHA-256 |
|---|---|
| `Final Code.ipynb` | `1cfd2c2d13b9edb1240126e8e30fc4bea4ac6cb0462596d82863119b5347b625` |
| `data_input.xlsx` | `dc7773ec9ac974ffa69f1585bd8a393f70582f14da889e03a2f8462252d432b5` |
| `a_input.xlsx` | `f9ed3f70cb0033fd753324e60632f2d4e878ae3509170788c337dc49031ecb92` |
| `b_input.xlsx` | `8dc2ae6ed7536a318e346129fd97866cd1b2e2d4916beacbc14b5696bfb6f268` |
| `c_input.xlsx` | `61128748449abcf6debbfc487674efd4fe4c3a9bb9c80f32184372b783c0b97f` |
| `mrp_input.xlsx` | `1a3ca859725b41674855e07fdceefc8cdc2da4ad0fa09d2698bb1990eb497f87` |

## Confirmed Version Differences

- A/B/C Batch values in the external file set: `0/0/0`
- A/B/C Batch values in the 2023 submission: `180/30/170`
- First additional-order example in the external notebook: product A, week 2, 100 units
- First additional-order example in the 2023 submission notebook: product A, week 2, 150 units
- Additional-order recalculation in the external notebook: lot-size argument `0`
- Additional-order recalculation in the 2023 submission notebook: `info["Batch"]["A"]`
