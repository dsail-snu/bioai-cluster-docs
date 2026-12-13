---
date: 2026-12-14
slug: maintenance
categories: [maintenance]
pin_until: 2026-12-16
---

# <!-- BEGIN GENERATED: date:maintenance -->2026-12-14<!-- END GENERATED: date:maintenance --> 클러스터 점검 안내

- **<!-- BEGIN GENERATED: window:maintenance -->2026-12-14(월) 05:10부터 2026-12-16(수) 00:00까지<!-- END GENERATED: window:maintenance -->**: 클러스터 전체 점검
  - 운영체제, Slurm, 스토리지 클라이언트 업그레이드와 모든 노드 재부팅
  - 잡 제출: 가능. 제출한 잡은 점검이 끝난 뒤 시작
  - 실행 중이던 잡: 점검 시작 때 취소
  - 점검 종료: 관리자가 작업을 마치는 대로. 위 일정과 다를 수 있음

<!-- more -->

점검하는 동안 모든 노드가 Slurm 점검 예약에 묶입니다. 파티션은 열려 있어 잡을 제출하실 수 있고, 제출한 잡은 대기열에서 기다리다가 점검이 끝나면 순서대로 시작합니다.
지금 대기열은 `sq`로, 점검 예약은 `scontrol show reservation`으로 보실 수 있습니다.

## 점검 뒤 달라지는 점

- GPU 파티션은 정해진 GPU 수로만 잡을 받습니다. 파티션별 수는 [첫 잡 제출하기](../../start/first-job.md#gpu)에 있습니다.
- GPU 노드에서 GPU 없이 CPU만 쓰는 잡도 실행할 수 있습니다.
- 로그인 노드에서 한 사람이 쓸 수 있는 CPU와 메모리가 늘었습니다([사용 규정](../../policy/rules.md#login)).
