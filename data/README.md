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

