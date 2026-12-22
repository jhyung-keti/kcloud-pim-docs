# PIM 실행 경로의 관측 가능성 인터페이스 조사

| 항목 | 내용 |
|---|---|
| 조사 기준일 | 2026-10-13 |
| 대상 | CUDA, oneAPI Level Zero, OpenCL, HSA, IREE HAL, UPMEM SDK, SK hynix GDDR6-AiM, Samsung HBM-PIM |

## 1. 목적과 범위

PIM 실행 경로의 관측 가능성 인터페이스는 성능 프로파일링, 디버깅 지원, 디바이스 특성 확인, 자원 상태 확인 기능을 제공하며, 각 기능의 지원 범위는 기존 플랫폼이 같은 기능을 제공하는 방식을 기준으로 정한다.

기존 플랫폼의 관측 기능은 네 영역으로 나뉘며(표 1), 각 기능은 제공 위치, 활성화 방법, 적용 단위와 활성화했을 때 달라지는 실행 동작으로 서로 구별된다.

표 1. 관측 기능의 영역

| 영역 | 내용 |
|---|---|
| (a) 성능 프로파일링 | 커맨드의 시작·종료 시점, 하드웨어 카운터 값 |
| (b) 디버깅 지원 | 오류의 종류와 원인, 실행을 정지하고 디바이스 상태를 읽는 기능 |
| (c) 디바이스 특성 | 디바이스가 지원하는 기능과 한계(실행 중 변하지 않는 값) |
| (d) 자원 상태 | 현재 자원 사용 현황(실행 중 변하는 값) |

## 2. 용어

표 2. 용어와 뜻

| 용어 | 뜻 |
|---|---|
| core API | 플랫폼이 응용 프로그램에 기본으로 제공하는 런타임·드라이버 API |
| tool API | 프로파일러, 디버거 같은 도구를 위해 core API와 별도로 제공하는 API |
| management library | 디바이스 상태 모니터링과 관리를 위해 별도로 제공하는 라이브러리 |
| 선택적 확장 | 구현이 지원하지 않아도 규격 적합성을 잃지 않는 확장 기능 |
| capability | 디바이스가 지원하는 선택 기능을 나타내는 값으로, 조회로 확인한다 |
| timebase | 타임스탬프 값이 기준으로 삼는 시계와 단위 |

## 3. 결과 요약

표 3. 영역별 관측 기능의 제공 범위

| 영역 | GPU 플랫폼의 core API | core API 밖의 별도 인터페이스 | PIM 제조사 소프트웨어 스택 |
|---|---|---|---|
| (c) 디바이스 특성 | 네 플랫폼 모두 조회 API 제공 | management library가 브랜드, 시리얼 번호 등을 추가로 제공 | UPMEM: 호스트 API는 rank·DPU 개수만, 주파수·메모리 크기는 Low Level API와 드라이버 sysfs로 제공; AiM: 없음; Samsung HBM-PIM: 공개 자료에 명시되지 않음 |
| (d) 자원 상태 | 커맨드 완료 상태, 디바이스 사용 가능 상태; 가용 메모리는 CUDA core API와 Level Zero 확장에만 있음 | 사용률·주파수·전력·온도·RAS: NVML, Sysman | UPMEM: 실행 중·폴트 상태 비트, 비활성 DPU 목록; AiM: 온도를 GPR에 저장, 형식·읽기 API는 공개되지 않음; Samsung HBM-PIM: 공개 자료에 명시되지 않음 |
| (a) 프로파일링 | 커맨드 타임스탬프(CUDA, Level Zero, OpenCL; HSA는 시스템 타임스탬프만 core API로 제공하고 커맨드별 타임스탬프는 선택적 확장) | 하드웨어 카운터·트레이싱: CUPTI, Level Zero Tools, HSA 선택적 확장 | UPMEM: DPU 사이클 카운터, 뱅크 인터페이스 PMC; AiM: 에뮬레이터의 analytical performance model; Samsung HBM-PIM: 공개 자료에 명시되지 않음 |
| (b) 디버깅 | 오류 코드, 비동기 오류 보고 | 디버거(디바이스를 정지시킨 뒤에만 상태 조회), 새니타이저, 유효성 검사 계층 | UPMEM: 디버거(DPU 정지), 호스트에는 폴트 원인을 보고하지 않음; Samsung HBM-PIM: 공개 자료에 명시되지 않음; AiM: 디버깅 데이터를 GPR에 저장, 형식·읽기 API는 공개되지 않음 |

네 GPU 플랫폼은 세 가지 점에서 공통되며, 첫째로 core API가 제공하는 관측 기능은 디바이스 특성 조회, 커맨드 완료 상태, 오류 보고로 한정된다.
둘째로 하드웨어 카운터, 트레이싱, 디버거, 사용률·전력·온도 조회는 core API 밖의 별도 인터페이스로 제공되며, 모두 선택 사항이다.
셋째로 이 별도 인터페이스는 명시적으로 활성화해야 하고, 활성화하면 실행 동작이 달라진다(직렬화, 재실행, 디바이스 정지, 다른 도구를 배제한 독점 사용).

PIM 제조사의 소프트웨어 스택은 두 부류로 나뉘며, UPMEM은 카운터, 디버거, 로그 출력까지 제공하지만 SK hynix AiM의 런타임 API는 관측 기능을 사실상 제공하지 않는다.
Samsung HBM-PIM의 공개 자료([16], [17])는 호스트가 사용하는 관측 기능의 동작을 설명하지 않으며, Hot Chips 35 발표는 계획 단계(To be)의 OneMCC 소프트웨어 표준화 그림에 Benchmark Tool, Memory Profiler, Debugger, MCC Monitor라는 구성 요소 이름만 배치한다([17] p18).

## 4. 영역별 비교

### 4.1 (a) 성능 프로파일링

**커맨드 타임스탬프.**
OpenCL은 모든 디바이스가 `CL_QUEUE_PROFILING_ENABLE` 속성으로 프로파일링을 활성화할 수 있는 커맨드 큐를 지원하도록 요구하고([8] §4.2 Table 5 `CL_DEVICE_QUEUE_ON_HOST_PROPERTIES`, p87), 디바이스 주파수와 전력 상태가 변경되어도 타임스탬프가 정확해야 한다고 규정한다([8] §5.15, p405).
Level Zero는 커널 타임스탬프 이벤트로 커널 실행의 시작·종료 시점을 디바이스 타임스탬프로 제공하지만([6] Core Programming Guide, Kernel Timestamp Events), CUDA 이벤트는 두 이벤트 사이의 경과 시간만 약 0.5 µs 해상도의 밀리초 단위 값으로 제공한다([1] §6.15 `cuEventElapsedTime`).
HSA는 HSAIL 코드에서 직접 또는 HSA 런타임을 통해 읽을 수 있는 시스템 전체 공통의 타임스탬프를 요구하고([10] §2.7, p17), 커맨드별 타임스탬프는 선택적 확장 `HSA_EXTENSION_PROFILE_EVENTS`([9] §2.3.1.6, p28)로 제공한다.

**하드웨어 카운터와 트레이싱.**
하드웨어 카운터와 트레이싱은 CUDA의 CUPTI, Level Zero의 Tools API(`zet`)와 HSA의 선택적 확장 `HSA_EXTENSION_PERFORMANCE_COUNTERS`가 제공하며, OpenCL API 사양은 해당 기능을 정의하지 않는다([8]).
HSA는 카운터를 포함한 성능 프로파일링 기능 자체를 선택 사항으로 정의하고([10] §2.17, p45), 필수 카운터 집합을 규정하지 않으므로 제공할 카운터의 종류와 의미는 구현이 정한다([10] §2.17.2, p46).

하드웨어 카운터와 트레이싱 기능은 활성화하면 실행 동작이 달라지고 다른 응용 프로그램이나 다른 도구와 동시에 사용할 수 없으며, 활성화 시점도 정해진다.
예를 들어 CUPTI의 serial kernel trace(activity kind `CUPTI_ACTIVITY_KIND_KERNEL`)는 GPU의 모든 커널 실행을 직렬화해 응용 프로그램의 성능 특성을 크게 변화시킬 수 있고([3] §2.17.1.1), Level Zero의 메트릭 쿼리 시작 커맨드는 쿼리가 완료될 때까지 이후 커맨드의 시작을 차단한다([6] Tools API, `zetCommandListAppendMetricQueryBegin`).
동시 사용 측면에서는 Level Zero 메트릭을 사용 중인 도구나 응용 프로그램이 있으면 다른 응용 프로그램이 같은 디바이스 자원을 안정적으로 사용할 수 없고([6] Tools Programming Guide, Metrics), CUPTI는 cuda-gdb나 Compute Sanitizer 같은 다른 NVIDIA Developer Tools와의 동시 트레이싱·프로파일링을 지원하지 않는다([3] §2.4.8).
활성화 시점은 Level Zero의 경우 `zeInit` 호출 시점으로 정해지며, 각 도구 기능에 해당하는 환경 변수는 이 시점에 활성화되어야 한다([6] Tools Programming Guide, Environment Variables).

**HAL 선례: IREE.**
IREE HAL은 프로파일링 진입점을 드라이버가 반드시 구현해야 하는 vtable 항목으로 정의하고, 실제 지원은 선택 사항으로 하되 지원하지 않는 데이터가 요청되면 프로파일 출력 없이 성공을 반환하는 대신 실패를 반환하도록 규정한다([11] `runtime/src/iree/hal/device.h:884-886`).
이 규정은 최근에 추가되었으며, v3.11.0에서는 CUDA·HIP 드라이버가 프로파일링 시작 요청을 수신해도 아무 동작 없이 성공을 반환했으나(v3.11.0 `runtime/src/iree/hal/drivers/cuda/cuda_device.c:1125-1127`) 현재는 `UNIMPLEMENTED`를 반환한다([11] `drivers/cuda/cuda_device.c:1213-1214`, `drivers/hip/hip_device.c:2828-2829`).
IREE에서 중첩된 프로파일링 시작 요청은 `IREE_STATUS_FAILED_PRECONDITION`으로 실패해야 하며([11] `runtime/src/iree/hal/device.h:884-886`), dynamic profiling toggle을 명시적으로 문서화한 백엔드가 아니면 세션을 시작하거나 종료할 때 큐에서 실행 중인 커맨드가 없어야 한다([11] `runtime/src/iree/hal/device.h:890-892`).
큐·메모리 이벤트 같은 집계형 데이터는 hot path의 비용을 제한하기 위해 기록 일부를 생략할 수 있지만, dispatch와 디바이스 큐 이벤트처럼 실행 시간 분석에 필요한 커맨드별 타이밍 기록은 생략하는 대신 해당 연산이나 세션을 실패로 처리해야 한다([11] `runtime/src/iree/hal/profile_sink.h:46-50`).

**PIM.**
UPMEM은 DPU 내부에 사이클·명령어 카운터를 배치하고, v1B부터는 호스트 프로그램이 MRAM 관련 뱅크 인터페이스 동작을 관측할 수 있도록 DPU 외부의 뱅크 인터페이스 PMC(off-core PMC)를 추가로 제공한다([12] `071_MeasuringPerformances`).
카운터 수는 DPU 하드웨어 버전에 따라 다르며, v1A는 DPU 내부 카운터 1개만 제공하고 뱅크 인터페이스 카운터는 제공하지 않지만, v1B는 DPU 내부 카운터 2개와 뱅크 인터페이스 카운터 2개를 제공한다([12] `071_MeasuringPerformances`).
뱅크 인터페이스 PMC는 뱅크 측의 ACTIVATE, 64비트 read/write, 호스트가 전송한 ACTIVATE/REFRESH 같은 DRAM 커맨드를 계수한다([12] `071_MeasuringPerformances`, BANK INTERFACE PMC 절).
UPMEM은 시뮬레이터에서 성능 카운터가 제공하는 값 중 명령어 수만 신뢰할 수 있고 사이클 수는 신뢰하지 말라고 명시하며([12] `071_MeasuringPerformances`), 명령어 단위 트레이스 파일은 functional simulator 백엔드에서 실행되는 DPU만 생성할 수 있다([12] `087_DPUTrace`).

공개 자료를 기준으로, AiM은 실행 시간을 AiM Software Emulator의 analytical performance model로만 제공하며, 이 모델로 AI 응용 프로그램 전체와 개별 호스트 명령어의 실행 시간을 추정할 수 있다([15] p25).
SK hynix는 이 모델의 추정 성능이 AiM 채널 수와 동작 주파수를 변경하며 측정한 성능과 5% 이내로 일치한다고 보고한다([14] p23).

### 4.2 (b) 디버깅 지원

**오류 보고는 네 플랫폼 모두 core API로 제공된다.**
OpenCL은 컨텍스트 생성 중의 오류와 그 컨텍스트에서 실행 중 발생한 오류를 비동기로 호출될 수 있는 컨텍스트 콜백으로 보고하고([8] §4.4, p125), CUDA는 비동기 연산에서 발생한 오류를 다음 오류 상태 확인 시점에 보고한다([2] §2.1.7.2).
Level Zero는 현재 스레드에서 드라이버가 마지막으로 반환한 오류 코드에 대한 설명 문자열을 제공하고([6] Core API, `zeDriverGetLastErrorDescription`), HSA는 큐마다 오류 콜백(`hsa_queue_create`, [9] §2.5.5.5, p75)과 상태 코드 설명 함수 `hsa_status_string`([9] §2.2.1.2, p24)을 제공한다.

**디버거는 core API 밖에서 제공되며, 디바이스를 정지시켜야 상태를 읽을 수 있다.**
CUDA Debugger API에서는 디바이스가 정지된 상태에서만 디바이스 상태를 조회할 수 있고([5] Introduction), Level Zero는 디버거가 디바이스에 연결할 때 동시에 연결된 다른 도구가 없어야 한다고 규정한다([6] Tools Programming Guide, Attach and Detach).
HSA는 최소한 instruction breakpoint를 지원하는 중단점 하드웨어를 요구하지만([10] §2.14, p35) HSA Runtime은 디버거 API를 정의하지 않고([9]), OpenCL API 사양도 디버거를 정의하지 않는다([8]).

**유효성 검사 계층은 비활성화하면 호출 경로에서 제거된다.**
Level Zero Loader의 유효성 검사 계층은 활성화한 경우에만 호출 경로에 포함되므로, 비활성 상태에서는 성능 비용이 발생하지 않는다([7] `source/layers/validation/README.md`, Introduction).

**PIM.**
UPMEM 디버거 dpu-lldb는 `dpu_attach` 명령으로 특정 DPU에 연결하며, 이때 DPU가 실행 중이면 그 DPU를 정지시킨다([12] `082_DPUDebugHost`).
호스트 API는 DPU가 폴트 상태라는 사실만 보고하고 폴트 원인은 보고하지 않으며, 정지 원인은 dpu-lldb만 출력할 수 있다([12] `05_Exceptions`).

AiM의 GPR(General Purpose Register)은 GEMV 연산 중 여러 번 다시 기록되는 bias 데이터와 다음 레이어의 벡터로 사용할 activation 결과를 저장하는 SRAM이다([14] p10).
GPR에는 온도 같은 진단·디버깅 데이터도 저장되고, HC34 포스터의 operations engine 그림은 GPR_READ 연산을 포함하며, AiM 메모리 할당기는 FPGA GPR을 호스트 DRAM·AiM과 함께 관리한다([14] p10, [15] p23).
다만 진단 데이터의 GPR 안 위치·형식과 이를 읽는 소프트웨어 API는 공개 자료에 명시되지 않는다.

### 4.3 (c) 디바이스 특성

네 플랫폼은 모두 core API로 디바이스 특성 조회를 제공하며, CUDA의 `cuDeviceGetAttribute`, Level Zero의 `zeDeviceGetProperties`와 `zeDeviceGet*Properties`, OpenCL의 `clGetDeviceInfo`, HSA의 `hsa_agent_get_info`와 `hsa_region_get_info`가 이에 해당한다.
HSA SysArch는 HSA 소프트웨어가 사용할 수 있는 특성 정보 제공을 필수로 규정하고([10] §2.15.1, p36), IREE는 호출자가 중복 호출을 피하기 위해 조회 결과를 캐시할 수 있도록 그 값이 디바이스 수명 동안 변경되지 않아야 한다고 규정한다([11] `runtime/src/iree/hal/device.h:537-538`).

PIM 제조사의 소프트웨어 스택이 제공하는 정보는 적으며, UPMEM의 경우 호스트 API는 할당한 DPU set의 rank 수와 DPU 수만 제공하고 주파수와 메모리 크기는 Low Level API(`dpu_hw_description_t`)와 드라이버 sysfs로 제공한다([13]).
AiM의 디바이스 특성은 Feature Summary 표와 AiM Software Emulator의 하드웨어 설정 파일에만 기재되며([14] p5, p17), 공개된 AiM 소프트웨어 스택은 이를 조회하는 API를 제공하지 않는다.

### 4.4 (d) 자원 상태

core API에 공통으로 있는 자원 상태 정보는 커맨드 완료 상태(`cuStreamQuery`, timeout 0인 `zeCommandQueueSynchronize`, `CL_EVENT_COMMAND_EXECUTION_STATUS`, HSA 큐의 read index)와 디바이스 사용 가능 상태(`CL_DEVICE_AVAILABLE`, `zeDeviceGetStatus`, CUDA에서 프로세스를 재시작해야 하는 오류)다.
가용 메모리 조회는 CUDA core API와 Level Zero 확장에서만 사용 가능한 것으로 확인된다.
CUDA `cuMemGetInfo`는 OS가 여유 메모리로 판단한 디바이스 메모리 양을 `*free`로 반환하며([1] §6.26 `cuMemGetInfo`), Level Zero 확장이 보고하는 usable memory 크기는 일시적인 값이어서 이 값을 확인한 뒤에 수행한 할당도 성공이 보장되지 않는다([6] Core API, `ze_device_usablemem_size_ext_properties_t`).

OpenCL과 HSA의 core API는 가용 메모리 조회를 제공하지 않는다([8]; [9] `hsa_region_info_t`, pp104-105).
사용률, 주파수, 전력, 온도, RAS 정보는 core API가 아닌 별도의 management library가 제공하며, 대표적인 예로 CUDA는 NVML을, Level Zero는 Sysman을 제공한다.
NVML은 GPU 모니터링·진단·자원 관리·시스템 관리 도구를 개발하기 위한 라이브러리이며([4]), Level Zero에서는 System Resource Management 라이브러리인 Sysman이 가속기 디바이스의 전력·성능 모니터링과 제어를 담당한다([6] Sysman Programming Guide, Introduction).
Sysman은 텔레메트리 항목과 함께 타임스탬프를 반환하지만, 서로 다른 텔레메트리 항목의 타임스탬프끼리는 계산에 사용하지 말라고 명시한다([6] Sysman Programming Guide, Telemetry and timestamps).

UPMEM 소프트웨어 스택이 호스트에 제공하는 동적 상태는 실행 중·폴트 상태 비트와 비활성 DPU 목록이며, 사용률이나 온도를 조회하는 함수는 SDK 문서에 정의되지 않는다([13]).
AiM은 온도를 GPR에 저장한다고 밝히지만([14] p10), 이를 조회하는 API는 공개 자료에 명시되지 않는다.

## 5. 계층 구조

표 4. 플랫폼별 관측 기능의 계층

| 계층 | CUDA | Level Zero | OpenCL | HSA | IREE HAL |
|---|---|---|---|---|---|
| core API | 디바이스 속성, 이벤트 경과 시간, 오류, 가용 메모리 | 디바이스 속성, 커널 타임스탬프, 오류 설명 문자열, 디바이스 손실(device lost) | 디바이스 정보, 프로파일링 타임스탬프, 오류 콜백 | 에이전트 속성, 시스템 타임스탬프, 큐 인덱스, 오류 콜백 | 조회(값 불변), 상태 코드 |
| tool API | CUPTI, CUDA Debugger API, Compute Sanitizer | Tools API(`zet`): 메트릭, 디버그, 계측 | 없음 | 선택적 확장: 성능 카운터, 프로파일 이벤트 | 프로파일링 세션(vtable 항목은 필수, 지원은 선택) |
| management library | NVML | Sysman(`zes`) | 없음 | 없음 | 프로파일링 데이터 중 DEVICE_METRICS(amdgpu 드라이버만 생성) |
| core API 바깥의 연결 수단 | `CUDA_INJECTION64_PATH` 주입 | 로더 레이어: 트레이싱, 유효성 검사 | 없음 | 없음 | Tracy(빌드 옵션), 커맨드 버퍼 유효성 검사(빌드 플래그) |

## 6. PIM에서 달라지는 점

**디바이스 측 타이머.**
HBM-PIM과 AiM의 공개 자료는 호스트가 읽을 수 있는 디바이스 측 타이머나 카운터를 명시하지 않으므로, PIM 커맨드의 타임스탬프는 그 커맨드를 전송하는 CPU, GPU 또는 메모리 컨트롤러가 기록해야 한다.

**에뮬레이션에서만 얻는 관측 정보.**
PIM 커맨드를 트레이스로 기록한 뒤 시뮬레이터에서 재실행하는 에뮬레이션 방식에서는 커맨드 트레이스와 시뮬레이터가 계산한 사이클 수를 얻을 수 있지만, 실제 디바이스에서는 같은 정보를 얻을 수 없다.
UPMEM도 명령어 트레이스를 시뮬레이터 전용으로, 시뮬레이터가 계산한 사이클 수를 신뢰할 수 없는 값으로 구분한다([12] `087_DPUTrace`, `071_MeasuringPerformances`).

**DRAM 커맨드 카운터.**
UPMEM 뱅크 인터페이스 PMC는 뱅크 측에서 DRAM 커맨드 수를 계수하는 하드웨어 카운터의 실제 사례이며, 호스트 프로그램이 이 카운터를 읽을 수 있다.

## 7. 요구사항 후보

요구사항 후보는 출처 구분에 따라 공통·PIM·설계선택으로 나뉘고(표 5), 권고 강도에 따라 필수·선택·범위 밖으로 나뉜다(표 6).

표 5. 출처 구분

| 출처 구분 | 뜻 |
|---|---|
| 공통 | 조사한 플랫폼이 공통으로 갖는 성질 |
| PIM | PIM의 실행·배치 제약 때문에 필요한 성질 |
| 설계선택 | 설계를 단순하게 하거나 오해를 방지하기 위해 정한 성질 |

표 6. 권고 강도

| 권고 강도 | 뜻 |
|---|---|
| 필수 | 모든 구현이 제공해야 한다 |
| 선택 | capability로 정의하고 조회로 확인할 수 있게 한다 |
| 범위 밖 | PIM 런타임 사양에서 정의하지 않는다 |

**필수.**

- **OBS-1** `[공통 · 필수]` 디바이스 특성은 조회로 제공하고 그 값은 디바이스 수명 동안 변경되지 않으며, PIM 디바이스의 특성에는 배치·크기 조건(예: 행렬 크기의 배수)과 연산 정밀도가 포함된다.
  근거: 네 플랫폼의 core API 조회 함수, [11] `device.h:537-538`.
- **OBS-2** `[공통 · 필수]` 실패한 연산은 오류 종류와 원인 설명 문자열을 함께 반환하고, 비동기 오류는 해당 커맨드의 completion object나 큐를 다음에 조회하거나 대기할 때 보고한다.
  디바이스 폴트의 원인은 디바이스가 제공하는 경우에만 포함한다(UPMEM 호스트 API는 원인을 제공하지 않는다).
  근거: [8] §4.4, [2] §2.1.7.2, [6] `zeDriverGetLastErrorDescription`, [9] `hsa_status_string`.
- **OBS-3** `[공통 · 필수]` 디바이스가 더 이상 커맨드를 실행할 수 없는 상태임을 조회로 확인할 수 있다.
  근거: `CL_DEVICE_AVAILABLE`, `zeDeviceGetStatus`, CUDA에서 프로세스를 재시작해야 하는 오류, HSA 큐 오류 콜백, UPMEM 폴트 상태 비트.
- **OBS-4** `[PIM · 필수]` PIM 디바이스는 남은 배치 가능 용량(로우 수)과 상주 가중치 목록을 조회로 제공한다.
  배치가 명시적이고 용량이 로우 단위로 제한되는 PIM 디바이스에서는 배치 정책을 결정하는 데 이 값이 필요하며, GPU 측 대응 기능인 CUDA `cuMemGetInfo`는 OS가 여유 메모리로 판단한 양을, Level Zero `currUsableMemSize`는 이후 할당의 성공을 보장하지 않는 일시적인 값을 반환한다.
- **OBS-5** `[설계선택 · 필수]` 디바이스가 지원하지 않는 관측 기능을 요청하면 정의된 오류를 반환하고 아무 동작 없이 성공을 반환하지 않으며, 지원하는 관측 기능은 capability 조회로 미리 확인할 수 있다.
  근거: [11] `device.h:884-886`; 다른 플랫폼은 capability 조회나 확장 비트 마스크로 기능을 사용할 수 있는 경우를 제한한다.
- **OBS-6** `[설계선택 · 필수]` 시간 값에는 timebase를 함께 표기하고 timebase가 다른 값끼리는 계산하지 않으며, 디바이스 타임스탬프, 시뮬레이터가 계산한 사이클 수, 호스트의 wall-clock 시간은 timebase가 서로 다르다.
  근거: [8] §4.2 p111(같은 timebase가 보장되는 범위), [6] Sysman Programming Guide "Telemetry and timestamps", [12]의 시뮬레이터 사이클 경고.
- **OBS-7** `[PIM · 필수]` 에뮬레이션에서만 얻을 수 있는 관측 정보(커맨드 트레이스, 시뮬레이터가 계산한 사이클 수)는 그 사실을 디바이스 속성으로 명시하고, 디바이스 성능 수치로 사용하지 않는다.
  근거: 6절, [12] `087_DPUTrace`.

**선택.**

- **OBS-8** `[공통 · 선택]` completion object는 커맨드의 시작·종료 타임스탬프를 제공할 수 있으며, PIM 커맨드의 타임스탬프는 그 커맨드를 전송하는 CPU, GPU 또는 메모리 컨트롤러가 기록한다(6절).
  타이머 해상도와 유효 비트 수를 조회로 제공하고, 호스트 시간과의 대응 관계는 별도의 선택 기능으로 정의한다(OpenCL `clGetDeviceAndHostTimer`는 3.0부터 선택 기능, Level Zero `zeDeviceGetGlobalTimestamps`).
- **OBS-9** `[공통 · 선택]` 프로파일링 세션은 명시적으로 시작·종료하고 지원 카운터를 조회로 제공하며, 요청한 카운터를 모두 수집할 수 없으면 시작에 실패한다.
  세션의 시작·종료 시점에는 실행 중인 커맨드가 없어야 하고 프로파일링이 실행 동작에 주는 영향(직렬화, 재실행, 독점 사용)은 capability 정보로 제공하며, 커맨드별 타이밍 기록은 누락하지 않는다.
  카운터는 네 플랫폼 중 세 곳(CUDA, Level Zero, HSA)이 제공하고 세 곳 모두 core API 밖의 선택 기능으로 정의하며(OpenCL API 사양은 정의하지 않음), PIM 측 사례는 UPMEM의 DPU 카운터와 뱅크 인터페이스 PMC다.

**범위 밖.**

- **OBS-10** `[설계선택 · 범위 밖]` 디바이스를 정지시키고 상태를 읽는 디버거, 그리고 사용률·주파수·전력·온도·RAS 텔레메트리.
  GPU 플랫폼에서는 둘 다 core API 밖(CUDA Debugger API, Level Zero Tools의 Program Debug, NVML, Sysman)에서 제공되며, HBM-PIM의 공개 자료는 호스트가 이 정보를 읽는 경로를 명시하지 않고, AiM은 온도를 GPR에 저장한다고 밝히지만 그 위치·형식과 이를 읽는 API는 공개 자료에 명시되지 않는다.

## 8. 제한 사항

1. HBM-PIM은 PIM 레지스터를 예약 메모리 주소로 접근하지만([16] p11) 공개 자료는 관측용 카운터나 상태 레지스터를 명시하지 않으며, AiM은 진단 데이터를 GPR에 저장하지만 그 위치·형식과 이를 읽는 API는 공개 자료에 명시되지 않는다.
2. CUDA의 `CUDA_INJECTION64_PATH`는 CUPTI 문서([3])에서는 설명되지 않고, CUDA Toolkit 12.9에 포함된 CUPTI 샘플의 README에서만 설명된다.
3. UPMEM 뱅크 인터페이스 PMC의 시뮬레이터 지원은 UPMEM SDK 문서에 기재되지 않는다.
4. IREE는 HAL 드라이버 vtable의 안정성을 보장하지 않는다([11] `runtime/src/iree/base/api.h:11-13`).

## 9. 참고 문헌

| 번호 | 발행 | 문서 | 버전 / 날짜 | 위치 |
|---|---|---|---|---|
| [1] | NVIDIA | CUDA Driver API Reference Manual | 13.4, 2026-09-14 | <https://docs.nvidia.com/cuda/cuda-driver-api/> |
| [2] | NVIDIA | CUDA Programming Guide | 13.4.2, 2026-09-10 | <https://docs.nvidia.com/cuda/cuda-programming-guide/> |
| [3] | NVIDIA | CUPTI Documentation | 2026.3.1, 2026-09-15 | <https://docs.nvidia.com/cupti/> |
| [4] | NVIDIA | NVML API Reference Guide | v615, 2026-09-09 | <https://docs.nvidia.com/deploy/nvml-api/> |
| [5] | NVIDIA | CUDA Debugger API | 13.4, 2026-09-14 | <https://docs.nvidia.com/cuda/cuda-debugger-api/> |
| [6] | Intel | oneAPI Level Zero Specification (Core, Tools, Sysman) | 1.22.20 | <https://oneapi-src.github.io/level-zero-spec/level-zero/latest/> |
| [7] | Intel | oneAPI Level Zero Loader | commit `9e66ef8`, 2026-10-08 | <https://github.com/oneapi-src/level-zero> |
| [8] | Khronos Group | The OpenCL Specification (API) | 3.1.1, 2026-05-22 | <https://registry.khronos.org/OpenCL/> |
| [9] | HSA Foundation | HSA Runtime Programmer's Reference Manual | 1.2, 2018-05-02 | HSA Foundation 웹사이트(hsafoundation.com) |
| [10] | HSA Foundation | HSA Platform System Architecture Specification | 1.2, 2018-05-02 | <https://hsafoundation.com/wp-content/uploads/2021/02/HSA-SysArch-1.2.pdf> (2026-10-13 기준 직접 접속 불가, web.archive.org 보관본) |
| [11] | IREE 프로젝트 | IREE 런타임 소스(`runtime/src/iree/hal/`) | commit `7a8b0039`, 2026-10-13 | <https://github.com/iree-org/iree> |
| [12] | UPMEM | UPMEM SDK User Manual | 2025.2.0 | <https://sdk.upmem.com/2025.2.0/> (2026-10-13 기준 접속 불가, web.archive.org 보관본) |
| [13] | UPMEM | UPMEM SDK 문서 패키지(DPU Host API, DPU Runtime Library 레퍼런스) | 2025.1.0 | <https://sdk-releases.upmem.com/> (web.archive.org 보관본) |
| [14] | Kwon et al. (SK hynix) | System Architecture and Software Stack for GDDR6-AiM, Hot Chips 34 포스터 | 2022 | |
| [15] | SK hynix | System Architecture and Software Stack for GDDR6-AiM, ASPLOS 2023 튜토리얼 슬라이드 | 2023 | |
| [16] | Kim et al. (Samsung) | Aquabolt-XL: Samsung HBM2-PIM with in-memory processing for ML accelerators and beyond, Hot Chips 33 슬라이드 | 2021 | <https://www.hc33.hotchips.org/assets/program/conference/day1/20210813_HC33_Aquabolt-XL_PIM_Jin_Kim_slide.pdf> |
| [17] | Kim et al. (Samsung) | Samsung PIM/PNM for Transformer based AI: Energy Efficiency on PIM/PNM Cluster, Hot Chips 35 슬라이드 | 2023 | <https://hc2023.hotchips.org/assets/program/conference/day1/PIM/23_HC35_PIM_PNM_Samsung_final.pdf> |
