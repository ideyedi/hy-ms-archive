# hy-ms-archive

한양대학교 공학대학원(AI/SW) 재학 시기(2021~2022)의 **연구 코드, 수업 실습, 과제, 참고 논문**을 통합·정리한 **공개 아카이브(Public Archive)** 입니다.

## 구조

```mermaid
flowchart LR
    HY["hy-ms-archive"] --> R["research/\n(석사 연구 코드)"]
    HY --> C["courses/\n(강의·실습·과제)"]
    HY --> A["algorithm/\n(알고리즘·코딩 테스트)"]
    HY --> P["papers/\n(AI 가속기 논문 8편 + 목차)"]
```

| 경로 | 포함 내용 |
| :--- | :--- |
| [`research/`](research/) | 석사 연구 코드 (`crawler/`, `data/`, `model/`, `study/`, `test/`, `util/`) |
| [`courses/AIForDataScience/`](courses/AIForDataScience/) | 데이터 사이언스 AI 실습 (`practice2_GCN.ipynb` 등) |
| [`courses/AIIntroduction/`](courses/AIIntroduction/) | 인공지능 개론 |
| [`courses/AIProblemSolve/`](courses/AIProblemSolve/) | AI 문제해결 챕터별 실습·프로젝트 |
| [`courses/AIProgramming/`](courses/AIProgramming/) | AI 프로그래밍 주차별 실습·과제 |
| [`courses/AISystemSWOpt/`](courses/AISystemSWOpt/) | AI System SW 최적화 과제 (`HW1_OpenCL.pdf`, `HW2_TVM.pdf`, `paper_review.docx`, GNN Colab 노트북) |
| [`courses/PythonProgramming/`](courses/PythonProgramming/) | 파이썬 프로그래밍 실습 |
| [`courses/statistic/`](courses/statistic/) | 통계학 과제 및 테스트 *(대소문자 충돌 폴더 통합)* |
| [`courses/hylu-s/`](courses/hylu-s/) | 파이썬 통계처리 특강 자료 |
| [`papers/`](papers/) | AI 하드웨어/가속기 참고 논문 8편 + [READING_LIST.md](papers/READING_LIST.md) |
| [`algorithm/`](algorithm/) | 알고리즘 문제풀이 및 코딩 테스트 코드 (85개 파일, `feature/cupix` 최신 반영) |

## 정제 요약

- **제외된 파일**: 개인/입시 서류(`학업계획서.hwp`, `입학요강.pdf`, `학위 표기.png`, `Hanyang-MS.pdf`, 실명 파일) 및 중복 논문 PDF(`(1).pdf`)
- **개인정보 정리**: 노트북 내 Colab `user` 메타데이터(`displayName`/`userId`/`photoUrl`/학번/실명) 및 실습 코드 내 이메일 주소 마스킹
- 자세한 기준은 [SANITIZATION.md](SANITIZATION.md)를 참고하세요.
