# Data guide

통계센터 원자료와 중간·파생 데이터는 공개 권한과 재배포 조건을 고려해 저장소에 포함하지 않습니다. 노트북을 재실행하려면 아래 구조에 맞춰 파일을 별도로 준비해야 합니다.

```text
data/
├── external/
│   ├── employment_activity_registry.xlsx
│   ├── quarterly_regional_industry_summary.xlsx
│   ├── output_index.xlsx
│   ├── ksic11_code_mapping.xlsx
│   ├── labor_productivity_index.xlsx
│   ├── nominal_value_added.xlsx
│   ├── industry_employment.xlsx
│   ├── ksic11_medium_classification.xlsx
│   └── skorea_provinces_geo.json
├── interim/
│   └── merged_panel.csv
└── processed/
    ├── panel_dataset.csv
    └── dii_results.csv
```

## 실행 안내

- `notebooks/`를 작업 디렉터리로 하고 `data/external/`, `data/interim/`, `data/processed/`를 미리 준비합니다.
- 01은 외부 집계 엑셀 및 매핑표, 02는 패널 데이터와 산업명 매핑표, 03은 DII 결과와 지도 경계 JSON을 사용합니다.
- 공개 노트북에는 PCA 기반 최종 산출 흐름이 포함되며, 당시의 별도 ML 가중치 실험 및 여섯 판정 결과 CSV는 포함하지 않습니다.
- 공개본은 결측 대입과 판정 조건을 정리한 버전으로 당시 산출본과 완전히 같지 않을 수 있습니다. 2026년 12월 31일 README에 기록한 결과 규모는 보관된 산출 파일의 집계이며 공개본의 새 실행 결과가 아닙니다.

## 파일 역할

| 파일 | 설명 |
|---|---|
| `employment_activity_registry.xlsx` | 지역·산업별 기업 및 근로자 집계자료 |
| `quarterly_regional_industry_summary.xlsx` | 분기별 지역·산업 요약 집계자료 |
| `output_index.xlsx` | 산업생산 산출량지수 |
| `ksic11_code_mapping.xlsx` | 산업코드 매핑표 |
| `labor_productivity_index.xlsx` | 산업별 노동생산성지수 |
| `nominal_value_added.xlsx` | 산업별 명목 부가가치 |
| `industry_employment.xlsx` | 지역·산업별 취업자 수 |
| `ksic11_medium_classification.xlsx` | KSIC 중분류 코드명 |
| `skorea_provinces_geo.json` | 지역 지도 시각화용 경계 데이터 |

`panel_dataset.csv`와 `dii_results.csv`는 각각 1번과 2번 노트북이 생성하는 파생 데이터입니다.

