<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="Pattern Cut">
</p>
<h1 align="center">Pattern Cut</h1>
<p align="center">by <strong>MiAl</strong> · <a href="README.md">English</a> · <strong>한국어</strong> · <a href="CHANGELOG.md">버전별 개발 기록</a></p>
<p align="center">OrcaSlicer에서 눕히거나 세워 둔 판재에 패턴을 타공합니다. 원본 모델은 그대로 유지됩니다.</p>
<p align="center">
  <img src="https://img.shields.io/badge/version-v0.7.0%20Beta-137B69" alt="v0.7.0 Beta">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-24282D" alt="AGPL-3.0-only"></a>
</p>
<p align="center">
  <a href="https://cloud.orcaslicer.com/p/5cc8733eae96"><img src="https://img.shields.io/badge/Orca%20Cloud%EC%97%90%EC%84%9C%20%EA%B5%AC%EB%8F%85%ED%95%98%EA%B8%B0-137B69?style=for-the-badge" alt="Orca Cloud에서 구독하기"></a>
  <a href="https://github.com/MiAl0000/Pattern-Cut/issues/new"><img src="https://img.shields.io/badge/%EC%98%A4%EB%A5%98%20%EC%A0%9C%EB%B3%B4-343B42?style=for-the-badge" alt="오류 제보"></a>
</p>

## 주요 기능

| 작업 | 설정 방법 |
| --- | --- |
| 패턴 반복 | 기본 패턴을 고르거나 이미지를 불러온 뒤 타일 크기와 회전 각도를 정합니다. |
| 테두리 남기기 | 외곽 여백을 설정하거나 타공할 부분만 선택합니다. |
| 뒷면 남기기 | 시작 면을 직접 선택하고 타공 깊이를 지정합니다. |
| 여러 판재에 적용 | 전체 영역에는 하나의 패턴을 공유할 수 있습니다. 모델별로 다르게 적용하려면 패턴을 각각 추가합니다. |

**권장 환경** · Python 플러그인을 지원하는 OrcaSlicer 2.5.2를 권장합니다. 실행에는 Python 3.12 이상과 NumPy 1.26 이상이 필요합니다.

## 설치와 업데이트

기존 사용자는 먼저 설정을 JSON으로 내보내세요. 로컬 설치에서 구독으로 전환할 때는 기존 플러그인을 비활성화해 중복 실행을 방지하세요.

### Orca Cloud 구독 설치 (Windows 권장)

1. [Orca Cloud에서 Pattern Cut 열기](https://cloud.orcaslicer.com/p/5cc8733eae96)를 눌러 로그인한 뒤 **Subscribe**를 선택하세요.
2. OrcaSlicer에서 같은 계정으로 로그인하고 **File → Plugins**를 여세요.
3. 목록에 Pattern Cut이 없으면 **Refresh**를 누르세요. Pattern Cut 옆의 **Activate**를 체크하세요.

### 수동 설치

1. [v0.7.0 베타 ZIP 다운로드](https://github.com/MiAl0000/Pattern-Cut/archive/431743c833e444422d28b71c13d57732a0ab72b0.zip) 후 압축을 풀고 내부 폴더를 여세요.
2. OrcaSlicer에서 **File → Plugins**를 열고 **Browse plugins** 옆 화살표를 눌러 **Install local plugin**을 선택하세요.
3. 파일명을 바꾸지 않고 `pattern_cut.py`만 선택한 뒤 **Activate**를 체크하세요.
4. 설정창에서 v0.7.0을 확인하세요. 설정 형식은 v0.6.5.2와 동일합니다(스키마 5).

## 빠른 사용법

1. 모델마다 서로 다른 이름을 지정하고 01에서 대상을 선택하세요. 한 패턴에 대상을 여러 개 지정하면 전체 영역에만 적용됩니다.
2. 02에서 타공 방향을 확인하세요. 깊이를 지정하려면 면을 직접 선택하세요. 기본 자동 방향은 모델별로 계산합니다.
3. 영역과 외곽 여백을 확인하고 패턴과 타일 크기를 설정하세요. 배치 미리보기의 한 칸은 타일 한 장입니다.
4. 설정을 저장한 뒤 다시 슬라이싱하세요. 원본 모델은 그대로 유지됩니다. 슬라이싱 미리보기에서 관통, 남은 두께, 연결 상태를 확인하세요.

## 사용 범위와 주의 사항

- 여러 모델에 서로 다른 패턴을 넣으려면 패턴을 각각 추가하세요. 같은 면에 여러 패턴을 적용할 때는 모두 부분 영역을 선택하세요.
- 한 모델의 복제 인스턴스가 여러 개라면 각각 독립된 객체로 분리하고 이름을 다르게 지정하세요.
- 이형 모델은 투영 외곽을 사용합니다. 곡면을 따라 감싸는 타공은 지원하지 않습니다.
- 배치 미리보기는 타일 수와 위치를 보여 줍니다. 실제 구멍 수, 층간 연결, 최소 폭, 지정 깊이는 출력 전 슬라이싱 미리보기에서 확인하세요.

## 치수 표시

- **모델 연동** — 선택한 모델의 타공 방향에 맞는 치수입니다. 모델 크기를 변경했다면 설정창을 다시 여세요.
- **수동 치수 · 예시** — 자동 연동을 끄고 지정한 미리보기 크기입니다. 실제 모델 크기는 바뀌지 않습니다.
- **연동 불가 · 예시** — 모델 치수를 읽지 못했거나 미리보기 입력 범위를 벗어났습니다. 수동 치수와 모델 크기를 대조하세요.
- **방향 미확정** — 가장 짧은 변이 둘 이상입니다. 02에서 시작 면을 직접 고르세요.

## 검증 범위

- **권장 버전** — OrcaSlicer 2.5.2
- **Windows 11 실사용 검증** — 설치, 슬라이싱, 실제 출력까지 완료했습니다.
- 이후 버전과의 호환성은 아직 확인하지 않았습니다.

## v0.7.0 변경 사항

- 다중 모델에 부분 타공, 제외 영역, 형상 타공 또는 여러 영역의 배열이 지정된 설정 파일은 적용하지 않습니다. 기존 편집 내용은 유지됩니다.
- 미리보기 치수, 단일 모델로 돌아갈 때 복원하는 영역과 사용자 이미지의 흑백 임계값을 불러오기 전에 검사합니다.
- 패턴을 추가한 뒤 미리보기 안내를 누르면 타공 대상을 선택할 수 있습니다. 모델을 지정하기 전에는 예시 판재를 표시하지 않습니다.
- v0.6.5.2와 같은 타공 계산과 기본 패턴을 사용합니다.

## 오류 제보와 기여

[GitHub Issues](https://github.com/MiAl0000/Pattern-Cut/issues)에 운영체제, OrcaSlicer 버전, 재현 순서와 예상·실제 결과를 남겨 주세요. 가능하면 공개 가능한 예제와 슬라이싱 화면을 첨부하세요. 코드 개선은 변경 이유와 확인 방법을 적어 Pull Request로 제안해 주세요.

## 라이선스와 명칭

© 2026 MiAl · [AGPL-3.0-only](LICENSE). 소프트웨어는 보증 없이 제공됩니다. 수정본을 배포할 때는 변경 사실과 날짜를 표시하고 원본과 구분해 주세요. MiAl이나 Pattern Cut의 이름과 아이콘을 사용해 공식 배포 또는 승인을 받은 것처럼 표시하지 마세요.
