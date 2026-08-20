# 생산계획 MPS·MRP 계산 프로젝트

[English](README.md) | **한국어**

고려대학교 산업경영공학부 `생산계획(IMEN333)` 수업에서 수행한 교육용 프로젝트임. 수요·주문 자료를 바탕으로 완제품 A–C의 주생산일정(MPS)과 ATP를 계산하고, 코드에 정의된 BOM에 따라 품목 A–J의 자재소요계획(MRP)을 전개함.

저장소 루트의 `Final_Code.ipynb`가 현재 실행용 수정본임. 계산 로직과 저장된 출력은 유지하고, 개인 Windows 절대경로만 저장소 상대경로인 `data/`로 변경함.

> 현재 저장소에는 AI 기능이 포함되어 있지 않음. 향후 AX 토이프로젝트에서는 이 코드를 legacy 동작 기준선으로만 사용함. 계산 엔진 후보는 재고수지·ATP 불변식 테스트를 통과한 수정본으로 제한하고, AI는 자연어 예외 주문을 구조화하는 계층에만 적용할 예정임.

## 구현 범위

- `MPS_Batch`: Forecast와 Orders 중 큰 값을 수요로 사용해 MPS, PIB, ATP를 계산함
- `MPS_Chasing`: 기간별 추종생산 계산 기능을 제공함
- `OrderUpdate`: 누적 ATP로 추가 주문을 검토하고 요청 주차 또는 이후 가능한 가장 이른 주차에 배정함
- `mrp_P0`, `mrp_P1`, `mrp_P2`: 부모 품목 수와 사용량에 따라 MRP를 전개함
- 기본 실행에서 A–C MPS와 A–J MRP를 출력함
- A 제품 추가 주문 예시 2건을 실행함

현재 입력의 A–C는 모두 Batch 방식(`Chasing = N`)으로 실행됨. Batch 값이 0이면 해당 품목의 Forecast와 Orders 중 최댓값을 lot size로 사용함.

## 코드에 정의된 계획 관계

```text
D = 2 × A
J = 3 × C
H = 1 × B + 2 × C
E = 2 × B + 1 × D
F = 3 × D + 2 × H
G = 1 × C + 3 × D
I = 2 × H
```

- Lead time: A와 D–J는 1주, B와 C는 2주임
- 기본 입력의 A·B·C 안전재고: 각 30개임
- 계획 기간: 0–12주임

## 실행 방법

Python 3.12.8과 `requirements.txt`의 고정 패키지 버전으로 검증함.

```bash
git clone https://github.com/ryu-rxxt/IMEN333_Project.git
cd IMEN333_Project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab Final_Code.ipynb
```

저장소 루트를 작업 폴더로 지정해 노트북을 실행해야 함. 입력 파일은 모두 `data/` 아래에 있어야 함.

## 저장소 구성

```text
.
├── Final_Code.ipynb
├── data/
│   ├── data_input.xlsx
│   ├── a_input.xlsx
│   ├── b_input.xlsx
│   ├── c_input.xlsx
│   └── mrp_input.xlsx
├── archive/
│   ├── README.md
│   ├── README.ko.md
│   ├── pre_relative_path/
│   │   └── Final_Code_original_public.ipynb
│   └── submission_2023/
│       └── Final_Project_2023_public.zip
├── requirements.txt
├── README.md
└── README.ko.md
```

## 버전 구분

| 구분 | 용도 | 주요 차이 |
|---|---|---|
| 루트 수정본 | 기본 실행 버전 | `Path("data")` 상대경로와 2023 제출 압축파일 외부의 파일 세트를 사용함 |
| 경로 수정 전 공개 보관본 | 경로 수정본과 비교하기 위한 스냅샷 | 계산 코드·출력은 유지하고 개인 절대경로만 마스킹함 |
| 2023 제출본 공개 보관본 | 과거 제출 버전 보존 | A/B/C Batch가 180/30/170이며 추가 주문 예시가 150개인 별도 버전임 |

루트 수정본과 2023 제출본은 계획 조건이 다르므로 서로의 `data_input.xlsx`와 노트북을 섞어 실행하면 안 됨. 세부 출처와 원본 해시는 [`archive/README.ko.md`](archive/README.ko.md)에 기록함.

공개본의 Excel 셀 값은 원본과 동일하게 유지함. 공개에 불필요한 문서 메타데이터를 제거하고, 보관 노트북의 개인 절대경로를 마스킹함. 이번 공개본의 수정하지 않은 원본 파일은 저장소에 포함하지 않고 로컬 `talkdrive.zip`에 보존함.

## 재현 검증

2026년 8월 19일에 루트 수정본의 코드 셀 12개를 저장소 루트에서 순서대로 실행함. 실행 표준출력 25,769자가 노트북에 저장된 출력과 정확히 일치함.

이 검증은 상대경로 변경과 공개용 메타데이터 정리가 legacy 실행 결과를 바꾸지 않았음을 확인한 회귀 검증임. 저장된 결과 자체가 생산계획 정답임을 독립적으로 입증하는 검증은 아님.

## 알려진 한계

- 교육용 입력과 무한능력 전제를 사용함. 실제 반도체 Fab의 설비능력, WIP, 수율, 공정경로, TAT, 원가는 포함하지 않음
- 추가 주문 예시는 A의 MPS만 다시 계산하며, 변경된 주문을 D–J MRP까지 자동 재전개하지 않음
- `data_input.xlsx`의 마지막 품목명 셀은 비어 있으며, 노트북이 행 위치를 기준으로 해당 행을 J에 매핑함
- 노트북의 저장 출력은 legacy 동작 기준선이며, 함수별 정답 검증과 경계조건 테스트는 별도로 필요함

### 현재 확인된 legacy 계산 결함

- `mrp_P1`과 `mrp_P2`는 계획구간 초기에 부족이 생기면 Scheduled Receipts와 Planned Receipts를 함께 기록할 수 있어 재고수지가 맞지 않음. 현재 저장 출력의 F 1주차에도 이 문제가 나타남
- `MPS_Chasing`은 Orders가 Forecast보다 큰 기간에도 MPS를 Forecast만으로 계산해 주문 부족분을 생산하지 못할 수 있음
- `OrderUpdate`는 ATP 일부를 차감한 뒤 반복을 종료하지 않아 같은 추가 주문량을 이후 ATP에서도 중복 차감할 수 있음
- `MPS_Batch`의 첫 ATP 합산 범위는 마지막 기간의 주문을 제외하며, 1주차 Orders가 0인 분기에서는 이후 Orders를 반영하지 않을 수 있음

이 결함은 상대경로 수정 전 원본부터 존재함. 원본 동작과 저장 출력을 보존하기 위해 이번 공개본에서는 계산 로직을 변경하지 않음.

## 기여

팀원별 학번과 역할은 다음과 같음.

| 이름 | 학번 | 역할 |
|---|---:|---|
| 류근호 | 2021170814 | 알고리즘 고안 및 코드 구현 |
| 이효준 | 2021170853 | 발표자료 작성 및 발표 |
