# Sanitization & Organization Notes

- **제외 파일**:
  - 개인/입시 서류: `학업계획서.hwp`, `입학요강.pdf`, `학위 표기.png`, `Hanyang-MS.pdf`
  - 실명 포함 파일: `ha_hwopt_*.pdf`
  - 중복 파일: `isca17-raghu-plasticine(1).pdf` (`isca17-raghu-plasticine.pdf`와 해시 동일)
- **개인정보 정제**:
  - `.ipynb` 셀 메타데이터의 `executionInfo.user`(`displayName`, `userId`, `photoUrl`) 제거 및 `colab.name` 내 학번/실명 제거
  - `courses/PythonProgramming/2nd/if-sytax-*.py` 내 개인 이메일 → `user1@example.com`, `user2@example.com`
- **경로 충돌 해결**:
  - macOS/Windows 파일시스템 호환을 위해 `Statistic/`과 `statistic/`을 `courses/statistic/`으로 통합
  - 원본 `.git` 히스토리는 제외하고 단일 루트 커밋으로 재구성
