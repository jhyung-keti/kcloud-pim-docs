# 실행 의미론 비교 조사: CUDA, Level Zero, OpenCL, HSA

| 항목 | 내용 |
|---|---|
| 작성일 | 2026-09-18(10장 SYCL 2020은 2026-10-14) |

## 1. 범위와 산출 형식

### 1.1 문서의 성격

PIM 런타임 사양의 요구사항 후보는 CUDA, Level Zero, OpenCL, HSA 네 API의 실행 의미론을 네 축(1.2절)으로 나누어 비교한 결과에서 도출된다.

객체 정의, 수명, 함수 시그니처, 파라미터 의미, 오류 코드, 스레드 안전성, ABI·버전 호환성 규칙은 PIM 런타임 사양에서 정하고, 요구 수준(필수, 선택)도 그 사양에서 확정한다.

### 1.2 축과 조항 식별자

네 축은 디바이스 자원 범위, 순서 보장, completion object, 제출 규약이며, 다중 디바이스 규칙(8절)은 command ordering, memory visibility, data transfer completion 셋으로 나뉜다.

조항은 축마다 네 API를 비교한 결과에서 도출한 요구사항 후보이며, 조항 식별자는 `D1-<축><번호>` 형식이다.
축 문자는 S(자원 범위), O(순서), C(completion object), E(제출), M(다중 디바이스), Q(capability 조회)다.

### 1.3 조항의 라벨: 출처와 후보 강도

각 조항에 부여되는 `[출처 · 후보 강도]` 두 값 가운데 출처를 네 가지로 나누는 이유는 네 API가 공통으로 갖는 성질, 특정 백엔드를 지원하는 데 필요한 성질, PIM 때문에 새로 요구하는 성질이 논리적으로 서로 다르기 때문이다.
이 성질들을 구분하지 않고 모두 "mandatory"로 분류하면 각 조항의 근거를 추적할 수 없다.

| 출처 | 정의 | 해당 조항 |
|---|---|---|
| **공통** | 조사한 네 플랫폼이 공통으로 갖는 성질 | S1, S2, S4, O1, O2, O3, O4, C2, C3, C5, E1, E4, M1, M3, M4, M6, M7, Q1, Q2 (19건) |
| **이식성** | 특정 백엔드를 손실 없이 지원하려면 필요한 성질 | O5, C4, E3, M2 (4건) |
| **PIM** | PIM의 실행·데이터 배치 제약 때문에 추가한 성질 | S3, M5 (2건) |
| **설계선택** | 설계를 단순화하기 위해 채택한 것 | C1, E2 (2건) |

| 후보 강도 | 정의 |
|---|---|
| **필수 후보** | PIM 런타임 사양에서 필수로 확정할 것을 권고 |
| **선택 후보** | PIM 런타임 사양에서 capability로 확정하고 조회를 함께 정의할 것을 권고 |

후보 강도는 PIM 런타임 사양에서 확정할 요구 수준에 대한 권고이며, 조항 수는 필수 후보 18건, 선택 후보 9건이다.

**설계선택과 이식성 조항은 재검토 대상이다.**
설계선택 2건(C1, E2)은 네 API 중 일부와 다르게 정한 것이므로 PIM 런타임 사양에서 그 선택의 비용에 대해 종합적으로 고려되어야 한다.
특히 E2는 OpenCL의 2단계 제출 모델을 배제하므로, OpenCL 백엔드를 지원할 계획이 수립되면 다시 논의해야 한다.

모든 조항의 근거는 2절의 1차 출처다.

## 2. 1차 출처

| API | 문서 | 버전 / 날짜 | 위치 | 관련 절 |
|---|---|---|---|---|
| OpenCL | The OpenCL Specification (API) | v3.1.1, 2026-05-22, git commit `9f68efb5` | PDF 670쪽, 레지스트리 unified HTML | §3.2, §3.4.2, §5.1, §5.11, §5.12, §5.14, §5.16, Appendix A, device query 표 |
| HSA | HSA Platform System Architecture Specification | 1.2, 2018-05-02 | `hsafoundation.com/wp-content/uploads/2021/02/HSA-SysArch-1.2.pdf`, 80쪽 | §2.5, §2.8, §2.9, §2.10, §2.11 |
| CUDA | CUDA Programming Guide | Release 13.4.2, 2026-09-10 | `docs.nvidia.com/cuda/cuda-programming-guide/pdf/`, 734쪽 | §2.5, §2.6.1, §3.4 |
| Level Zero | Level Zero Specification, Core Programming Guide | v1.22.20 | `oneapi-src.github.io/level-zero-spec/level-zero/latest/core/PROG.html` | Drivers and Devices, Contexts, Command Queues and Command Lists, Synchronization Primitives, Barriers |

근거 위치는 OpenCL·HSA·CUDA가 `§절 pPDF쪽`이고, 출처가 HTML이므로 쪽 번호가 없는 Level Zero는 절 제목이다.

## 3. 용어 매핑

PIM 런타임 사양은 `command queue`(커맨드 큐)를 표준 용어로 사용하며, 네 API에서 이에 대응하는 용어는 서로 다르다.

| PIM 런타임 사양 | CUDA | Level Zero | OpenCL | HSA |
|---|---|---|---|---|
| command queue | stream (`cudaStream_t`) | command queue + command list | command-queue (`cl_command_queue`) | user mode queue (AQL packet ring buffer) |
| command | operation, launch | appended command | command | AQL packet |
| completion object | event (`cudaEvent_t`) | event, fence | event (`cl_event`) | signal |
| 큐를 소유하는 논리 범위 | context | context | context | process (PASID) |
| 큐가 바인딩되는 물리 범위 | device | device + queue group ordinal + index | device | agent |

Level Zero만 커맨드의 기록과 제출을 command list와 command queue로 분리하며, 사양이 제시하는 분리의 이유는 두 객체가 주로 연관되는 대상이 다르다는 점이다(Level Zero, Command Queues and Command Lists).
command queue는 input stream 수 같은 디바이스의 물리적 성질과 연관되고 command list는 여러 호스트 스레드의 동시 구성과 연관되며, 분리된 결과 command list 구성은 command queue 제출과 독립적으로 진행될 수 있다.
command list가 실행될 command queue도 생성 시점이 아니라 제출 호출에서 정해지므로, 같은 command list를 여러 command queue에 제출할 수 있다(Level Zero, Command Lists → Submission).

나머지 세 API는 command list에 대응하는 객체를 정의하지 않으며, 기능이 가까운 CUDA Graph도 별도 객체로서 큐와의 관계가 다르다.

## 4. 축 S: 디바이스 자원 범위

### 4.1 비교

| | 큐 ↔ 디바이스 | 근거 |
|---|---|---|
| OpenCL | 1:1 | command-queue마다 디바이스 하나만 연관된다(§3.2, p30) |
| CUDA | 1:1, 암묵 바인딩 | 스트림과 event는 생성 시점의 현재 디바이스에 연관된다(§3.4.1.2, p193) |
| Level Zero | 1:1, command queue group까지 | 큐가 속할 command queue group은 생성 시 ordinal로 명시적으로 정해진다(Command Queues → Creation) |
| HSA | 1:agent, 추가로 1:프로세스 주소공간 | 큐에 AQL 패킷을 제출할 수 있는 agent는 큐가 속한 프로세스 주소공간 안의 agent로 한정된다(§2.8.3, p20) |

네 API 모두 하나의 큐를 하나의 디바이스에 바인딩하며, 여러 디바이스에 걸치는 큐는 네 API 모두 정의하지 않는다.

CUDA의 경우 현재 설정된 디바이스와 연관되지 않은 스트림에 제출한 kernel launch는 실패하며, device 1이 현재 디바이스일 때 device 0에서 생성한 스트림 `s0`에 kernel을 launch하는 경우가 그 예다(§3.4.1.3, p194).

Level Zero만 엔진 유형을 command queue group으로 API에 노출하며, `zeDeviceGetCommandQueueGroupProperties`가 그룹을 열거하고 `ZE_COMMAND_QUEUE_GROUP_PROPERTY_FLAG_COPY`와 `_COMPUTE` 플래그가 지원 커맨드 유형을 나타낸다.
그룹 ordinal이 다른 command list는 제출 자체가 거부되며(Level Zero, Command Queues → Execution), 커맨드가 실행되는 엔진도 큐가 속한 그룹의 엔진으로 강제되므로 compute command list나 compute 큐에 담긴 copy 커맨드는 copy 엔진이 아니라 compute 엔진에서 실행된다(Level Zero, Command Queues → Creation).

큐 간 동시 실행에 대한 힌트로 Level Zero는 `index` 필드를, CUDA는 stream priority를 제공하며, 둘 다 실행 순서나 동시 실행을 보장하지 않는다.
Level Zero에서 `index`가 같은 command queue끼리는 launch가 순차적으로 일어나는 반면 `index`가 다른 command queue는 launch도 동시에 일어날 수 있으며, 실행은 어느 경우든 동시에 진행될 수 있다(Level Zero, Command Queues → Creation).
CUDA의 stream priority는 런타임이 참고하는 힌트이며, 우선순위가 높은 스트림도 이미 실행 중인 작업을 선점하지 않고 특정 실행 순서를 보장받지 않는다(§2.5.9.1, p134).

### 4.2 조항

**D1-S1** [공통 · 필수 후보]
구현은 커맨드 큐를 정확히 하나의 디바이스에 바인딩해야 하며, 여러 디바이스에 걸치는 큐는 정의하지 않는다.

**D1-S2** [공통 · 필수 후보]
구현은 큐가 바인딩된 디바이스가 아닌 디바이스의 자원을 그 큐에 제출하는 것을 오류로 처리해야 한다.
근거는 CUDA §3.4.1.3 p194의 kernel launch 실패와 Level Zero의 ordinal 불일치 거부다.

**D1-S3** [PIM · 필수 후보]
구현은 엔진 유형을 열거 가능한 자원으로 노출해야 하고, 큐 생성 시 엔진 유형을 지정받아야 한다.
PIM의 뱅크별 실행 유닛과 호스트 측 복사 엔진은 서로 다른 엔진 유형이며, 이 구분이 없으면 배치 제약을 API로 표현할 수 없다.
선례는 그룹을 열거하고 큐 생성 시 ordinal로 그룹에 바인딩하는 Level Zero의 command queue group이다.

**D1-S4** [공통 · 선택 후보]
구현은 큐 간 동시 실행 가능성을 나타내는 힌트를 제공할 수 있으나, 힌트는 보장이 아니며 어떤 구현도 이 힌트를 근거로 순서를 가정해서는 안 된다.

## 5. 축 O: 순서 보장

### 5.1 비교: "in-order"가 가리키는 두 가지 보장

CUDA, OpenCL, HSA는 기본 순서를 in-order로 설명하고 Level Zero의 기본 command list는 커맨드를 추가한 순서대로 시작하지만, 실제로 보장하는 순서는 완료 순서와 디스패치 순서 두 가지로 나뉜다.

| API | 기본 모드의 보장 | 근거 |
|---|---|---|
| OpenCL in-order queue | 완료 순서 | kernel A 다음에 enqueue한 kernel B는 kernel A가 memory object에 출력한 데이터를 올바르게 관측한다(§5.14, p402) |
| CUDA stream | 완료 순서 | 런타임이 복사 같은 메모리 연산을 추적해 다음 연산보다 먼저 완료되도록 보장한다(§2.5.5, p132) |
| HSA AQL, `barrier`=0 | 디스패치 순서 | 같은 큐의 AQL 패킷은 dispatch만 큐 순서를 따르고 완료 순서는 정해지지 않는다(§2.8.3, p21) |
| Level Zero command list | 시작 순서 | 제출 순서에 따른 커맨드 시작만 보장되며 완료 순서는 암묵적으로 정의되지 않는다(Barriers → Execution Barriers) |

디스패치 순서만 보장하는 두 API는 완료 순서를 얻는 방법을 각각 정의하며, HSA의 경우 그 방법은 패킷 헤더의 `barrier` 비트로서 이 비트가 설정된 패킷은 큐에서 앞선 패킷이 모두 완료된 뒤에야 처리가 시작된다(§2.9.1, p25).
그 결과 HSA의 launch 조건은 모든 패킷에 적용되는 조건과 `barrier` 비트가 설정된 패킷에만 추가되는 조건의 두 가지로 나뉜다.
모든 패킷은 큐에서 앞선 패킷이 전부 launch phase를 완료해야 launch되며, `barrier` 비트가 설정된 패킷은 여기에 더해 앞선 패킷이 전부 완료될 때까지 대기한다(§2.9.2, p26).

Level Zero에서는 `zeCommandListAppendBarrier`로 command list에 배리어를 추가해 완료 순서를 얻는다.

반대로 완료 순서를 보장하는 두 API는 순서를 완화하는 방법을 갖고, OpenCL의 경우 그 방법은 큐 생성 시 지정하는 `CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE`이다.
CUDA는 out-of-order 스트림을 제공하지 않으며, 순서 완화는 programmatic dependent launch 같은 개별 기능으로만 제공된다(§2.5.5, p132).

Level Zero는 순서 완화를 큐가 아니라 command list 플래그로 지정하고, 순서 변경이 일어날 수 있는 범위를 명시한다.
그 플래그는 `ZE_COMMAND_LIST_FLAG_RELAXED_ORDERING`이며, 플래그를 지정하지 않은 command list는 커맨드를 추가한 순서대로 시작한다.
응용 프로그램이 이 플래그를 지정하면 드라이버가 최적화를 위해 순서를 변경할 수 있지만, 순서 변경은 배리어와 synchronization primitive 사이에서만 일어난다(Level Zero, Command Lists → Appending).

### 5.2 비교: 순서와 분리된 메모리 가시성

완료 순서가 메모리 가시성을 뜻하지는 않으며, Level Zero는 command list에서 실행되는 커맨드 사이에 암묵적인 메모리·캐시 일관성을 보장하지 않고 순서와 가시성을 따로 규정한다(Level Zero, Barriers → Memory Barriers).

HSA는 가시성을 패킷마다 지정하는 필드로 정의하며, `acquire_fence_scope`와 `release_fence_scope`는 각각 0(펜스 없음), 1(agent scope), 2(agent + system scope) 값을 갖는다(§2.9.1.1~2.9.1.2, p25~26).

| | 가시성을 정하는 위치 |
|---|---|
| HSA | 커맨드(AQL 패킷) 단위 필드 |
| Level Zero | 커맨드 단위 배리어 또는 event의 signal/wait 스코프 플래그. 기본값 없음 |
| CUDA | 큐(stream)의 성질 |
| OpenCL | 큐(in-order queue)의 성질 |

### 5.3 out-of-order 실행과 배리어의 필수 요건

OpenCL은 out-of-order 호스트 커맨드 큐를 필수에서 제외하며, `CL_DEVICE_QUEUE_ON_HOST_PROPERTIES`가 필수로 정한 최소 capability는 `CL_QUEUE_PROFILING_ENABLE` 하나다(p87).

한편 HSA에서는 모든 큐가 barrier-AND 패킷을 필수로 지원하며(§2.9, p24), barrier-AND와 barrier-OR 패킷은 agent와 kernel agent의 실행 자원을 점유하지 않는다(§2.10, p32).

### 5.4 조항

**D1-O1** [공통 · 필수 후보]
큐의 기본 순서 보장은 dispatch-ordered이며, 구현은 큐에 제출된 커맨드를 제출 순서대로 시작해야 하고 완료 순서는 보장하지 않는다.
PIM 런타임 사양은 "in-order"라는 표현을 사용하지 않고 dispatch-ordered 또는 completion-ordered를 명시한다.

D1-O1을 dispatch-ordered로 정의하는 근거는 둘이며, 첫째는 dispatch-ordered가 네 API의 교집합이라는 점이다.
둘째는 완료 순서를 기본으로 강제하면 뱅크별 실행 유닛을 가진 PIM 백엔드가 커맨드마다 직렬화된다는 점이며, 이는 공통 API에 GPU 전제를 사양 수준에서 고정하는 것이 된다.

**D1-O2** [공통 · 필수 후보]
구현은 배리어를 제공해야 하며, 배리어는 선행하는 모든 커맨드가 완료될 때까지 후속 커맨드의 시작을 차단하되 실행 자원을 점유해서는 안 된다(HSA §2.10 p32).

**D1-O3** [공통 · 선택 후보]
구현은 completion-ordered 큐를 제공할 수 있으며, 이 큐에서 각 커맨드는 선행 커맨드가 완료된 뒤에 시작하고 선행 커맨드가 기록한 데이터를 관측한다.
completion-ordered 큐의 제공은 조회로 확인할 수 있어야 한다.

**D1-O4** [공통 · 선택 후보]
구현은 out-of-order 실행 또는 relaxed ordering을 제공할 수 있으며, 순서 변경은 배리어와 synchronization primitive 사이에서만 일어나도록 한정한다(Level Zero, Command Lists → Appending).
out-of-order 실행 또는 relaxed ordering의 제공은 조회로 확인할 수 있어야 한다.

**D1-O5** [이식성 · 필수 후보]
메모리 가시성은 큐의 성질이 아니라 커맨드 또는 동기화 객체의 인자로 지정하며, 가시성 스코프는 최소 none, device, system 셋을 갖는다.
근거는 HSA의 패킷 헤더 필드와 Level Zero의 명시적 배리어이며, 가시성을 큐의 성질로 정의하면 이 두 백엔드에 매핑되지 않는다.

## 6. 축 C: completion object

### 6.1 비교

| | 상태 | 리셋 | 대기 위치 | 스코프 |
|---|---|---|---|---|
| OpenCL `cl_event` | 관측 4 + 오류 코드 (실행 모델은 6단계) | 불가, 1회용 | host, device | context |
| CUDA `cudaEvent_t` | 2 | `cudaEventRecord` 재호출 | host, stream | 기록은 device, 대기는 device 간 가능 |
| Level Zero event | 2 | 명시적, host 또는 device | host, command list, 타 큐, 타 device | context; counter-based event는 대기 디바이스가 마지막 시그널 디바이스에 P2P 접근 필요, regular event는 디바이스 간 공유 가능(Events)이며 P2P 조건은 가이드에 명시되지 않음 |
| Level Zero fence | 2 | 명시적, host만 | host만 | 단일 command queue, 프로세스 간 공유 불가 |
| HSA signal | 64비트 정수 | 값 쓰기 | host, agent, packet processor | 프로세스 주소공간 |

네 API 가운데 OpenCL만 사양에서 커맨드의 상태 기계를 정의하며, 그 단계는 `Queued → Submitted → Ready → Running → Ended → Complete` 여섯이고(§3.2, p30) `Ended`와 `Complete`가 구분된다.
`Ended`는 커맨드 자신의 실행 종료를 뜻하며 kernel-enqueue 커맨드라면 연관된 work-group이 모두 실행을 완료한 상태이고, `Complete`는 자식 커맨드의 실행까지 완료되고 커맨드에 연관된 event 객체가 있으면 그 상태가 `CL_COMPLETE`로 설정된 상태다(§3.2, p30).
다만 API로 관측되는 event 상태는 `CL_QUEUED`, `CL_SUBMITTED`, `CL_RUNNING`, `CL_COMPLETE` 넷과 음수 오류 코드다(§5.11, p370).

반대로 Level Zero는 event에 not signaled와 signaled 두 상태만 정의하고 암묵적 리셋도 없는 최소 설계를 택하므로(Level Zero, Events), command list를 다시 실행하기 전에 event를 명시적으로 리셋해야 한다(Level Zero, Command Lists → Submission).

HSA signal은 상태 객체가 아니라 정수 signal value와 대기 조건으로 동작하며, 대기 조건은 넷이고 signal value는 조건을 판정할 때 부호 있는 정수로 해석된다(§2.5, p14).
signal 대기 연산은 대기 조건이 충족되지 않은 상태로도 반환할 수 있으므로 호출자가 반환 뒤 signal value를 다시 확인해야 하며, signal이 거쳐 간 모든 중간 값의 관측도 보장되지 않는다(§2.5, p15).

AQL 패킷의 완료 통지도 이 signal을 사용하며, 패킷의 `completion_signal` 필드가 지정한 signal이 감소 atomic 연산으로 시그널되고 이 필드가 NULL이면 시그널 연산이 생략된다(§2.9.2, p27).

네 API 가운데 Level Zero만 fence와 event를 별도 객체로 정의하며, 두 객체는 동기화의 단위와 방향이 다르다(Level Zero, Synchronization Primitives).
fence는 command queue 실행 전체의 완료를 호스트에만 통지하는 반면, event는 호스트와 디바이스 사이의 양방향과 디바이스 사이에서 세밀한 실행·메모리 의존성을 표현한다.

fence는 시그널되기 전에 디바이스와 호스트에 걸친 실행 완료와 메모리 일관성을 별도 지정 없이 함께 보장하는 강한 동기화를 제공하지만, 프로세스 간에는 공유할 수 없다(Level Zero, Fences).

### 6.2 조항

**D1-C1** [설계선택 · 필수 후보]
completion object는 not-signaled와 signaled 두 상태를 갖고, 암묵 리셋 없이 명시적으로만 리셋된다.
두 상태와 명시적 리셋은 Level Zero의 형태이고, 상태 기계와 자식 커맨드 추적을 요구하지 않으므로 구현 비용이 가장 낮다.

**D1-C2** [공통 · 필수 후보]
구현은 completion object에 대해 호스트에서 완료를 기다리는 blocking wait와 상태만 반환하는 non-blocking query를 모두 제공해야 하며, 네 API 전부가 두 연산을 갖는다.

**D1-C3** [공통 · 필수 후보]
구현은 같은 디바이스의 다른 큐에서 completion object를 대기하는 것을 지원해야 한다.

**D1-C4** [이식성 · 필수 후보]
대기 연산은 조건 충족을 보장하지 않는 반환(spurious wakeup)을 허용하며, 호출자는 반환 후 조건을 재확인해야 한다.
근거는 HSA §2.5 p15이고, 이 성질을 사양에서 배제하면 HSA 위에 구현할 수 없다.

**D1-C5** [공통 · 선택 후보]
구현은 completion object에 타임스탬프 조회를 제공할 수 있다.
근거는 CUDA `cudaEventElapsedTime`, OpenCL `clGetEventProfilingInfo`, Level Zero kernel timestamp event이며, HSA SysArch는 이에 대응하는 규정을 정의하지 않는다.

## 7. 축 E: 제출 규약

### 7.1 비교

"응용 프로그램이 커맨드를 제출했다"와 "디바이스가 그것을 볼 수 있다" 사이의 단계 수는 API마다 다르다.

| | 단계 | 반환 시점의 보장 |
|---|---|---|
| CUDA | 1 | 반환 시점에 연산은 대개 완료되지 않았으며 아직 시작되지 않았을 수도 있다(§2.5.1, p122) |
| OpenCL | 2 (enqueue → flush) | `clFlush`는 큐의 모든 커맨드가 결국 해당 디바이스에 제출된다는 점만 보장하며, 반환 시점의 완료는 보장하지 않는다(§5.16, p406) |
| Level Zero | 2 (append → execute), immediate command list는 1 | command queue에 제출한 command list는 지연 없이 디바이스에 실행 요청으로 전달된다(Command Queues → Execution) |
| HSA | 2 (assign → notify), notify 전에도 패킷이 처리될 수 있다 | format 필드가 갱신된 패킷은 doorbell 시그널 전에도 처리될 수 있으므로, agent는 doorbell로 패킷 실행을 지연시킬 수 있다고 가정해서는 안 된다(§2.8.3, p20~21) |

OpenCL의 2단계 제출은 큐가 여럿일 때 정확성 조건이 되며, 큐 A에 enqueue한 커맨드의 event를 큐 B의 커맨드가 대기하려면 응용 프로그램은 `clFlush` 또는 암묵적 flush를 수행하는 blocking 커맨드로 큐 A를 flush해야 한다(§5.16, p406).
즉 OpenCL에서는 flush를 누락하면 큐 간 event 대기가 데드락에 빠질 수 있지만, 나머지 세 API에는 이 함정이 적용되지 않는다.
CUDA와 Level Zero는 flush 개념을 정의하지 않고, HSA는 doorbell 통지 전에도 패킷이 처리될 수 있음을 명시하기 때문이다.

Level Zero의 immediate command list는 command list이면서 암묵적 command queue이므로, append와 execute 두 단계를 하나로 합친다(Level Zero, Low-Latency Immediate Command Lists).

네 API 가운데 HSA만 제출 프로토콜 자체를 아키텍처로 규정하며, HSA의 큐는 `write_index`와 `read_index`가 packet ID를 계수하는 ring buffer다.
다음 슬롯 주소는 `base_address + ((write_index % size) * AQL packet size)`이며, 패킷은 64바이트이고 큐 크기는 2의 거듭제곱이다(§2.8, p18, p20).
§2.8.3이 정한 네 단계 제출 규약(p20)에서 패킷 슬롯은 `write_index` 증가로 할당된 뒤 format 필드가 INVALID로 유지되는 동안 제출 측 agent가 내용을 작성하는 영역이다.
agent가 format 필드를 변경해 패킷을 assign하면 소유권이 packet processor로 이전되며, 이후 packet processor가 언제든 패킷을 갱신할 수 있으므로 agent는 제출한 패킷의 내용에 의존해서는 안 된다(§2.8.3, p19).
마지막 단계인 doorbell 통지는 assign된 패킷의 packet ID를 packet processor에 전달하며, packet processor는 이 통지를 수신하기 전에는 패킷을 처리하지 않아도 된다(§2.8.3, p19~20).

HSA는 단일 생산자 최적화를 큐 타입 `MULTI`(0)와 `SINGLE`(1)로 노출하며(§2.8.1, p19), 두 타입은 `write_index`를 갱신할 때 read-modify-write atomic이 필요한 경우와 atomic store로 충분한 경우로 나뉜다(§2.8.4, p21).
Level Zero는 이 문제를 사양에서 정하지 않고 응용 프로그램에 위임하므로, 여러 호스트 스레드가 같은 command queue에 동시에 제출하면 실행 순서가 정의되지 않는다(Level Zero, Command Queues → Execution).

### 7.2 조항

**D1-E1** [공통 · 필수 후보]
제출 연산은 non-blocking이며, 반환 시점에 커맨드의 시작도 완료도 보장하지 않는다.

**D1-E2** [설계선택 · 필수 후보]
제출 연산이 반환하면 디바이스가 그 커맨드를 볼 수 있어야 하며, 별도의 flush 연산을 정확성 조건으로 요구해서는 안 된다.
근거는 OpenCL §5.16 p406이 큐 간 event 대기에 만드는 함정이며, 나머지 세 API에는 그 조건이 적용되지 않는다.

**D1-E3** [이식성 · 선택 후보]
구현은 큐를 단일 생산자로 선언하는 옵션을 제공할 수 있으며, 선언된 큐에 둘 이상의 생산자가 제출하는 것은 정의되지 않은 동작이다.
근거는 단일 생산자 최적화를 큐 타입으로 노출하는 HSA의 `SINGLE` 큐 타입이다.

**D1-E4** [공통 · 필수 후보]
같은 큐에 대한 다중 스레드 제출의 순서는 정의되지 않으며, 응용 프로그램이 순서를 요구하면 D1-C3의 completion object로 표현한다.

## 8. 축 M: 다중 디바이스

다중 디바이스 규칙은 `coherence` 하나로 통합하지 않고 셋으로 나누며, 이는 세 규칙의 이식성 등급이 서로 다르기 때문이다.

### 8.1 command ordering: 디바이스 간 의존성

| | 메커니즘 | capability 조건 |
|---|---|---|
| CUDA | `cudaStreamWaitEvent` | 없음 |
| Level Zero | `zeCommandListAppendWaitOnEvents` | 있음, counter-based event는 마지막 시그널 디바이스에 대한 P2P 접근 필요; regular event는 디바이스 간 공유 가능(Events), P2P 조건은 가이드에 명시되지 않음 |
| OpenCL | `event_wait_list` | 없음, 같은 context 내. 단 `clFlush` 필요(D1-E2) |
| HSA | signal wait | 없음, 같은 프로세스 내 |

CUDA는 `cudaStreamWaitEvent()`를 이용한 디바이스 간 동기화를 명시적인 용도로 규정하지만, Level Zero는 counter-based event에 한해 대기하는 디바이스에 P2P 접근을 요구한다.
CUDA에서 `cudaStreamWaitEvent()`는 입력 스트림과 입력 event가 서로 다른 디바이스에 연관되어 있어도 성공하므로 여러 디바이스 사이의 동기화에 사용할 수 있다(§3.4.1.3, p194).
반면 Level Zero에서 counter-based event를 대기하는 디바이스는 그 event의 시그널이 마지막으로 enqueue된 디바이스에 P2P 접근을 가져야 한다(Level Zero, Counter Based Events → Device association).

기록과 대기는 비대칭이며, CUDA는 기록에 같은 디바이스를 요구하고 Level Zero의 counter-based event는 시그널에 P2P를 요구하지 않는다.
CUDA에서 기록이 같은 디바이스로 제한되는 것은 `cudaEventRecord()`가 입력 event와 입력 스트림이 서로 다른 디바이스에 연관되어 있으면 실패하기 때문이다(§3.4.1.3, p194).
Level Zero의 counter-based event는 생성한 디바이스나 직전에 시그널한 디바이스와 관계없이 어느 디바이스에서든 시그널할 수 있으며, 직전 시그널 디바이스와 새 시그널 디바이스 사이의 P2P 접근도 요구되지 않는다(Level Zero, Counter Based Events → Device association).

응용 프로그램이 할당 시 통지 대상 agent를 지정하지 않은 HSA signal에 send나 atomic read-modify-write 연산이 수행되면, 그 연산은 모든 agent에 통지되어야 한다(§2.5, p14).
그러나 signal은 할당된 사용자 프로세스 주소공간 안의 agent만 다룰 수 있으며, HSA의 signal 메커니즘은 사용자 프로세스 간 통신을 지원하지 않는다(§2.5, p16).

### 8.2 memory visibility: 시스템 범위 가시성

| | 시스템 범위 가시성을 얻는 방법 |
|---|---|
| CUDA | `thread_scope_system` |
| HSA | AQL 패킷 헤더 `release_fence_scope = 2` |
| Level Zero | 명시적 메모리 배리어 또는 event의 스코프 플래그. 기본값 없음 |
| OpenCL | 메모리 일관성 모델의 스코프. in-order 큐는 큐 내부에서 별도 지정 없이 보장 |

CUDA의 경우 여러 디바이스에 걸쳐 동기화하는 스레드는 `thread_scope_system` synchronization scope에서 동작하며, 그 메모리 연산도 `thread_scope_system` memory synchronization domain에 속한다(§3.4.2.3, p196).
HSA에서 `release_fence_scope`를 2로 지정한 패킷의 release fence는 global segment에 대해 agent scope와 system scope 모두에 적용된다(§2.9.1.2, p26).
네 API의 공통분모는 system scope 가시성을 명시적으로 요청할 수 있다는 점 하나이며, 기본값은 API마다 다르게 정해진다.

### 8.3 data transfer completion: 하드웨어 지원에 따라 달라지는 항목

| | peer 접근 판정 | 미지원 시 |
|---|---|---|
| CUDA | `cudaDeviceCanAccessPeer()` → `cudaDeviceEnablePeerAccess()` (§3.4.2.2, p195) | 호스트 경유 staging |
| Level Zero | P2P 지원이 counter-based event의 디바이스 간 대기까지 제약 | 그 event는 대기 불가 |
| OpenCL | peer 개념 없음, context 공유 memory object 경유 | 해당 없음 |
| HSA | SysArch 1.2에 peer 개념 없음 | 해당 없음 |

네 API 가운데 CUDA만 peer 연결 수의 한계값을 명시하며, CUDA는 전역 peer 활성화의 비용도 명시하고 할당 단위로 peer 접근을 허용하는 방식을 권고한다.
NVSwitch가 없는 시스템에서 디바이스 하나가 지원하는 peer 연결은 시스템 전체 기준 최대 8개다(§3.4.2.2, p195).
`cudaDeviceEnablePeerAccess()`로 peer 접근을 활성화하면 그 peer에서 수행하는 디바이스 메모리 할당을 현재 디바이스와 접근 권한이 있는 다른 peer가 모두 즉시 접근할 수 있게 해야 하므로, 할당 연산의 런타임 비용이 peer 디바이스 수에 비례해 커진다(§3.4.2.2, p195).

### 8.4 조항

**D1-M1** [공통 · 선택 후보]
구현은 디바이스 간 completion object 대기를 제공할 수 있으며, 그 제공은 디바이스 쌍마다 조회로 확인할 수 있어야 한다.
근거는 Level Zero가 counter-based event의 디바이스 간 대기를 마지막 시그널 디바이스에 P2P로 접근할 수 있을 때만 허용한다는 점이다.

**D1-M2** [이식성 · 필수 후보]
completion object의 기록 또는 시그널은 그 객체가 연관된 디바이스에서 수행하고, 대기만 디바이스 간에 허용한다.
근거는 CUDA §3.4.1.3 p194의 `cudaEventRecord` 제약이다.

**D1-M3** [공통 · 필수 후보]
디바이스 간 가시성은 system scope 동기화로만 성립하며, D1-O5의 스코프 인자에 system을 지정하는 것으로 표현한다.

**D1-M4** [공통 · 선택 후보]
구현은 peer RMA 또는 direct peer access를 제공할 수 있으며, 그 제공과 연결 수 한계는 조회로 확인할 수 있어야 한다.
근거는 CUDA와 Level Zero가 peer 접근을 capability 조회로 확인한 뒤에만 허용하고, OpenCL과 HSA 1.2에는 개념 자체가 없다는 점이다.

**D1-M5** [PIM · 필수 후보]
peer 접근이 없는 구현도 디바이스 간 데이터 이동을 제공해야 하며, 그 경로는 호스트 경유를 허용한다.
근거는 CUDA가 peer 미지원 시 호스트 경유 staging으로 동작한다는 점이다.

**D1-M6** [공통 · 선택 후보]
구현은 여러 큐에 걸친 independent forward progress 보장을 제공할 수 있으며, 보장 등급의 구분은 HSA의 full profile과 base profile을 따른다.
근거는 HSA §2.10 p32이며, full profile agent는 적어도 연결된 각 큐의 가장 오래된 패킷이 동시에 active phase에 있는 것처럼 보여야 한다.
반면 base profile agent는 적어도 시스템에서 연결된 큐 하나의 가장 오래된 패킷이 active phase에 있도록 지원하면 되며, 여러 큐에 걸친 independent forward progress는 제공하지 않아도 된다.

**D1-M7** [공통 · 선택 후보]
구현은 프로세스 간 공유(IPC)를 제공할 수 있으며, 근거는 Level Zero fence와 HSA signal(§2.5, p16)이 프로세스 간 공유를 허용하지 않고 CUDA와 OpenCL은 별도 확장으로 제공한다는 점이다.

## 9. capability 조회 규칙

선택 후보 조항은 모두 capability 조회를 동반하며, 이 규칙은 OpenCL 사양이 정한 규칙을 그대로 따른 것이다.
OpenCL 3.0 플랫폼은 모든 OpenCL 3.0 API를 구현해야 하지만, 플랫폼의 어느 디바이스도 지원하지 않는 기능에 대해서는 일부 API가 무조건 오류 코드를 반환할 수 있다(§3.4.2, p62).
그 대신 선택 기능마다 지원 상태를 확인하는 조회가 함께 정의되므로, 올바르게 작성된 응용 프로그램은 OpenCL 오류를 발생시키지 않고 선택 기능을 선별해 사용할 수 있다(§3.4.2, p62).

**D1-Q1** [공통 · 필수 후보]
모든 선택 후보 조항은 기능의 지원과 미지원을 구분해 반환하는 조회를 갖고, 미지원 기능의 사용은 사용 시점의 오류가 아니라 사전에 조회할 수 있는 조건이다.

**D1-Q2** [공통 · 필수 후보]
capability 등급은 지원하는 기능의 목록이 아니라 보장의 강도로 정의하며, 선례는 HSA의 full profile과 base profile이다(§2.10, p32).

## 10. SYCL 2020과 Samsung PIM-SYCL

Samsung의 Hot Chips 35 발표는 PIM을 SYCL로 프로그래밍하는 예를 보인다.
SYCL 2020은 oneAPI에서 하위 API인 Level Zero(3~9절) 위에 위치하는 상위 프로그래밍 모델이며, 그 실행 의미론도 Level Zero와 같은 축으로 나뉜다(10.1절).
출처는 Khronos SYCL Working Group, SYCL 2020 Specification revision 12(2026-08-06, commit b3bcc5d5, <https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html>)와 Samsung Hot Chips 35 슬라이드 p.16~18(<https://www.hc2023.hotchips.org/assets/program/conference/day1/PIM/23_HC35_PIM_PNM_Samsung_final.pdf>)이다.

### 10.1 축별 비교

| 축 | SYCL 2020 | 조항에 주는 것 |
|---|---|---|
| S 자원 범위 | platform은 백엔드 하나와 연관되고, context는 한 platform의 디바이스 집합에 대한 런타임 상태다. USM 할당은 context 하나에 바인딩된다 | D1-S1과 같은 구조(큐는 디바이스와 context에 바인딩됨) |
| O 순서 | 기본은 의존성 정보에 따른 비순차 실행이고(§3.7.1.2), `in_order` 속성은 같은 큐의 직전 커맨드에 대한 암묵적 의존성을 더하되 다른 큐에 제출된 커맨드와의 순서는 보장하지 않는다(§4.6.5.5) | 기본 순서가 다른 다섯째 플랫폼. `in_order`는 완료 순서(D1-O3)에 해당 |
| C 완료 | `event::wait`는 그 event와 의존 event에 연관된 커맨드가 모두 완료될 때까지 대기하고(§4.6.6.2), `command_execution_status`의 `complete`는 `wait`와 같은 동기화다 | D1-C4의 조기 반환을 허용하지 않는 측 |
| E 제출 | `queue::submit`은 커맨드 그룹 함수 객체를 호출 스레드에서 동기 실행하고 커맨드 그룹은 비동기 실행으로 스케줄링한다. 호스트 스레드가 완료를 기다리기 전에는 시작이 보장되지 않는다(§3.8.3.4) | D1-E2의 둘째 반례(OpenCL과 같은 함정) |
| M 가시성 | 메모리 일관성 모델은 C++ core language의 모델을 기반으로 하며, 호스트와 SYCL 디바이스 사이 및 같은 context의 SYCL 디바이스 사이의 일관성은 대기 같은 호스트 응용 프로그램의 라이브러리 호출로 보장할 수 있다(§3.8.3) | D1-O5·M3의 고정 규칙과 충돌하지 않음 |
| Q capability | `device::has(aspect)`로 선택 기능을 조회하고(§4.6.4.5), 없는 기능을 사용하면 `errc::feature_not_supported`를 동기 예외로 던진다. `aspect::custom`은 고정 기능만 노출하는 가속기다 | capability 조회와 `UNSUPPORTED_CAPABILITY`의 선례. 고정 기능 PIM 디바이스의 선례 |
| 오류 | 비동기 오류는 `wait_and_throw`, `throw_asynchronous`, 큐·context 소멸 때에만 `async_handler`로 전달된다 | 비동기 오류 보고 시점을 정해야 한다는 선례(관측 가능성 조사 OBS-2) |
| 관측 | `enable_profiling`은 `aspect::queue_profiling`이 있어야 하고, 타임스탬프는 구현 정의 timebase 기준 64비트 나노초다(§4.6.6.5) | 타임스탬프 선택 기능과 timebase 표기의 선례 |
| 확장 | `sycl::ext::<vendorstring>` 이름공간은 확장용으로 예약된다(지침이며 적합성 요건은 아님) | Samsung의 `ext::samsung::` 표기의 근거 |

### 10.2 Samsung PIM-SYCL과 소프트웨어 스택

Hot Chips 35 p.17은 SYCL을 C++ template 기반으로 CPU·GPU·NPU·FPGA를 지원하는 프로그래밍 모델로 소개하며, PIM GEMV도 표준 SYCL 큐의 `submit`에 커맨드 그룹으로 제출하는 예를 보인다.
이 커맨드 그룹 함수는 `ext::samsung::pim_handler`를 인자로 하고, 행렬 `M`과 입력 벡터 `X`를 `sycl::read_only`로, 출력 `Y`를 `sycl::write_only`와 `sycl::property::no_init` 속성으로 지정한 `ext::samsung::pim_accessor`로 선언한 뒤 handler의 `gemv(accY, accX, accM)`을 호출한다.
PIM GEMV는 표준 SYCL 큐에 제조사 handler로 제출하는 고정 연산이며, 피연산자를 접근 모드 태그(read_only, write_only)와 no_init 속성을 지정한 accessor로 선언하므로 SYCL 런타임이 의존성과 데이터 이동을 정한다.

PIM에서 실행할 연산을 정하는 위치는 SYCL 예와 p.16의 AI 소프트웨어 스택에서 다르며, SYCL 예에서는 응용 프로그램이 handler의 `gemv`를 직접 호출해 정하는 반면 AI 소프트웨어 스택에서는 컴파일러와 런타임이 정한다.
p.16은 이 스택을 operator 수준 최적화를 담당하는 PIM Runtime Library와 graph 수준 최적화를 담당하는 PIM AI Compiler로 구분한다.
PIM AI Compiler의 Labeling Op. 최적화가 PIM에서 실행할 연산을 표시하며, 실행 시점에는 런타임이 tensor마다 ATen, PIM Runtime Library, ROCm 라이브러리 가운데 적합한 라이브러리를 선택한다.

p.18은 Samsung이 향후 구성(To be)으로 제시한 PIM·PNM·CXL용 소프트웨어 OneMCC(Memory Coupled-Computing)를 보인다.
AI 추론·학습 블록에서는 UDLC(Universal Deep Learning Compiler)와 UDLR(Universal Deep Learning Runtime)의 최하단에 각각 MCC Back-end(PIM, PNM, CXL)와 MCC Runtime(PIM, PNM, CXL)이 위치한다.
이와 나란히 배치된 일반 프로그래밍 모델(SYCL, OpenACC/MP) 블록에서도 SYCL Compiler와 SYCL Runtime이 각각 MCC Backend와 MCC Runtime을 포함하므로, 두 블록 모두 PIM·PNM·CXL 접근에 MCC 요소를 사용한다.
커널 수준 드라이버(System S/W) 블록은 최상단의 MCC Device Virtual Interface 아래에 MCC Core Driver와 PIM·PNM·CXL 드라이버를 배치한다.

### 10.3 조항에 대한 영향

- D1-O1(디스패치 순서 기본): 유지하며, 다섯 플랫폼의 기본 순서는 서로 다르다(SYCL은 의존성 기반 비순차).
- D1-E2(flush 불필요): 유지하며, SYCL §3.8.3.4가 OpenCL §5.16과 같은 함정을 가지므로 근거가 하나 늘어난다.
- D1-C4(조기 반환): SYCL도 완료 뒤에만 반환하며, 대기는 완료 뒤에만 반환하도록 정한다.
- capability: SYCL의 aspect와 `feature_not_supported`가 선례이고, `aspect::custom`은 고정 기능 PIM 디바이스를 나타내는 선례다.
- 오류 보고 시점: SYCL처럼 비동기 오류가 전달되는 시점을 정하며, 그 시점은 폴트 뒤 이후 커맨드를 실행하지 않고 대기자에게 오류를 전달할 때다.
