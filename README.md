# JNU_DFXISP_ISP — 1장. 일반 조도용 ISP 생성 (NormalISP)

AMD ZCU104(`xczu7ev-ffvc1156-2-e`) 기반 **DFXISP** 튜토리얼의 1장 저장소입니다.  
Vitis Unified IDE 2024.1의 HLS 컴포넌트를 사용해 `NormalISP`를 RTL IP(`ip_catalog`)로 합성·패키징하는 과정을 다룹니다.

## 구성

```text
JNU_DFXISP_ISP/
├── docs/
│   ├── ch1_ISP.pdf             # 1장 튜토리얼 문서 (문서형 PDF)
│   └── ch1_ISP_slides.pdf      # 1장 튜토리얼 슬라이드 (슬라이드형 PDF)
├── NormalISP/
│   ├── NormalISP.hpp           # 일반 조도용 ISP RM 인터페이스 헤더
│   └── NormalISP.cpp           # 일반 조도용 ISP RM HLS C++ 소스
└── hls_workspace/              # 로컬 전용 Vitis Unified IDE 워크스페이스 (.gitignore 제외)
```

## 시작하기

1. 아래 두 가지 형식 중 편한 문서를 선택해 절차를 따라 진행합니다.
   - **문서형(Word 기반) PDF:** [docs/ch1_ISP.pdf](docs/ch1_ISP.pdf)
   - **슬라이드형(PPTX 기반) PDF:** [docs/ch1_ISP_slides.pdf](docs/ch1_ISP_slides.pdf)
2. 터미널에서 아래 명령으로 워크스페이스를 엽니다.

```bash
source /tools/Xilinx/Vitis/2024.1/settings64.sh && vitis -w ./hls_workspace
```

- **대상 파트:** `xczu7ev-ffvc1156-2-e` (ZCU104)
- **목표 클럭:** `4ns` (250 MHz)
- **보드 필요 여부:** 불필요 (Ubuntu PC + Vitis 2024.1로 완료)

## 전체 튜토리얼 저장소

| 구분 | 내용 | 저장소 |
|---|---|---|
| 전체 안내 | 튜토리얼 목차 및 테스트 데이터셋(`Dataset/`) | [JNU_DFXISP_Tutorials](https://github.com/haengmini/JNU_DFXISP_Tutorials) |
| 1장 | Vitis HLS로 Normal ISP 생성 (현재 저장소) | [JNU_DFXISP_ISP](https://github.com/haengmini/JNU_DFXISP_ISP) |
| 2장 | DFX 전환 제어 회로와 부분 재구성 통합 | [JNU_DFXISP_DFX](https://github.com/haengmini/JNU_DFXISP_DFX) |
| 3 · 4장 | Vitis AI 양자화·컴파일, Vivado DPU 통합 및 XSA 생성 | [JNU_DFXISP_AI](https://github.com/haengmini/JNU_DFXISP_AI) |
| 5장 | 통합 XSA로 PetaLinux 이미지 빌드·패키징 | [JNU_DFXISP_Petalinux](https://github.com/haengmini/JNU_DFXISP_Petalinux) |
