# PIM 디바이스의 실행 방식과 HAL 요구사항

| Version | Date | Changes |
| --- | --- | --- |
| v0 | 2026.12.08 | Initial Release |

## 1\. PIM 디바이스의 형태와 연결

Samsung HBM-PIM, SK hynix GDDR6-AiM, UPMEM PIM은 각각 GPU 패키지, PCIe 카드, DIMM 형태로 호스트 시스템에 연결되며, 연산을 시작시키는 단위에 따라 두 부류로 나뉜다.
HBM-PIM과 GDDR6-AiM은 DRAM 커맨드 하나로 뱅크 옆 연산 유닛의 연산 하나를 실행하는 반면 [1], [3], UPMEM은 메모리 칩 안의 DPU가 호스트가 적재한 프로그램을 실행하고 호스트는 프로그램 적재, 실행 시작과 데이터 전송을 지시한다 [5].

### 1.1 형태별 연결 구조

PIM 디바이스의 형태에 따라 메모리 인터페이스와 DRAM 커맨드를 전송하는 구성 요소가 달라지며, GPU 패키지인 HBM-PIM에서는 GPU의 메모리 컨트롤러가, PCIe 카드인 GDDR6-AiM에서는 FPGA의 AiM controller가 이 커맨드를 전송한다.

#### **1.1.1 DIMM**

DIMM 형태의 PIM 디바이스는 호스트 CPU의 메모리 채널에 장착되고, 호스트 CPU는 메모리 컨트롤러를 거쳐 PIM 메모리에 접근한다 [5], [6].

호스트 CPU의 load·store에 의한 실행

호스트 CPU가 DIMM의 PIM 메모리를 직접 제어하는 구성에서는 CPU의 load·store 명령어가 메모리 컨트롤러에서 표준 DRAM 커맨드로 변환되어 PIM 명령어를 하나씩 실행시킨다 [1].
HBM2로 설명된 이 구조를 DDR, LPDDR, GDDR 같은 다른 DRAM으로 확장하는 방안은 향후 제안으로 제시되지만 [1], 공개 자료를 기준으로 DIMM에서 이 구성을 사용하는 제품화된 솔루션은 현재 없는 것으로 확인된다.

DPU의 프로그램 실행

DIMM 형태는 메모리 칩 안의 코어가 프로그램을 실행하고 호스트 CPU가 프로그램 적재, 실행 시작과 데이터 전송을 지시하는 구성으로도 구현된다 [5].
대표적인 예인 UPMEM 모듈은 PIM 칩 여러 개를 탑재한 표준 DDR4-2400 DIMM이지만 [5], 일반 DIMM과 한 메모리 채널에 혼합해 장착할 수는 없다 [6].
모든 모듈의 DPU는 호스트 CPU의 병렬 코프로세서로 동작하며 [5], 호스트 CPU는 MRAM에는 DDR4 인터페이스로, WRAM과 IRAM에는 control interface로 접근한다 [6].
DPU는 캐시를 갖지 않아 프로그래머가 호스트 메모리와 MRAM 사이의 데이터 이동과 두 사본의 일관성을 직접 관리해야 하며 [5], 호스트 CPU가 MRAM 매핑에 적용하는 캐시 속성은 공개 자료에 명시되지 않는다.

#### **1.1.2 GPU 패키지**

GPU 패키지 형태의 PIM 디바이스는 xPU와 같은 패키지의 HBM 자리에 배치되어 실리콘 인터포저로 호스트 프로세서와 연결되며, 둘이 한 패키지 안에서 SiP(System-in-Package)를 이룬다 [1].
PIM-HBM은 HBM2와 같은 물리 치수의 drop-in replacement로 설계되어 호스트 프로세서가 보는 DRAM timing parameter가 기존 HBM2와 같으며 [1], 대표적인 예로 Samsung이 공개한 HBM-PIM 시스템은 HBM-PIM cube 4개(24 GB)를 AMD MI100 GPU에 탑재해 사용한다 [2].
이 형태에서는 GPU 커널이 발생시키는 메모리 요청이 xPU의 메모리 컨트롤러에서 표준 DRAM 커맨드가 되어 PIM 명령어를 실행시킨다 [1].

#### **1.1.3 PCIe 카드**

PCIe 카드 형태의 PIM 디바이스는 카드 위의 컨트롤러가 호스트의 요청을 받아 DRAM 커맨드로 변환해 사용하며, 대표적인 형태인 GDDR6-AiM 평가 보드의 경우 FPGA에 AiM subsystem을 구현하고, PCIe로 x86 호스트에 연결되어 사용된다 [3], [4].
호스트와 AiM 디바이스 사이에서 AiM subsystem은 AiM DMA, multicasting interconnect, AiM controller로 구성되어 연결을 담당하며, 호스트에서 생성해 QDMA로 전송한 ISR 명령어 스트림을 ISR FSM으로 처리한다 [3].
공개된 기술문서를 기준으로, AiM 메모리 할당기는 AiM 메모리와 호스트 DRAM에서 버퍼를 할당하고, 프로세스마다 각 버퍼의 가상 주소를 관리하지만 [4], AiM 카드 메모리를 호스트 주소 공간에 매핑하는 방법과 그 매핑의 캐시 속성은 명시되지 않는다.
AiM 채널 8개를 2 Gb/s/pin으로 동작시킨 구성은 실측 실행 시간이 공개되지만 [3], AiM을 16 Gb/s/pin 메모리 채널에 직접 배치한 구성은 성능 분석 모델의 추정값으로만 공개된다 [3].

### 1.2 제품별 요약

Samsung HBM-PIM에서는 GPU의 메모리 컨트롤러가, SK hynix GDDR6-AiM에서는 FPGA의 AiM controller가 DRAM 커맨드를 전송해 연산 유닛을 동작시키고, UPMEM에서는 DPU가 호스트가 적재한 프로그램을 실행한다(표 1).

표 1. 제품별 형태와 PIM 연산의 실행 경로

| 제품 | 형태 | PIM 연산을 발생시키는 구성 요소 | PIM 연산의 실행 경로 | 호스트가 주소로 지정하는 대상 | 캐시와 가시성 |
| --- | --- | --- | --- | --- | --- |
| Samsung HBM-PIM | GPU 패키지 | GPU의 메모리 컨트롤러 | GPU 커널의 load·store가 HBM 메모리 컨트롤러에서 표준 DRAM 커맨드가 된다 [1] | PIM 메모리 영역과 예약 주소에 매핑된 PIM 레지스터 [1] | - |
| SK hynix GDDR6-AiM | PCIe 카드 | FPGA의 AiM controller | 호스트가 전송한 ISR 명령어를 FPGA의 AiM DMA와 AiM controller가 AiM 커맨드와 DRAM 커맨드로 변환한다 [3] | AiM 메모리, AiM DMA의 512 KB GPR, ISR 명령어 스트림 [3], [4] | 공개 자료에 명시되지 않는다 |
| UPMEM | DIMM | DPU | DPU가 적재된 프로그램을 실행하고, 호스트는 DPU 집합의 적재, 시작, 전송을 지시한다 [5], [6] | DPU 프로그램의 MRAM 변수와 WRAM 변수를 심볼 이름과 오프셋으로 지정한다 [6] | DPU는 캐시를 갖지 않으며 [5], 호스트 측 캐시 속성은 공개 자료에 명시되지 않는다 |

## 2\. 제조사별 실행 방식

Samsung HBM-PIM과 SK hynix GDDR6-AiM은 DRAM 커맨드로 뱅크 옆 연산 유닛을 동작시키고, UPMEM은 호스트가 적재한 프로그램을 메모리 칩 안의 DPU가 실행한다.

### 2.1 Samsung HBM-PIM

Samsung HBM-PIM은 자료에 따라 PIM-HBM [1] 또는 HBM-PIM [2]으로 불리며, HBM2 DRAM die의 뱅크 I/O 경계에 PIM 실행 유닛(PIM execution unit)을 배치하고 호스트 프로세서가 전송한 표준 DRAM 커맨드로 그 유닛의 명령어를 실행한다 [1].

#### **2.1.1 구성과 PIM 실행 유닛 배치**

채널과 뱅크

HBM2의 pseudo channel(pCH) 하나는 뱅크 4개로 이루어진 뱅크 그룹 4개로 구성된다 [1].
8-Hi HBM2 stack은 DRAM die마다 64비트 채널 2개를 제공해 총 pCH 16개를 구성하며 [1], 제작된 디바이스는 PIM-DRAM die와 DRAM die를 적층한 6 GB 구성이다 [1], [2].
디바이스 하나는 pCH 16개를, pCH 하나는 뱅크 16개를 가지며, timing parameter는 HBM2와 같다 [1].

PIM 실행 유닛

PIM 실행 유닛 하나는 두 뱅크(EVEN BANK와 ODD BANK) 사이에 배치된다 [1].
PIM 실행 유닛은 16-wide SIMD FPU(FP16 곱셈기 16개와 FP16 덧셈기 16개), 레지스터 파일, 컨트롤러로 구성된다 [1].

레지스터 파일

PIM 실행 유닛 하나에 있는 CRF, GRF, SRF는 PIM 모드 레지스터, 설정 레지스터와 함께 예약 메모리 주소에 매핑되며, 세 레지스터 파일은 담는 값이 서로 다르다(표 2) [1].

표 2. HBM-PIM PIM 실행 유닛의 레지스터 파일

| 항목 | CRF | GRF | SRF |
| --- | --- | --- | --- |
| 담는 값 | PIM 명령어(명령어 버퍼) | 피연산자와 결과(GRF_A, GRF_B) | 피연산자로 공급되는 scalar 값 |

#### **2.1.2 명령어와 자료형**

PIM 실행 유닛이 실행하는 명령어 9개는 모두 32비트 RISC 형식이며, ADD, MUL, MAD, MAC은 산술 명령어, MOV와 FILL은 데이터 이동 명령어, NOP, JUMP, EXIT는 흐름 제어 명령어로 분류된다 [1].
산술 명령어는 GRF, SRF, 뱅크에서 source 피연산자를 입력받으며, 이 가운데 MAC은 결과를 GRF_B에 저장한다 [1].
MOV의 destination은 GRF와 SRF로 한정된다 [1].
JUMP는 미리 정한 반복 횟수만큼 명령어 구간을 반복하며, 별도의 연산 cycle을 사용하지 않는다 [1].
PIM 명령어는 뱅크 피연산자의 주소를 갖지 않으며, 현재 열린 로우와 그 명령어를 실행시킨 컬럼 커맨드의 컬럼 주소가 뱅크 피연산자를 정한다 [1].

자료형

PIM 실행 유닛은 FP16 MAC 유닛을 사용한다 [1].
PIM 실행 유닛은 덧셈기로 FP16 덧셈기만 탑재하고 MAC의 destination인 GRF_B 레지스터는 lane 16개에 256비트를 가지므로, MAC의 lane별 누산값은 FP16 형식으로 GRF_B에 남는다 [1].
제작된 디바이스의 FP16 이외 자료형 실행은 공개 자료에 명시되지 않는다.
Samsung이 이후 공개한 LPDDR 기반 PIM은 지원 자료형을 확장해, Hot Chips 35의 LPDDR-PIM은 FP16 곱셈과 FP32 누산, INT8 연산을 지원한다 [2].

#### **2.1.3 DRAM 커맨드에 의한 실행과 모드 전환**

HBM-PIM의 동작 모드는 SB(single bank) 모드와 AB(all bank) 모드, AB-PIM 모드의 세 가지다 [1].
같은 컬럼 커맨드(RD, WR)도 모드에 따라 다른 동작을 발생시키며, 모드 사이의 전환에는 정해진 커맨드 열이나 레지스터 설정이 사용된다(표 3) [1].

표 3. HBM-PIM의 동작 모드

| 전환 | 호스트의 동작 | 전환 뒤 컬럼 커맨드(RD, WR)의 동작 |
| --- | --- | --- |
| SB → AB | PIM_CONF 영역의 지정 주소인 뱅크 0, 1, 8, 9의 로우 0x27ff에 ACT·PRE 커맨드 열을 전송한다 | 모든 뱅크에 lock-step으로 접근한다 |
| AB → AB-PIM | PIM_OP_MODE 레지스터를 1로 설정한다 | CRF에서 CRF PC가 가리키는 명령어를 실행시키고 CRF PC를 증가시킨다 |
| AB-PIM → AB | PIM_OP_MODE 레지스터를 0으로 설정한다 | AB 모드의 동작으로 복귀한다 |
| AB → SB | 뱅크 0, 1의 로우 0x2fff에 ACT·PRE를 전송한다 | 표준 DRAM과 같이 BA·BG가 가리키는 뱅크 하나에 접근한다 |

AB-PIM 모드에서 RD 커맨드는 PIM 명령어를 실행시킨다 [1].
RD 커맨드 하나가 모든 뱅크의 IOSA에서 함께 읽어 오는 피연산자는 그 커맨드의 컬럼 주소가 가리키는 뱅크당 256비트다 [1].
모드 전환에 소요되는 시간은 공개 자료에 명시되지 않는다.

PIM 명령어 실행의 커맨드 절차

호스트 프로세서는 다음 순서로 동작 모드를 전환하며 PIM 명령어를 실행시킨다 [1].

1. PIM_CONF 영역의 지정 주소에 ACT·PRE 커맨드를 전송해 동작 모드를 SB 모드에서 AB 모드로 전환한다.
2. PIM_OP_MODE 레지스터를 1로 설정해 동작 모드를 AB-PIM 모드로 전환한다.
3. 피연산자가 있는 로우를 열고 컬럼 커맨드를 전송해 CRF의 명령어를 차례로 실행시킨다.
4. PIM_OP_MODE 레지스터를 0으로 설정해 동작 모드를 AB 모드로 복귀시킨다.
5. 뱅크 0, 1의 로우 0x2fff에 ACT·PRE 커맨드를 전송해 동작 모드를 SB 모드로 복귀시킨다.

#### **2.1.4 커맨드 순서와 완료**

커맨드 순서

PIM 연산은 DRAM 커맨드 하나에 결합되어 결정적인 timing으로 실행된다 [1].
PIM microkernel이 올바르게 동작하기 위한 조건은 DRAM 커맨드가 프로그래머가 의도한 순서 그대로 디바이스에 도착하는 것이다 [1].

다른 메모리 요청의 처리

AB 모드는 컬럼 커맨드로 모든 뱅크에 접근하고, AB-PIM 모드는 컬럼 커맨드로 PIM 명령어를 실행한다 [1].
따라서 동작 모드가 AB나 AB-PIM 모드인 동안에는 다른 메모리 요청의 RD·WR 커맨드도 모든 뱅크에 대한 접근이나 PIM 명령어 실행으로 처리되지만, 이러한 요청을 차단하는 디바이스 측 하드웨어 메커니즘은 공개 자료에 명시되지 않는다.
현재 PIM-HBM에서는 system ECC가 비활성화된다 [1].

완료

디바이스가 PIM 연산의 완료를 통지하는 플래그, 인터럽트, 상태 레지스터는 공개 자료에 명시되지 않는다.

#### **2.1.5 소프트웨어 스택**

HBM-PIM의 소프트웨어 스택은 디바이스 드라이버, PIM BLAS, PIM runtime으로 구성되고 PIM runtime은 preprocessor, memory manager, executor를 포함한다 [1].

Samsung의 PIM 소프트웨어 스택에서 runtime은 주어진 tensor마다 사용할 library를 선택하며, 최적화는 PIM Runtime Library가 연산자 수준에서, PIM AI Compiler가 그래프 수준에서 수행한다 [2].
PIM-SYCL 예에서 응용 프로그램은 행렬과 입력 벡터를 read_only accessor로, 출력 벡터를 write_only와 no_init 속성의 accessor로 선언한 뒤, Samsung 확장의 pim_handler가 제공하는 gemv 함수로 PIM GEMV를 SYCL 큐에 제출한다 [2].

### 2.2 SK hynix GDDR6-AiM

GDDR6-AiM은 GDDR6 DRAM의 각 뱅크 옆에 processing unit(PU)을 배치하고, GDDR6 커맨드 집합에 추가한 AiM 커맨드로 PU를 동작시킨다 [3], [4].

#### **2.2.1 구성과 PU**

die마다 PU 16개가 뱅크 16개 옆에 하나씩 배치되어 뱅크의 DRAM cell과 Global Buffer(GB)에서 피연산자를 공급받으며, GB는 PERI 회로 양측에 배치되고 그 크기는 2 kB다 [3].
4 Gb die 2개가 8 Gb AiM package 하나를 구성하며 [3], AiM 칩은 x16 모드의 채널 2개를 제공하고 PU를 die당 16개, 칩당 32개 갖는다 [3].
PU 하나는 accumulator를 포함하며, 16 Gb/s 동작에서 1 GHz로 동작한다 [3].
PU는 BF16 가중치와 BF16 벡터 원소를 입력받아 곱셈-누산한다 [3].
MAC_REG와 AF_REG는 각각 MAC 결과와 활성화 함수 결과를 저장하는 latch 집합이며, 응용 프로그램은 이 집합에 저장된 값에 나중에 접근할 수 있다 [3].

#### **2.2.2 AiM 커맨드**

GDDR6와 같은 커맨드 집합을 지원하는 AiM에는 뱅크 활성화, 연산, 데이터 이동을 위한 AiM 커맨드가 추가로 정의되며, AiM 커맨드마다 데이터를 읽는 곳과 기록하는 곳, 동작하는 뱅크가 정해지고 일부 커맨드는 특수 mode register 설정을 거쳐야 인식된다(표 4) [3], [4].

표 4. GDDR6-AiM의 AiM 커맨드

| 커맨드 | 읽는 곳 → 기록하는 곳 | 동작하는 뱅크 | 특수 mode register 설정 |
| --- | --- | --- | --- |
| WRGB | 입력 데이터 → GB | 해당 없음 | 필요 |
| WRBIAS | 입력 데이터(bias) → MAC 결과 레지스터 | 공개 자료에 명시되지 않는다 | 필요 |
| RDMAC | MAC 결과 레지스터 → 출력 | 공개 자료에 명시되지 않는다 | 필요 |
| RDAF | 활성화 함수 결과 레지스터 → 출력 | 공개 자료에 명시되지 않는다 | 필요 |
| WRBK | 기록 데이터 → 뱅크 | 활성화된 모든 뱅크(동시 기록) | 불필요 |
| RDCP | 뱅크 → GB(복사) | 뱅크 하나 | 불필요 |
| WRCP | GB → 뱅크(복사) | 뱅크 하나 | 불필요 |
| EWMUL | -(element-wise 곱셈) | 공개 자료에 명시되지 않는다 | 불필요 |
| MACSB, MAC4B, MACAB | 활성화된 로우의 가중치와 GB의 벡터 → MAC_REG(곱셈-누산) | 뱅크 1개, 4개, 16개 | 불필요 |
| AF | MAC 결과 → AF_REG(활성화 함수 계산) | 모든 뱅크 | 불필요 |
| ACT4, ACT16 | 해당 없음(뱅크 활성화) | 뱅크 4개, 16개(동시 활성화) | 불필요 |
| ACTAF4, ACTAF16 | 해당 없음(활성화 함수 LUT를 담은 로우의 활성화) | 뱅크 4개, 16개(동시 활성화) | 불필요 |

AiM 커맨드 가운데 WRGB, WRBIAS, RDMAC, RDAF는 특수 mode register 설정을 거친 뒤에만 인식된다 [3].
이 네 커맨드는 입력을 기록하거나 결과를 출력하는 용도로 사용된다 [3].

MAC 실행 절차

AiM controller가 MAC을 실행할 때 DRAM 커맨드에는 다음 제약이 적용된다 [3].

- 컬럼 지정: MAC 커맨드마다 컬럼 주소가 지정되며, PU는 활성화된 로우의 그 컬럼에서 가중치를, GB의 같은 컬럼에서 벡터를 공급받아 곱셈-누산한다.
- 횟수: 로우 하나에 대한 MAC 커맨드의 수는 로우당 컬럼 주소 수인 64개까지다.

MAC 커맨드 하나는 뱅크마다 컬럼 하나(32 B)에 담긴 BF16 가중치 16개와 BF16 벡터 원소 16개를 곱해 더한다 [3].
벡터를 GB에서 공급받는 MAC에서 MACAB, MAC4B, MACSB는 각각 PU 16개, 4개, 1개를 동작시킨다 [3].
AiM 커맨드 가운데 ACT16은 뱅크 16개를 함께 활성화하고, RDCP와 WRCP는 로우 하나 분량의 2 kB를 각각 뱅크에서 GB로, GB에서 뱅크로 복사한다 [3].
AF 커맨드는 선형 보간으로 활성화 함수를 계산하며, ACTAF 커맨드는 그 함수의 LUT 로우를 활성화한다 [3].

#### **2.2.3 호스트 명령어 스트림의 전달 경로**

AiM 커널 디바이스 드라이버는 메모리 할당기와 AiM Instruction Dispatcher를 담당하고, AiM 런타임 라이브러리는 메모리 관리와 함께 AiM DMA가 처리할 ISR 명령어 스트림의 생성을 담당한다 [3].
AiM의 행렬-벡터 곱은 호스트에서 준비한 ISR 명령어 스트림이 FPGA의 AiM subsystem을 거쳐 AiM 디바이스의 연산으로 이어지기까지 다음 순서로 진행된다 [3].

- 준비: 런타임 라이브러리가 프레임워크에서 전달된 가중치 행렬을 재구성해 AiM에 저장하고, 그 가중치 행렬 정보로 ISR 명령어 스트림을 생성한다.
- 호출과 전송: 프레임워크가 DNN 모델을 런타임 라이브러리에 정의된 AiM OP로 변환해 호출한 뒤, 호스트가 ISR 명령어 스트림을 QDMA로 AiM DMA에 전송한다.
- 확장과 분배: AiM DMA가 ISR 명령어 스트림을 해석해 AiM packet을 생성하고, multicasting interconnect가 이 packet을 AiM controller에 전송하거나 broadcast한다.
- 실행: AiM controller가 자신의 상태에 따라 AiM packet을 AiM 커맨드로 변환하면, AiM 디바이스가 그 커맨드로 연산을 실행한다.

ISR 명령어 하나는 AiM 커맨드 최대 64개로 확장되며 [4], 예를 들어 ISR_MAC_ABK 명령어 하나는 AiM DMA에서 MAC_ABK packet 64개가 된다 [3].
런타임 라이브러리는 가중치 행렬의 tile 분할(CreateAiMLinearOp)과 ISR 명령어 스트림 생성을 응용 프로그램 초기화 때 한 번만 수행하고, RunAiMLinearOp 호출과 DMA 전송을 추론마다 수행한다 [4].
호스트의 AXI 연산은 AiM DMA의 operations engine에서 해석되어 메모리 요청과 AiM 요청으로 나뉘며, 메모리 요청은 메모리로 직접 전달되고 AiM 요청만 ISR FSM으로 전송되어 하위 AiM 요청 스트림으로 확장된다 [3].
512 KB SRAM으로 동작하는 AiM DMA의 GPR에는 다음 계층의 벡터로 사용될 활성화 결과와 GEMV 중 여러 번 다시 기록되는 bias가 저장되며, 온도 같은 진단 데이터도 GPR에 기록된다 [3].
multicasting interconnect는 unicast, multicast, broadcast 방식으로 AiM controller에 AiM packet을 분배한다 [3].
AiM controller는 자신의 상태에 따라 AiM 커맨드를 생성하고 [3], FR-FCFS arbiter로 로우 활성화를 줄이도록 메모리 요청의 순서를 변경하되 AiM 요청은 항상 제출 순서대로 스케줄한다 [3].
이와 같이 순서가 변경된 DRAM read 트랜잭션은 AiM DMA의 선택 블록인 Response Ordering Engine이 원래 순서로 복원한다 [3].
호스트가 ISR 명령어 스트림의 완료를 확인하는 수단은 공개 자료에 명시되지 않으며, 일반 DRAM read·write, refresh, AiM 커맨드 사이의 스케줄링 알고리즘은 향후 연구 주제로 제시된다 [3].

### 2.3 UPMEM

UPMEM PIM 시스템은 DDR4 DIMM의 DRAM 뱅크마다 범용 in-order 코어인 DPU를 하나씩 배치하고, 호스트 CPU가 DPU에 프로그램을 적재해 실행시킨다 [5].

#### **2.3.1 구성과 메모리**

PIM 칩 하나는 DPU 8개를 가지며 [5], DPU는 랭크 단위로 그룹화되어 UPMEM DIMM의 랭크 하나가 DPU 64개를 제공한다 [6].
DPU는 multithreaded in-order 방식으로 32비트 RISC 명령어를 실행하며 [5], v1A DPU는 350 MHz에서 tasklet을 최대 24개, v1B DPU는 400 MHz에서 최대 16개 실행한다 [6].
DPU는 부동소수점 ALU를 갖지 않아 runtime library가 부동소수점 연산을 소프트웨어로 수행한다 [5].
32비트 곱셈은 DPU에 32 × 32비트 곱셈기도 없어 mul_step 명령어로 수행되며, 피연산자 값에 따라 32비트 곱셈과 나눗셈에는 최대 32 cycle이 소요된다 [5].
DPU 하나는 MRAM, WRAM, IRAM 세 메모리를 갖고, 호스트 CPU와 DPU는 메모리마다 다른 경로로 접근한다(표 5) [5], [6].

표 5. UPMEM DPU의 메모리

| 메모리 | 크기 | 호스트 CPU의 접근 | DPU의 접근 |
| --- | --- | --- | --- |
| MRAM | 64 MB | DDR4 인터페이스 | ldma·sdma 명령어로 WRAM과 주고받고, ldmai 명령어로 IRAM에 명령어를 적재한다 |
| WRAM | v1A 65,536 B, v1B 63,488 B | control interface | 8·16·32·64비트 load·store 명령어 |
| IRAM | v1A 명령어 4,096개, v1B 명령어 3,968개 | control interface | DMA로 MRAM에서 명령어를 공급받는다 |

세 메모리는 서로 다른 주소 공간을 갖고 [6], DPU는 캐시를 갖지 않으며 프로그래머가 MRAM과 WRAM 사이의 데이터 이동을 명시적으로 관리한다 [5].
DMA 전송은 64비트 단위로 정렬되고 크기는 8~2,048 B이며, DMA 명령어를 실행한 thread는 전송이 완료될 때까지 정지한다 [6].

#### **2.3.2 프로그램 적재, 시작과 완료**

호스트 응용 프로그램이 DPU 프로그램을 실행할 때 DPU 집합에 적용하는 호출과 그 효과는 할당부터 해제까지 다음 순서를 따른다 [6].

1. 할당(dpu_alloc): 지정한 수의 DPU로 DPU 집합이 구성되며, 그 수를 할당할 수 없으면 DPU 집합 대신 오류가 반환된다.
2. 프로그램 적재(dpu_load): DPU 집합의 모든 DPU가 같은 프로그램을 보유한다.
3. 입력 기록(dpu_broadcast_to 또는 dpu_push_xfer): 입력이 DPU 프로그램의 MRAM 변수나 WRAM 변수에 기록된다.
4. 부팅(dpu_launch): DPU 집합의 모든 DPU가 부팅되어 적재된 프로그램을 실행한다.
5. 결과 읽기(dpu_copy_from 또는 dpu_push_xfer): 호스트 응용 프로그램이 DPU 프로그램의 결과를 읽어 온다.
6. 해제(dpu_free): DPU 집합이 해제된다.

dpu_launch의 호출 모드는 완료 확인 방법을 정하며, DPU_SYNCHRONOUS 호출은 요청한 DPU의 실행 종료나 오류 발생까지 응용 프로그램을 대기시키고 DPU_ASYNCHRONOUS 호출은 즉시 반환되어 응용 프로그램이 dpu_status나 dpu_sync로 DPU 상태를 확인한다 [6].
dpu_sync는 DPU 집합의 모든 랭크가 모든 비동기 연산을 마칠 때까지 기다리며 [6], DPU가 fault로 정지하면 host API는 fault 상태만 보고하고 원인은 보고하지 않는다 [6].
적재한 프로그램은 DPU 메모리에 남으며, 응용 프로그램은 같은 프로그램을 여러 번 부팅할 수 있다 [6].
부팅은 자원의 일부만 초기화하며, runtime library는 재부팅 때 mutex와 semaphore·barrier counter를 초기값으로 복원하지 않는다 [6].
DPU 프로그램은 tasklet이라 부르는 software thread로 SPMD 방식에 따라 실행되고 tasklet 수는 compile 시점에 정해지며 [5], 서로 다른 DPU의 tasklet은 메모리와 직접 통신 경로를 공유하지 않는다 [5].

#### **2.3.3 호스트 전송과 DPU 사이의 데이터 이동**

호스트 전송의 대상이 될 수 있는 DPU 프로그램 변수는 `__mram`이나 `__mram_noinit` 속성의 MRAM 변수와 `__host` 속성의 WRAM 변수로 한정되며, 호스트 전송 함수는 이 변수를 심볼 이름과 오프셋으로 지정한다 [6].
dpu_broadcast_to는 같은 버퍼를 DPU 집합의 모든 DPU에 복사하고, dpu_prepare_xfer로 DPU마다 버퍼를 지정하면 dpu_push_xfer가 한 번의 전송으로 DPU마다 다른 버퍼를 이동시킨다 [6].
호스트 전송은 모든 MRAM 뱅크의 버퍼 크기가 같으면 병렬로, 다르면 뱅크 하나씩 차례로 수행되며 [5], MRAM·IRAM 주소와 길이는 8 B에, WRAM 주소와 길이는 4 B에 정렬되어야 한다 [6].
SDK의 전송 함수는 내부에서 transposition library를 호출해 데이터 배치를 변환하며, 이 변환은 호스트 메모리가 연속된 8비트 워드를 연속된 DRAM 칩에 배치하는 반면 PIM 메모리는 64비트 워드 전체를 MRAM 뱅크 하나에 배치해야 하기 때문에 필요하다 [5].
DPU 사이의 데이터는 호스트 CPU가 한 DPU의 결과를 읽어 와 다른 DPU로 복사하는 방식으로만 이동하며, DPU끼리 직접 통신하는 경로는 제공되지 않는다 [5].

DPU 실행과 호스트 전송의 상호 배제

같은 MRAM 뱅크에 호스트 CPU와 DPU가 동시에 접근할 수는 없으며 [5], v1B DPU의 하드웨어 확장을 사용하는 SDK API도 DPU 실행 중에는 WRAM 접근만 허용하고 MRAM 접근은 허용하지 않는다 [6].
호스트와 DPU 사이에서 MRAM 접근을 전환하는 하드웨어 메커니즘과 그 단위는 공개 자료에 명시되지 않는다.
DPU 하나는 한 시점에 프로그램 실행과 호스트 통신 가운데 한 동작만 진행하므로, dpu_launch 다음에 호출한 dpu_push_xfer의 데이터 전송은 DPU 실행이 종료된 뒤에 시작된다 [6].
비동기 모드에서도 두 호출은 랭크마다 순서대로 처리되므로, 전송과 실행이 겹치는 경우는 서로 다른 랭크 사이로 한정된다 [6].
랭크 접근의 보호 범위는 커널 드라이버의 모드에 따라 달라, safe mode에서는 모든 랭크 접근이 드라이버를 거쳐 다른 응용 프로그램으로부터 보호되지만 performance mode에서는 여러 랭크를 포함할 수 있는 region 전체가 응용 프로그램에 mmap된다 [6].

## 3\. GEMV·GEMM 실행 특성과 배치·실행 제약

### 3.1 GEMV의 실행 구조

GEMV는 M×K 행렬 A와 길이 K 벡터 x로 길이 M 벡터 y = A·x를 계산하며, GDDR6-AiM과 UPMEM의 GEMV는 가중치 A를 연산 유닛이 연결된 DRAM 뱅크에 배치하고 입력 x를 연산 유닛 측으로 전송한다 [3], [5].
예를 들어 M = K = 4096인 FP16 GEMV에서 A는 33,554,432 B(= 4096 × 4096 × 2 B)를, x와 y는 각각 8,192 B(= 4096 × 2 B)를 차지한다.

HBM-PIM

HBM-PIM의 GEMV는 TensorFlow의 PIM custom op가 PIM BLAS 함수를 거쳐 PIM 커널을 호출하는 경로로 실행된다 [1].
GEMV microkernel은 MAC 명령어, 이를 반복시키는 JUMP 명령어, EXIT 명령어로 이루어지며, MAC의 뱅크 피연산자 컬럼 주소는 호스트의 GEMV 커널이 전송하는 컬럼 RD 커맨드가 정한다 [1].

GDDR6-AiM

GDDR6-AiM의 행렬-벡터 곱은 가중치 행렬을 tile로 나누어 실행되며, tile 하나의 ISR 명령어는 GB와 MAC 결과 레지스터를 채우는 명령어, MAC을 실행하는 명령어, 결과를 출력하는 명령어의 순서로 AiM subsystem에 전달된다 [3], [4].

1. 새 벡터 조각을 사용하는 tile이면 ISR_WR_GB가 입력 벡터 조각을 GB에 기록한다.
2. ISR_WR_BIAS가 bias나 앞선 tile의 부분합을 MAC 결과 레지스터에 기록한다.
3. ISR_MAC_ABK가 모든 뱅크에서 MAC을 실행한다.
4. ISR_RD_MAC이 MAC 결과 레지스터의 값을 출력하며, 벡터의 마지막 조각을 처리한 tile에서는 ISR_AF와 ISR_RD_AF가 활성화 함수 결과를 출력한다.

참고: ISR_WR_GB(1단계)와 ISR_WR_BIAS(2단계)의 순서는 자료마다 달라서, Hot Chips 34 포스터 [3]의 명령어 스트림은 ISR_WR_GB를, ASPLOS 2023 튜토리얼 자료 [4]의 명령어 스트림은 ISR_WR_BIAS를 먼저 배치한다.

AiM의 행렬 tiling 방식인 column-major tiling과 row-major tiling은 유지하는 데이터가 서로 달라, column-major tiling에서는 GB의 활성화 벡터가, row-major tiling에서는 MAC_REG에 누산된 부분합이 유지된다 [3].
예를 들어 column-major 명령어 스트림에서 Tile0의 ISR_RD_MAC(B0')이 출력한 부분합은 Tile2의 ISR_WR_BIAS(B0')가 MAC 결과 레지스터에 다시 기록한다 [4].
GB는 2 kB이므로 GB에 한 번 기록한 벡터 조각은 BF16 원소 1,024개(= 2,048 B / 2 B)를 담고, 이 크기는 로우 하나의 컬럼 64개 × 32 B와 같다 [3].
벡터가 2 kB를 넘으면 벡터 조각을 GB에 여러 번 기록해야 한다 [3].

UPMEM

UPMEM용 GEMV 벤치마크 구현은 입력 벡터, 행렬, 출력 벡터를 다음 방식으로 배치하고 이동시킨다 [5].

- 입력 벡터: 호스트 CPU가 벡터 전체를 모든 DPU에 복제한다.
- 행렬: 호스트 CPU가 연속된 행 그룹을 DPU마다 하나씩 배정하고, DPU는 배정된 행을 tasklet에 나누며, tasklet은 행과 벡터의 원소 블록을 MRAM에서 WRAM으로 전송해 곱셈-누산한다.
- 출력 벡터: tasklet이 곱의 합을 MRAM에 기록하면 DPU마다 출력 벡터의 연속된 조각이 생성되고, 호스트 CPU가 이 조각을 읽어 와 출력 벡터 전체를 구성한다.

이 GEMV 구현은 uint32_t 자료형을 사용하며 [5], 이를 계층마다 실행하는 MLP 벤치마크에서는 다음 계층의 입력과 가중치 행렬이 모두 호스트 CPU를 거쳐 DPU로 전송되고, 그 입력은 계층이 완료된 뒤 호스트 CPU가 수집한 출력 조각으로 구성된다 [5].

### 3.2 GEMM의 처리

GEMM은 입력 벡터 N개에 같은 가중치를 곱한다.
PIM-HBM 4개와 GPU로 구성한 평가 시스템에서 PIM-HBM의 GEMV 성능은 batch 1에서 HBM 대비 1K×4K, 2K×4K, 4K×8K, 8K×8K 행렬에 대해 각각 7.4배, 8.9배, 8.1배, 8.7배다 [1].
GEMV(level-2 BLAS)는 memory-bound 연산이다 [2].
GDDR6-AiM과 UPMEM에서 여러 입력 벡터를 결합한 GEMM의 실행 방법은 공개 자료에 명시되지 않는다.

### 3.3 형상으로 정해지는 데이터 이동량

A를 M×K, 입력을 길이 K인 벡터 N개, 출력을 길이 M인 벡터 N개, 원소 크기를 b B(FP16과 BF16에서 b = 2)로 설정하면, GEMV·GEMM의 데이터 이동량은 형상, 원소 크기, 입력 벡터 수로 정해지며 데이터 값에 따라 달라지지 않는다(표 6).

표 6. GEMV·GEMM의 데이터 이동량

| 항목 | 식 | 예(M = K = 4096, N = 1, b = 2) |
| --- | --- | --- |
| 뱅크 측 가중치 read 연산(GEMM을 입력 벡터마다 반복하는 GEMV로 실행할 때) | N·b·M·K | 33,554,432 B |
| xPU 메모리에서 PIM 메모리로 향하는 입력 이동 | b·K·N | 8,192 B |
| PIM 메모리에서 xPU 메모리로 향하는 출력 이동 | b·M·N | 8,192 B |
| 디바이스 간 이동 합계 | b·K·N + b·M·N(b = 2이면 2KN + 2MN) | 16,384 B |
| 호스트 경유 이동의 링크 트래픽(source에서 호스트로, 호스트에서 destination으로) | 2·(b·K·N + b·M·N) | 32,768 B |
| UPMEM 입력 복제(DPU D개) | D·b·K·N | D = 64, b = 4(uint32_t)이면 1,048,576 B |

UPMEM 입력 복제 식은 GEMV 벤치마크 구현이 입력 벡터 전체를 모든 DPU에 복제하는 구조에서 도출된다 [5].

참고: UPMEM DPU의 32비트 곱셈은 피연산자 값에 따라 최대 32 cycle이 소요되므로 [5], DPU 실행 시간은 형상만으로 정해지지 않는다.

### 3.4 배치 제약

호스트 소프트웨어는 연산을 제출하기 전에 피연산자를 디바이스가 요구하는 배치로 메모리에 저장해야 하며, 그 배치 조건은 메모리 할당, 가중치 배치, 크기와 정렬, 뱅크 배치, 동작 모드와 상태로 나뉘어 제품마다 다르다(표 7).

표 7. 제품별 배치 조건

| 항목 | Samsung HBM-PIM | SK hynix GDDR6-AiM | UPMEM |
| --- | --- | --- | --- |
| 메모리 할당 | - | 메모리 할당기가 호스트 DRAM, AiM 메모리, FPGA GPR 세 종류를 계층적으로 관리한다 [4] | DPU마다 MRAM 64 MB를 갖고, 호스트는 DPU 프로그램 변수를 심볼 이름과 오프셋으로 지정한다 [6] |
| 가중치 배치 | - | 런타임 라이브러리가 가중치 행렬을 재구성해 AiM에 저장한다 [3] | DPU마다 행렬의 연속된 행 그룹을 배치한다 [5] |
| 크기와 정렬 | - | MAC 커맨드 하나는 뱅크마다 32 B 컬럼 하나를 처리하고 [3], 로우 하나는 컬럼 주소 64개를 갖는다 [3] | 호스트 전송의 MRAM·IRAM 주소와 길이는 8 B에, WRAM 주소와 길이는 4 B에 정렬해야 한다 [6]; DPU의 MRAM-WRAM DMA는 8 B 정렬과 8~2,048 B 크기를 요구한다 [6] |
| 뱅크 배치 | PIM 실행 유닛 하나가 EVEN BANK와 ODD BANK의 피연산자를 사용하며 [1], 가중치를 두 뱅크에 나누는 규칙은 공개 자료에 명시되지 않는다 | MACAB은 GB의 벡터로 뱅크 16개를 함께 동작시킨다 [3] | DPU는 자기 MRAM의 데이터에만 접근하고 [6], 64비트 워드 하나는 MRAM 뱅크 하나에 배치되어야 한다 [5] |
| 동작 모드와 상태 | SB → AB → AB-PIM → AB → SB 순서로 모드를 전환한다(2.1.3절) [1] | WRGB, WRBIAS, RDMAC, RDAF는 특수 mode register 설정을 거친 뒤에만 인식된다 [3] | DPU는 실행 중에 호스트와 통신하지 않으며, v1B의 WRAM 병렬 접근만 예외로 한다 [6] |

### 3.5 오프로딩 조건

연산을 PIM으로 오프로딩하는 조건은 제품과 소프트웨어 스택마다 다르며, Samsung의 PIM 소프트웨어 스택에서는 runtime이 tensor마다 사용할 library를 선택한다 [2].
AiM으로의 오프로딩을 런타임에 자동으로 결정하는 방법은 향후 연구 주제로 제시되며 [3], UPMEM에서 연산을 DPU로 오프로딩하는 크기 기준은 공개 자료에 명시되지 않는다.

## 4\. 상용 xPU 실행 모델과의 대조

### 4.1 커맨드 큐, 순서와 completion object

CUDA, Level Zero, OpenCL, HSA, SYCL은 커맨드를 큐에 제출하고 순서 규칙과 completion object로 의존성을 표현하지만, 같은 큐 안의 기본 순서, completion object, 대기와 가시성 규칙은 API마다 다르다(표 8).

표 8. 상용 xPU API의 실행 규칙

| API | 같은 큐 안의 기본 순서 | completion object | 대기와 가시성 |
| --- | --- | --- | --- |
| CUDA | stream의 연산은 제출 순서대로 실행된다 [7] | event를 사용하며, cudaEventRecord는 event와 stream의 디바이스가 다르면 실패한다 [7] | cudaStreamWaitEvent는 다른 디바이스의 event도 기다리며, 디바이스 사이의 동기화는 thread_scope_system 범위에서 이뤄진다 [7] |
| Level Zero | command list의 커맨드는 제출 순서대로 시작하고, 완료 순서는 정의되지 않는다 [8] | event는 not signaled와 signaled 두 상태를 갖고, fence는 실행 완료와 메모리 일관성을 보장한 뒤 signal된다 [8] | command list의 커맨드 사이에는 암묵적 메모리·캐시 일관성이 보장되지 않으며, counter-based event를 기다리는 디바이스는 그 event를 마지막으로 signal할 디바이스에 peer-to-peer 접근을 가져야 한다 [8] |
| OpenCL | CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE 속성을 설정하지 않은 큐에서는 커맨드가 in-order로 실행되어 후행 kernel이 선행 kernel의 완료 뒤에 시작되고 선행 kernel이 생성한 데이터를 올바르게 읽으며, 큐 하나는 디바이스 하나에만 연관된다 [9] | event를 사용하며, event가 CL_COMPLETE가 되는 시점은 커맨드 자신의 실행이 종료되는 Ended 상태가 아니라 자식 커맨드까지 완료되는 Complete 상태다 [9] | 다른 큐의 커맨드가 event를 기다리려면, 그 event의 커맨드가 있는 큐가 clFlush나 암묵적 flush를 발생시키는 blocking 커맨드로 먼저 flush되어야 한다 [9] |
| HSA | AQL 패킷은 순서대로 dispatch되고 완료 순서는 정의되지 않으며, barrier 비트를 설정한 패킷은 선행 패킷이 모두 완료된 뒤 처리된다 [10] | signal을 사용하며, completion_signal은 decrementing atomic 연산으로 signal된다 [10] | signal 대기는 조건이 충족되지 않은 채 반환될 수 있고, release_fence_scope가 2이면 release fence가 agent와 system 범위 모두에 적용된다 [10] |
| SYCL | 기본 큐는 의존성 정보에 따라 out-of-order로 실행하고, in_order 속성은 같은 큐의 직전 커맨드에 대한 암묵적 의존성을 추가한다 [11] | event::wait는 연관 커맨드와 의존 event가 모두 완료될 때까지 대기한다 [11] | 큐에 제출한 커맨드는 호스트 스레드가 그 완료를 기다리기 전까지 실행 시작이 보장되지 않는다 [11] |

### 4.2 PIM 실행이 추가로 요구하는 성질

PIM 디바이스를 사용하는 소프트웨어는 PIM 런타임, HAL, PIM 백엔드의 세 계층으로 이루어진다.

- PIM 런타임: 연산과 데이터를 디바이스에 배정하고 HAL에 제출한다.
- HAL(hardware abstraction layer): 제조사와 무관한 인터페이스로 PIM 런타임의 호출을 수신해 PIM 백엔드에 전달한다.
- PIM 백엔드: 제조사의 드라이버와 라이브러리로 디바이스에 커맨드를 전송한다.

PIM 실행은 상용 xPU API의 순서·완료 규칙(표 8) 외에 다음 여섯 성질을 요구한다.

PIM 연산과 다른 메모리 접근의 상호 배제

HSA의 barrier 비트와 SYCL의 in_order 속성은 같은 큐에 제출된 커맨드 사이의 순서를 정하지만(표 8), HBM-PIM에서는 AB 모드나 AB-PIM 모드에서 모든 컬럼 커맨드가 모든 뱅크 접근이나 PIM 명령어 실행이 된다(2.1.4절).
따라서 PIM 백엔드는 같은 큐의 커맨드뿐 아니라 그 HBM-PIM으로 향하는 다른 메모리 요청도 PIM 연산이 진행되는 동안 차단해야 한다.
UPMEM DPU는 실행 중에 호스트와 통신하지 않으므로(2.3.3절), PIM 백엔드는 같은 DPU에 대한 호스트 전송과 DPU 실행을 직렬화해야 한다.
GDDR6-AiM에서는 AiM controller가 자신의 상태에 따라 AiM 커맨드를 생성하며 일반 메모리 요청과 AiM 요청을 함께 스케줄한다 [3].

결과 기록까지의 완료

Level Zero의 fence는 signaled 상태가 되기 전에 디바이스와 호스트에 걸친 실행 완료와 메모리 일관성을 보장하지만 [8], PIM 연산의 결과는 연산 직후 GRF_B나 MAC_REG 같은 연산 유닛의 레지스터에 남는다(2.1.2절, 2.2.1절).
따라서 PIM 백엔드는 레지스터의 결과를 xPU와 호스트가 주소로 접근하는 메모리로 이동시키고 표준 DRAM 동작 모드로 복귀한 뒤에 완료를 기록해야 한다.

커맨드 안의 DRAM 커맨드 순서

상용 xPU API의 순서 규칙(표 8)은 큐에 제출된 커맨드 사이에 적용되지만, HBM-PIM에서는 커맨드 하나(PIM 커널 하나)를 이루는 DRAM 커맨드도 프로그래머가 의도한 순서로 디바이스에 도착해야 한다(2.1.4절).
이 순서를 준수하기 위해 GDDR6-AiM에서는 AiM controller가 AiM 요청을 순서대로 스케줄한다(2.2.3절).

완료 통지

PIM 백엔드는 대기 연산이 반환된 것만으로 완료를 판단하지 않고 반환 뒤에 완료 조건을 다시 확인해야 하며, 그 근거로 HSA에서는 signal 값이 대기 조건을 충족하지 않은 상태에서도 signal 대기 연산이 반환될 수 있다 [10].
UPMEM 호스트 응용 프로그램은 dpu_sync나 dpu_status로 DPU의 완료를 확인하며, HBM-PIM이 완료를 통지하는 수단은 공개 자료에 명시되지 않는다(2.1.4절, 2.3.2절).
이처럼 디바이스가 완료 신호를 제공하지 않으면 PIM 백엔드는 PIM 연산을 전송한 측의 완료, 즉 xPU 커널의 종료나 호스트 API의 반환을 연산의 완료로 기록해야 한다.

디바이스 간 이동

CUDA에서는 두 디바이스 사이에 peer-to-peer 접근을 활성화하면 메모리 복사가 호스트를 거치지 않지만 [7], UPMEM은 DPU 사이에 직접 통신 경로를 갖지 않아 호스트 CPU가 DPU 사이의 데이터를 이동시킨다(2.3.3절).
GDDR6-AiM의 평가 플랫폼은 PCIe로 호스트와 연결되며, 이 플랫폼에서 측정한 실행 시간에는 PCIe 인터페이스를 거치는 데이터 이동이 별도 항목으로 포함된다 [3].
HBM-PIM의 PIM 메모리 영역은 GPU가 사용하는 HBM 안에 위치한다 [1], [2].
따라서 PIM 백엔드는 디바이스 사이에 직접 경로가 없으면 호스트 경유 복사를 제공해야 한다.

실행 전 배치

상용 xPU API의 순서·완료 규칙(표 8)은 데이터 배치 조건을 포함하지 않지만, PIM 런타임은 연산을 제출하기 전에 가중치를 디바이스가 요구하는 배치로 뱅크에 기록해야 하며, GDDR6-AiM은 이 기록을 응용 프로그램 초기화 때 한 번 수행한다(2.2.3절, 3.4절).

## 5\. PIM 고유 요구사항

PIM 디바이스의 실행 방식(1장~4장)에 따라 PIM 런타임, HAL, PIM 백엔드(4.2절)는 다음 요구사항 15개를 준수해야 한다(표 9).

표 9. PIM 고유 요구사항

| 번호 | 요구사항 | 근거 절 |
| --- | --- | --- |
| R1 | PIM 백엔드는 PIM 연산의 결과가 연산 유닛 레지스터(GRF_B, MAC_REG)에서 주소로 접근하는 메모리로 이동되고 표준 DRAM 동작 모드로 복귀한 뒤에 완료를 기록해야 한다 | 2.1.3, 2.2.3, 4.2 |
| R2 | 제조사 라이브러리가 제공하는 연산(GEMV, GEMM)은 lane과 tile 단위 부분합의 합산까지 마친 결과로 완료를 기록해야 하고, 디바이스에 적재한 프로그램의 함수가 합산을 완료하지 않으면 그 결과를 부분 결과로 표시해야 한다 | 2.1.2, 3.1 |
| R3 | HAL은 PIM 연산이 진행되는 동안 그 연산이 사용하는 HBM-PIM이나 UPMEM의 DPU와 랭크에 대한 다른 메모리 접근과 복사를 차단해야 한다 | 2.1.4, 2.3.3, 4.2 |
| R4 | PIM 백엔드는 모드 진입과 해제(SB, AB, AB-PIM 모드, AiM의 특수 mode register 설정)를 짝지어 수행하고, 연산이 중단되어도 표준 DRAM 동작 모드로 복귀시켜야 한다 | 2.1.3, 2.2.2 |
| R5 | PIM 백엔드는 PIM 연산 하나를 이루는 DRAM 커맨드를 전송한 순서 그대로 디바이스에 전달해야 한다 | 2.1.4, 2.2.3, 4.2 |
| R6 | PIM 런타임은 가중치를 디바이스가 요구하는 배치로 변환해 한 번 기록하고, 이후 연산에서는 상주 가중치를 다시 기록하지 않아야 한다 | 2.2.3, 3.4 |
| R7 | HAL은 디바이스별 배치 조건(정렬, tile 크기, 뱅크 쌍)을 할당 전에 조회로 제공하고, 할당과 제출 때 검사해야 한다 | 3.4 |
| R8 | 전송 경로는 경로가 수행하는 배치 변환과 크기 조건(UPMEM의 transposition, 같은 크기의 병렬 전송)을 공개해야 한다 | 2.3.3, 3.4 |
| R9 | HAL은 직접 경로가 없는 디바이스 사이의 데이터 이동을 호스트 경유 복사로 제공해야 한다 | 2.3.3, 4.2 |
| R10 | HAL은 디바이스마다 입력·누산·출력 자료형 조합(HBM-PIM의 FP16 입력과 FP16 누산, AiM의 BF16 입력, UPMEM의 정수 연산과 소프트웨어 부동소수점)을 조회로 제공해야 한다 | 2.1.2, 2.2.1, 2.3.1 |
| R11 | HAL은 디바이스의 형태(DIMM, GPU 패키지, PCIe 카드)와 DRAM 커맨드를 전송하거나 프로그램을 실행하는 구성 요소(호스트 CPU나 xPU의 메모리 컨트롤러, 카드 위의 컨트롤러, 메모리 칩 안의 코어)를 조회로 제공해야 한다 | 1 |
| R12 | 디바이스가 완료 신호를 제공하지 않으면 PIM 백엔드는 PIM 연산을 전송한 측의 완료(xPU 커널 종료, 호스트 API 반환)를 연산의 완료로 기록해야 한다 | 2.1.4, 2.3.2, 4.2 |
| R13 | 디바이스에 적재한 프로그램의 메타데이터는 호출 사이에 유지되는 디바이스 상태(전역 변수, 동기화 카운터, 결과 레지스터의 누산값)를 명시해야 한다 | 2.2.3, 2.3.2 |
| R14 | HAL은 디바이스가 오류 원인을 보고하지 않아도 실행 오류와 확인한 원인을 전달해야 한다 | 2.3.2 |
| R15 | 오프로딩 결정은 PIM 런타임이 담당하고, HAL은 오프로딩 조건을 판단하는 데 필요한 크기·배치·자료형 정보를 제공해야 한다 | 3.5 |

## 6\. 출처

- [1] J. H. Kim et al., “Aquabolt-XL: Samsung HBM2-PIM with in-memory processing for ML accelerators and beyond,” Hot Chips 33, 2021, slides, <https://www.hc33.hotchips.org/assets/program/conference/day1/20210813_HC33_Aquabolt-XL_PIM_Jin_Kim_slide.pdf>.
- [2] J. H. Kim et al., “Samsung PIM/PNM for Transformer based AI: Energy Efficiency on PIM/PNM Cluster,” Hot Chips 35, 2023, slides, <https://hc2023.hotchips.org/assets/program/conference/day1/PIM/23_HC35_PIM_PNM_Samsung_final.pdf>.
- [3] Y. Kwon et al., “System Architecture and Software Stack for GDDR6-AiM,” Hot Chips 34, 2022, poster, <https://hc34.hotchips.org/assets/program/posters/hc34.SKhynix.YongkeeKwon.v03.pdf>.
- [4] Y. Kwon and C. Park, “System Architecture and Software Stack for GDDR6-AiM,” ASPLOS 2023 tutorial “Real-world Processing-in-Memory Systems for Modern Workloads,” 2023-03-26, slides, <https://events.safari.ethz.ch/asplos-pim-tutorial/> (인용 쪽 번호는 PDF 쪽 번호).
- [5] J. Gómez-Luna, I. El Hajj, I. Fernandez, C. Giannoula, G. F. Oliveira, O. Mutlu, “Benchmarking a New Paradigm: An Experimental Analysis of a Real Processing-in-Memory Architecture,” arXiv:2105.03814v7 [cs.AR], 2022-05-04, <https://arxiv.org/abs/2105.03814v7>.
- [6] UPMEM SAS, UPMEM DPU SDK 2025.1.0 Documentation, <https://sdk.upmem.com/2025.1.0/>, Wayback Machine 사본(2025-05-27):
  - 「Introduction」(Programming): <https://web.archive.org/web/20250527145425/https://sdk.upmem.com/2025.1.0/03_ProgrammingWithUpmemDpu.html>
  - 「Memory management」: <https://web.archive.org/web/20250527145334/https://sdk.upmem.com/2025.1.0/031_DPURuntimeService_Memory.html>
  - 「Communication with host applications」: <https://web.archive.org/web/20250527145358/https://sdk.upmem.com/2025.1.0/032_DPURuntimeService_HostCommunication.html>
  - 「Advanced Features of the Host API」: <https://web.archive.org/web/20250527145514/https://sdk.upmem.com/2025.1.0/033_AdvancedHostFeatures.html>
  - 「Exceptions」: <https://web.archive.org/web/20250527145330/https://sdk.upmem.com/2025.1.0/05_Exceptions.html>
  - 「Controlling the execution of DPUs from host applications」: <https://web.archive.org/web/20250527145337/https://sdk.upmem.com/2025.1.0/06_ControllingDPUFromHost.html>
  - 「DPU Handbook」: <https://web.archive.org/web/20250527145313/https://sdk.upmem.com/2025.1.0/210_DpuHandbook.html>
  - 「Kernel Driver」: <https://web.archive.org/web/20250527145400/https://sdk.upmem.com/2025.1.0/250_Driver.html>
  - 「WRAM Parallel Access」: <https://web.archive.org/web/20250527145325/https://sdk.upmem.com/2025.1.0/263_WramFifo.html>
  - 「Server installation」: <https://web.archive.org/web/20250527144627/https://sdk.upmem.com/2025.1.0/280_Server_configuration.html>
  - 「Coding tips and recommended practices」: <https://web.archive.org/web/20250527145418/https://sdk.upmem.com/2025.1.0/fff_CodingTips.html>
- [7] NVIDIA, CUDA Programming Guide, Release 13.4.2, 2026-09-10, <https://docs.nvidia.com/cuda/cuda-programming-guide/>.
- [8] oneAPI, Level Zero Specification v1.22.20, Core Programming Guide, <https://oneapi-src.github.io/level-zero-spec/level-zero/latest/core/PROG.html>.
- [9] Khronos OpenCL Working Group, The OpenCL Specification, Version v3.1.1, 2026-05-22, <https://registry.khronos.org/OpenCL/specs/3.0-unified/html/OpenCL_API.html>.
- [10] HSA Foundation, HSA Platform System Architecture Specification, Version 1.2, 2018-05-02, <http://www.hsafoundation.com/wp-content/uploads/2021/02/HSA-SysArch-1.2.pdf>.
- [11] Khronos SYCL Working Group, SYCL 2020 Specification (revision 13), 2026-11-06, <https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html>.

## 부록 A. 절별 근거 위치

출처 번호가 가리키는 자료 안의 근거는 자료의 절(§)과 쪽(p.), 문서의 장 제목(「 」), 소스 파일의 경로와 줄 번호로 찾을 수 있다(표 A.1).

표 A.1. 절별 근거 위치

| 절 | 출처 | 위치 |
| --- | --- | --- |
| 1 | [1] | p. 8 |
| 1 | [3] | pp. 6-7 |
| 1 | [5] | §2.1, p. 3 |
| 1.1.1 | [1] | p. 9, p. 20, p. 22, p. 25 |
| 1.1.1 | [5] | §2.1, p. 3; §2.3.1, p. 5 |
| 1.1.1 | [6] | 「DPU Handbook」 2.6, 2.7, 2.8; 「Server installation」 BIOS Flashing |
| 1.1.2 | [1] | pp. 7-8, pp. 12-13, p. 22 |
| 1.1.2 | [2] | p. 13 |
| 1.1.3 | [3] | pp. 9-10, p. 13, p. 18, pp. 21-23 |
| 1.1.3 | [4] | p. 15, p. 23 |
| 1.2 | [1] | pp. 11-12, p. 22 |
| 1.2 | [3] | pp. 9-12; p. 10 |
| 1.2 | [4] | p. 23 |
| 1.2 | [5] | §2.1, p. 3; §2.3.1, p. 5 |
| 1.2 | [6] | 「Controlling the execution of DPUs from host applications」; 「Communication with host applications」 Memory Interface |
| 2.1 | [1] | p. 8, p. 13, p. 22 |
| 2.1 | [2] | p. 12 |
| 2.1.1 | [1] | pp. 7-11, p. 13 |
| 2.1.1 | [2] | p. 13 |
| 2.1.2 | [1] | pp. 9-10 |
| 2.1.2 | [2] | pp. 21-22 |
| 2.1.3 | [1] | pp. 8-9, p. 11 |
| 2.1.4 | [1] | p. 8, p. 11, p. 17, p. 22 |
| 2.1.5 | [1] | p. 12 |
| 2.1.5 | [2] | p. 16; p. 17 |
| 2.2 | [3] | p. 2, p. 5 |
| 2.2 | [4] | p. 15 |
| 2.2.1 | [3] | p. 3, pp. 5-6 |
| 2.2.2 | [3] | p. 2, pp. 5-7, p. 12, p. 18 |
| 2.2.2 | [4] | p. 15 |
| 2.2.3 | [3] | pp. 9-10, p. 12, p. 15, p. 18, p. 25 |
| 2.2.3 | [4] | p. 24; p. 15 |
| 2.3 | [5] | Abstract, p. 1; §2.1, p. 3 |
| 2.3.1 | [5] | §2.1, p. 3; §2.2, p. 5; §3.1.2, p. 8; §2.1, §2.2, pp. 3, 5; §2.3.1, p. 5 |
| 2.3.1 | [6] | 「Controlling the execution of DPUs from host applications」 Obtaining DPUs; 「Introduction」 DPU chip characteristics; 「DPU Handbook」 2.6, 2.7, 2.8, 5.1 |
| 2.3.2 | [5] | §2.3, p. 5 |
| 2.3.2 | [6] | 「Controlling the execution of DPUs from host applications」 Executing programs, Loading programs; 「Communication with host applications」; 「Advanced Features of the Host API」 Asynchronism; 「Coding tips and recommended practices」 Persistent and non-persistent objects amongst boots; 「Exceptions」 |
| 2.3.3 | [5] | §2.1, p. 3 |
| 2.3.3 | [6] | 「Communication with host applications」 Memory Interface, Rank Transfer Interface; 「WRAM Parallel Access」 Introduction; 「Kernel Driver」 Modes |
| 3.1 | [1] | p. 9, p. 12 |
| 3.1 | [3] | p. 6; p. 18; p. 19 |
| 3.1 | [4] | p. 24 |
| 3.1 | [5] | §4.2, p. 16; 표 2, p. 16; §4.9, p. 17 |
| 3.2 | [1] | pp. 13-14 |
| 3.2 | [2] | p. 21 |
| 3.3 | [5] | §4.2, p. 16; §3.1.2, p. 8 |
| 3.4 | [1] | p. 9, p. 11 |
| 3.4 | [3] | pp. 6-7, p. 18 |
| 3.4 | [4] | p. 23 |
| 3.4 | [5] | §4.2, p. 16; §2.1, p. 3 |
| 3.4 | [6] | 「Communication with host applications」 Memory Interface; 「Memory management」 Direct access to the MRAM; 「Coding tips and recommended practices」 Memory locality; 「WRAM Parallel Access」 Introduction; 「DPU Handbook」 2.8 |
| 3.5 | [2] | p. 16 |
| 3.5 | [3] | p. 25 |
| 4.1 | [7] | §2.5.5; §3.4.1.3; §3.4.1.3, §3.4.2.3 |
| 4.1 | [8] | Barriers, Execution Barriers; Events; Fences; Barriers, Memory Barriers; Counter Based Events, Device association |
| 4.1 | [9] | §3.2, §5.14; §3.2; §5.16 |
| 4.1 | [10] | §2.8.3, §2.9.1; §2.9.2; §2.5, §2.9.1.2 |
| 4.1 | [11] | §3.7.1.2, §4.6.5.5; §4.6.6.2; §3.8.3.4 |
| 4.2 | [1] | p. 11 |
| 4.2 | [2] | p. 13 |
| 4.2 | [3] | p. 12, p. 18, p. 22 |
| 4.2 | [7] | §3.4.2.1 |
| 4.2 | [8] | Fences |
| 4.2 | [10] | §2.5 |
