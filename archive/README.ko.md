# 공개 보관본 안내

[English](README.md) | **한국어**

이 폴더는 기본 실행 버전과 과거 파일을 혼동하지 않도록 분리한 공개용 보관본임.

## 파일 구분

- `pre_relative_path/Final_Code_original_public.ipynb`: 2023 제출 압축파일 외부에 있던 노트북의 경로 수정 전 코드와 저장 출력을 보존한 사본임. 공개를 위해 개인 Windows 경로만 `[REDACTED]`로 변경함. 같은 시점의 입력값은 저장소 루트 `data/`와 동일함
- `submission_2023/Final_Project_2023_public.zip`: 원래 `Final Project.zip` 안에 있던 2023 제출본의 공개용 사본임. 노트북의 개인 경로와 Excel 문서 메타데이터만 정리함

이번 공개본의 원본 바이너리는 저장소에 포함하지 않고 로컬 `talkdrive.zip`에 보존함. 아래 SHA-256은 공개용 정리 전 원본을 식별하기 위한 값임.

## 공개용 정리 전 원본 SHA-256

### 2023 제출 압축파일 외부의 파일 세트

| 파일 | SHA-256 |
|---|---|
| `Final Code.ipynb` | `f2837bbc182741f0303acf0c45a684a61e221a7509d5cf126be813154b2d375f` |
| `data_input.xlsx` | `87872929158ba3c9f97d61a5048aea5a373e33ef8185f47400841315a6d9dc4b` |
| `a_input.xlsx` | `f9ed3f70cb0033fd753324e60632f2d4e878ae3509170788c337dc49031ecb92` |
| `b_input.xlsx` | `8dc2ae6ed7536a318e346129fd97866cd1b2e2d4916beacbc14b5696bfb6f268` |
| `c_input.xlsx` | `61128748449abcf6debbfc487674efd4fe4c3a9bb9c80f32184372b783c0b97f` |
| `mrp_input.xlsx` | `1a3ca859725b41674855e07fdceefc8cdc2da4ad0fa09d2698bb1990eb497f87` |

### 2023 제출 파일 세트

| 파일 | SHA-256 |
|---|---|
| `Final Code.ipynb` | `1cfd2c2d13b9edb1240126e8e30fc4bea4ac6cb0462596d82863119b5347b625` |
| `data_input.xlsx` | `dc7773ec9ac974ffa69f1585bd8a393f70582f14da889e03a2f8462252d432b5` |
| `a_input.xlsx` | `f9ed3f70cb0033fd753324e60632f2d4e878ae3509170788c337dc49031ecb92` |
| `b_input.xlsx` | `8dc2ae6ed7536a318e346129fd97866cd1b2e2d4916beacbc14b5696bfb6f268` |
| `c_input.xlsx` | `61128748449abcf6debbfc487674efd4fe4c3a9bb9c80f32184372b783c0b97f` |
| `mrp_input.xlsx` | `1a3ca859725b41674855e07fdceefc8cdc2da4ad0fa09d2698bb1990eb497f87` |

## 확인된 버전 차이

- 외부 파일 세트의 A/B/C Batch: `0/0/0`
- 2023 제출본의 A/B/C Batch: `180/30/170`
- 외부 노트북의 첫 추가 주문 예시: A, 2주차, 100개
- 2023 제출 노트북의 첫 추가 주문 예시: A, 2주차, 150개
- 외부 노트북의 추가 주문 재계산: lot size 인자 `0`
- 2023 제출 노트북의 추가 주문 재계산: `info["Batch"]["A"]`
