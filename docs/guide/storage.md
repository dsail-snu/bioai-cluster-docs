# 스토리지

| 경로 | 용도 |
|---|---|
| `/home/<아이디>` | 내 코드와 설정, 결과 |
| `/data` | 큰 데이터셋과 체크포인트 |

두 공간 모두 모든 노드에서 같은 경로로 보이는 공유 파일시스템입니다.

- 작은 파일 수백만 개보다 묶음 포맷(tar, WebDataset, HDF5, Arrow 등)을 써 주세요. 파일 서버의 모든 사용자를 느리게 하지 않습니다.

<!-- BEGIN GENERATED: quota:section -->
사람마다 정해진 스토리지 한도는 없습니다. 사용량은 `usage storage`로 보실 수 있습니다.
<!-- END GENERATED: quota:section -->
