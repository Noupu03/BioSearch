# BioSearch

2000년의 낡은 컴퓨터 앞에서, 가상 OS 속 파일과 기계 부품을 조사해 이상을 찾아 제출하는 **1인칭 조사 게임**입니다.

| 구분 | 호서대 게임소프트웨어 학과 게임프로젝트 과목 · 팀 프로젝트 |
|---|---|
| 기간 | 2025.08 ~ 2025.12 |
| 상태 | 과목 결과물로 마무리 |

## 실행 화면

| 검사실 | 파일 탐색기와 문서 |
|---|---|
| ![검사실](docs/screenshots/room.jpg) | ![파일 탐색기](docs/screenshots/explorer.jpg) |
| **부품 확인** | **일일 보고서** |
| ![부품 확인 화면](docs/screenshots/parts.jpg) | ![일일 보고서](docs/screenshots/report.jpg) |

## 기술 스택

Unity 6 (6000.0.43f1) · URP · C# · 커스텀 셰이더 (CRT 후처리, 단계식 화면 드러내기) · RenderTexture · ScriptableObject · TextMeshPro · Git LFS

## 주요 구현

- **가상 OS**: 창 열기·드래그·최소화, 작업 표시줄, 게임 속 시계
- **조사 도구**: 폴더 탐색기와 문서 창, 명령창, 시간에 맞춰 도착하는 메신저, 기계 부품 확인 화면
- **판정과 진행**: 제출한 파일·부품을 날짜별로 채점해 보고서로 알려 주고, 하루를 건너뛸 수 있음
- **연출**: 3D 방 안의 모니터에 OS 화면 표시, 시점 전환, CRT 화면 효과, 효과음, 미니게임

## 진행 상황

위 화면은 2025-12-14 실행 영상에서 뽑았고, 최종 작업은 [`11.26.ssh`](../../tree/11.26.ssh) 브랜치에 있습니다. 일일 채점 보고서, 날짜 건너뛰기, 미니게임은 `main` 에 아직 합쳐지지 않았습니다.

## 자료

[기획 자료](https://drive.google.com/drive/folders/16m7amFwpBteFPtidegcDVgXLZhoP7-ge?usp=drive_link)
