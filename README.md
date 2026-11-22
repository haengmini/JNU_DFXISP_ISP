# JNU_DFXISP_ISP — 1장. 일반 조도용 ISP 생성 (NormalISP)

AMD ZCU104(`xczu7ev-ffvc1156-2-e`) 기반 **DFXISP** 튜토리얼의 1장 저장소입니다.  
Vitis Unified IDE 2024.1의 HLS 컴포넌트를 사용해 `NormalISP`를 RTL IP(`ip_catalog`)로 합성·패키징하는 과정을 다룹니다.

## 구성

```text
JNU_DFXISP_ISP/
├── docs/
│   └── ch1_ISP.pdf             # 1장 튜토리얼 문서 (PDF)
├── NormalISP/
│   ├── NormalISP.hpp           # 일반 조도용 ISP RM 인터페이스 헤더
│   └── NormalISP.cpp           # 일반 조도용 ISP RM HLS C++ 소스
└── hls_workspace/              # 로컬 전용 Vitis Unified IDE 워크스페이스 (.gitignore 제외)
```

## 시작하기

1. [docs/ch1_ISP.pdf](docs/ch1_ISP.pdf)를 열고 절차를 따라 진행합니다.
2. 터미널에서 아래 명령으로 워크스페이스를 엽니다.

```bash
source /tools/Xilinx/Vitis/2024.1/settings64.sh && vitis -w ./hls_workspace
```

- **대상 파트:** `xczu7ev-ffvc1156-2-e` (ZCU104)
- **목표 클럭:** `4ns` (250 MHz)
- **보드 필요 여부:** 불필요 (Ubuntu PC + Vitis 2024.1로 완료)
