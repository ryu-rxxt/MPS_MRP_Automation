# 생산계획 MPS·MRP 계산 프로젝트

고려대학교 산업경영공학과 `생산계획(IMEN333)` 수업에서 작성한 교육용 프로젝트입니다. 수요·주문 자료로 완제품 A~C의 주생산일정(MPS)과 ATP를 계산하고, 코드에 정의된 BOM을 따라 품목 A~J의 자재소요계획(MRP)을 전개합니다.

저장소 루트의 `Final_Code.ipynb`가 현재 실행할 수정본입니다. 계산 로직과 저장된 출력은 유지하고, 개인 Windows 절대경로만 저장소 상대경로인 `data/`로 변경했습니다.

> 이 저장소에는 아직 AI 기능이 없습니다. 향후 AX 토이프로젝트에서는 이 코드를 legacy 동작 기준선으로 사용합니다. 아래 계산 결함을 수정하고 재고수지·ATP 불변식 테스트를 통과한 버전만 계산 엔진 후보로 삼으며, AI는 자연어 예외 주문을 구조화하는 계층에 한정해 추가할 예정입니다.

## 구현 범위

- `MPS_Batch`: Forecast와 Orders 중 큰 값을 수요로 사용해 MPS, PIB, ATP 계산
- `MPS_Chasing`: 기간별 추종생산 계산 함수 제공
- `OrderUpdate`: 누적 ATP로 추가 주문을 검토하고 요청 주차 또는 이후 가능한 주차에 배정
- `mrp_P0`, `mrp_P1`, `mrp_P2`: 부모 품목 수와 사용량에 따라 MRP 전개
- 기본 실행에서 A~C MPS와 A~J MRP 출력
- A 제품 추가 주문 예시 2건 실행

현재 입력의 A~C는 모두 Batch 방식(`Chasing = N`)으로 실행됩니다. Batch 값이 0이면 코드가 해당 품목의 Forecast와 Orders 중 최댓값을 lot size로 사용합니다.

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

- Lead time: A는 1주, B·C는 2주, D~J는 1주
- 기본 입력의 A·B·C 안전재고: 각 30
- 계산 기간: 0~12주

## 실행 방법

Python 3.12.8에서 아래 고정 버전으로 검증했습니다.

```bash
git clone https://github.com/ryu-rxxt/IMEN333_Project.git
cd IMEN333_Project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab Final_Code.ipynb
```

노트북은 현재 작업 폴더를 저장소 루트로 두고 실행해야 합니다. 입력 파일은 `data/` 아래에 있어야 합니다.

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
│   ├── pre_relative_path/
│   │   └── Final_Code_original_public.ipynb
│   └── submission_2023/
│       └── Final_Project_2023_public.zip
├── requirements.txt
└── README.md
```

## 버전 구분

| 구분 | 용도 | 주요 차이 |
|---|---|---|
| 루트 수정본 | 기본 실행 버전 | `Path("data")` 상대경로 사용, talkdrive 외부 파일 세트 사용 |
| 경로 수정 전 공개 보관본 | 코드 변경 이력 확인 | 계산 코드·출력은 유지하고 개인 절대경로만 마스킹 |
| 2023 제출본 공개 보관본 | 과거 제출 버전 보존 | A/B/C Batch가 180/30/170, 추가 주문 예시가 150개인 별도 버전 |

루트 수정본과 2023 제출본은 계산 조건이 다르므로 서로의 `data_input.xlsx`와 노트북을 섞어 실행하면 안 됩니다. 세부 출처와 원본 해시는 `archive/README.md`에 기록했습니다.

공개본의 Excel 입력값은 원본과 동일하게 유지했습니다. 공개 저장소에 불필요한 작성자·수정자·SharePoint 경로 메타데이터는 제거했고, 보관 노트북의 개인 절대경로는 마스킹했습니다. 수정하지 않은 원본 파일은 로컬 `talkdrive.zip`에만 남겨 두었습니다.

## 재현 검증

2026-08-19에 루트 수정본의 코드 셀 12개를 저장소 루트에서 순서대로 실행했습니다. 실행 표준출력 25,769자가 노트북에 저장된 출력과 정확히 일치했습니다.

이 검증은 상대경로 변경과 공개용 메타데이터 정리가 기존 실행 결과를 바꾸지 않았다는 회귀 확인입니다. 저장된 결과 자체가 생산계획 정답임을 독립적으로 증명하는 검증은 아닙니다.

## 알려진 한계

- 교육용 입력과 무한능력 전제를 사용합니다. 실제 반도체 Fab의 설비능력, WIP, 수율, 공정경로, TAT, 원가는 포함하지 않습니다.
- 추가 주문 예시는 A의 MPS만 다시 계산하며, 변경된 주문을 D~J MRP까지 자동 재전개하지 않습니다.
- `data_input.xlsx`의 마지막 품목명 셀은 비어 있고, 노트북이 행 위치를 기준으로 해당 행을 J에 매핑합니다.
- 노트북의 저장 출력은 legacy 동작의 기준선이며, 함수별 정답 검증과 경계조건 테스트는 별도로 필요합니다.

### 현재 확인된 legacy 계산 결함

- `mrp_P1`과 `mrp_P2`는 계획구간 초기에 부족이 생기면 Scheduled Receipts와 Planned Receipts를 함께 기록할 수 있어 재고수지가 맞지 않습니다. 현재 저장 출력의 F 1주차에도 이 문제가 나타납니다.
- `MPS_Chasing`은 Orders가 Forecast보다 큰 기간에도 MPS를 Forecast만으로 계산해 주문 부족분을 생산하지 못할 수 있습니다.
- `OrderUpdate`는 ATP 일부를 차감한 뒤 반복을 종료하지 않아 같은 추가 주문량을 이후 ATP에서도 중복 차감할 수 있습니다.
- `MPS_Batch`의 첫 ATP 합산 범위는 마지막 기간의 주문을 제외하며, 1주차 주문이 0인 분기에서는 이후 주문을 반영하지 않습니다.

이 결함은 상대경로 수정 전 원본부터 존재하며, 원본 동작과 저장 출력을 보존하기 위해 이번 공개본에서는 계산 로직을 바꾸지 않았습니다.

## 기여

기존 저장소 README에 기재된 분담 기준입니다.

| 이름 | 역할 |
|---|---|
| 류근호 | 알고리즘 고안 및 코드 구현 |
| 이효준 | 발표자료 작성 및 발표 |
