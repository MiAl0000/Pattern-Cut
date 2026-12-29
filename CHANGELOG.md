# Pattern Cut · Changelog / 버전별 개발 기록

[English guide](README.md) · [한국어 설명서](README_KO.md)

## v0.7.0 Beta

[Public beta source / 공개 베타 소스](https://github.com/MiAl0000/Pattern-Cut/tree/431743c833e444422d28b71c13d57732a0ab72b0)

| Area | English | 한국어 |
| --- | --- | --- |
| Import | Reject incompatible multi-object presets before a partial cut can become a full-panel cut. Keep current edits intact. | 여러 모델에 적용할 수 없는 부분·제외·형상·배열 설정을 불러오면 전체 판재가 타공되지 않도록 적용을 중단하고 기존 편집 내용을 유지합니다. |
| Validation | Check preview dimensions, saved single-object regions and image thresholds before import. | 미리보기 치수, 단일 모델로 복귀할 때 복원할 영역, 이미지 임계값을 불러오기 전에 검사합니다. |
| Preview | Select a target from the preview prompt. The layout stays empty until a model is selected. | 미리보기 안내를 누르면 대상 선택으로 이동합니다. 모델을 선택하기 전에는 예시 판재를 표시하지 않습니다. |
| Compatibility | Retain the v0.6.5.2 cutting engine, built-in patterns and settings format (schema 5). | v0.6.5.2의 타공 연산과 기본 패턴, 설정 형식(스키마 5)을 유지했습니다. |

**Verification** · Installation, slicing and physical printing were tested on Windows 11. OrcaSlicer 2.5.2 is recommended.

**검증 환경** · Windows 11에서 설치, 슬라이싱, 실제 출력까지 확인했습니다. 권장 버전은 OrcaSlicer 2.5.2입니다.

## Development milestones / 주요 개발 이력

These entries summarize archived development builds. Some patches are grouped by feature.

이전 개발본의 주요 변경 사항을 기능별로 묶었습니다. 아래 버전은 내부 개발 기록입니다.

| Version | English | 한국어 |
| --- | --- | --- |
| 0.6.5.2 | Added target selection guidance, missing-target checks on save and dimension source labels. | 대상 선택 안내와 저장 시 누락 검사를 추가하고 미리보기 치수의 출처를 표시했습니다. |
| 0.6.5.1 | Cleared the preview when no object is selected and reset zoom and pan on model changes. | 대상이 없으면 배치를 숨기고 모델을 바꾸면 확대율과 화면 위치를 초기화했습니다. |
| 0.6.5 | Reused image conversions across models and checked presets before replacing edits. | 모델 간 이미지 변환 결과를 재사용하고 프리셋 적용 전 입력값을 검사했습니다. |
| 0.6.4 – 0.6.4.1 | Flagged zero margins and potential loose fragments. Simplified slicing checks. | 여백이 0인 방향과 조각 분리 위험을 안내하고 슬라이싱 검사를 간소화했습니다. |
| 0.6.3.6 – 0.6.3.9 | Reduced repeated image calculations across layers, estimated workload and refined circular outlines. | 이미지의 층별 반복 연산을 줄이고 예상 부하 안내와 원형 윤곽 정밀도를 개선했습니다. |
| 0.6.3 – 0.6.3.5 | Refined image contours, layout previews, brick patterns, automatic orientation and margins. | 이미지 윤곽 보정, 배치 미리보기, 영롱쌓기, 판재 자동 방향과 여백을 개선했습니다. |
| 0.6.2 | Added nozzle-based printability checks. | 노즐 지름을 기준으로 출력 적합성을 확인하는 기능을 추가했습니다. |
| 0.6.1 | Improved rounding at cut boundaries, depth limits and right-angle rotations. | 타공 경계와 깊이 제한의 반올림 오차를 줄이고 직각 회전 정밀도를 높였습니다. |
| 0.6.0 | Reused identical cutters across layers and added cancellation checks during slicing. | 인접 레이어에서 동일한 타공 형상을 재사용하고 작업 중 취소 여부를 확인하도록 했습니다. |
| 0.5.9.7 – 0.5.9.9 | Added shared full-panel patterns, named presets, region management and array overlap warnings. | 다중 모델 전체 타공, 이름별 프리셋, 영역 관리와 배열 중첩 경고를 추가했습니다. |
| 0.5.9 – 0.5.9.6 | Refined pattern edges, custom image curves and per-edge margins. Optimized dense layouts. | 패턴 경계, 사용자 이미지 곡선과 방향별 여백 설정을 개선하고 고밀도 타공을 최적화했습니다. |
| 0.5.8 – 0.5.8.3 | Introduced shape cuts and pre-print checks. | 형상 타공과 출력 품질 사전 검사를 도입했습니다. |
| 0.5.7 – 0.5.7.4 | Simplified direction and depth controls and expanded architectural presets. | 타공 방향과 깊이 설정을 간소화하고 건축 패턴을 확장했습니다. |
| 0.5.3 – 0.5.6.1 | Added rotated and excluded regions, repeated arrays and 2D editing tools. | 영역 회전, 제외 영역, 반복 배열과 2D 편집 도구를 추가했습니다. |
| 0.5.0 – 0.5.2 | Added rectangular and circular regions, linked dimensions and projected outlines for irregular panels. | 사각형·원형 부분 타공, 모델 치수 연동, 이형 판재의 투영 외곽 처리를 도입했습니다. |
| 0.4.x | Introduced entry-face selection and limited-depth cuts. Improved settings recovery and edge handling. | 시작 면 선택과 깊이 지정을 도입하고 설정 복원과 외곽 타공을 개선했습니다. |
| 0.3.0 – 0.3.1 | Added per-object patterns and improved target selection. | 모델별 패턴 관리와 타공 대상 선택 기능을 개선했습니다. |
| 0.2.7 – 0.2.8 | Prevented clipped brick openings at top and bottom margins and adjusted row spacing without resizing holes. | 영롱쌓기 개구부의 상하 잘림을 방지하고 구멍 크기를 유지하면서 줄 간격을 자동 조정했습니다. |

## Experiments / 실험 이력

These experiments are outside the v0.7.0 Beta feature set. The version number 0.6.0 was used twice during development.

아래 기능은 v0.7.0 베타에 포함되지 않았습니다. 개발 중 0.6.0이라는 번호를 두 번 사용했습니다.

- **0.6.0 – 0.6.0.1** · The early 3D viewer explored face selection. The later 0.6.0 in the table continued panel cutting from 0.5.9.9.
  - 초기 3D 뷰어에서 면 선택을 실험했습니다. 위 표의 0.6.0은 0.5.9.9를 기반으로 판재 타공을 최적화한 별도 개발본입니다.
- **0.5.10 – 0.5.11.1** · Explored recessed backgrounds and raised side details. Panel development resumed from 0.5.9.3.
  - 배경을 파내는 방식과 측면 양각을 시험했습니다. 이후 판재 타공 개발은 0.5.9.3에서 이어갔습니다.
