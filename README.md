# 🌱 Garden Kim's Semiconductor Design Log

**가천대학교 반도체설계학과 2026학번 김정원(가든킴)의 반도체 설계 작업 기록**

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-8A2BE2?style=flat-square)
![Tcl](https://img.shields.io/badge/Tcl-555555?style=flat-square)
![Vivado](https://img.shields.io/badge/Vivado-E01F27?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 목차

1. [About Me](#1-about-me)
2. [이 저장소를 만든 이유](#2-이-저장소를-만든-이유)
3. [나의 작업 타임라인](#3-나의-작업-타임라인)
4. [Project 1. Verilog로 순차회로 만들기](#4-project-1-verilog로-순차회로-만들기)
5. [Project 2. Tcl로 설계 작업 자동화하기](#5-project-2-tcl로-설계-작업-자동화하기)
6. [Project 3. C로 회로 검증 모델 만들기](#6-project-3-c로-회로-검증-모델-만들기)
7. [세 프로젝트를 하며 발견한 연결고리](#7-세-프로젝트를-하며-발견한-연결고리)
8. [회고: 어려웠던 점과 해결 과정](#8-회고-어려웠던-점과-해결-과정)
9. [다음 목표](#9-다음-목표)
10. [참고 자료](#10-참고-자료)

---

## 1. About Me

| 항목 | 내용 |
|:---|:---|
| 이름 | 김정원 |
| 닉네임 | 가든킴 (Garden Kim) |
| 소속 | 가천대학교 반도체설계학과 1학년 |
| 관심 분야 | 디지털 로직, 회로, 코드로 하는 하드웨어 설계 |
| 할 줄 아는 것 | C, Verilog, Git, Tcl, Linux |
| 이메일 | jungwonkimgarden@gmail.com |

안녕하세요! 반도체설계학과 1학년 **가든킴**입니다. 🌱
닉네임처럼 정원을 가꾸듯이, 작은 회로 하나부터 차근차근 키워 나가는 중입니다.

저는 **코드 몇 줄이 실제 회로가 된다**는 점이 가장 신기했습니다.
C로 짠 프로그램은 컴퓨터 안에서 돌아가지만, Verilog로 짠 코드는 그 컴퓨터 자체를 만든다는 것을 알고 나서 반도체 설계에 더 빠져들게 되었습니다.

> "코드로 회로를 설계하고, 코드로 설계를 자동화한다."
> 한 학기 동안 공부하면서 제가 내린 **Semiconductor Design Automation**의 정의입니다.

---

## 2. 이 저장소를 만든 이유

처음 반도체설계학과에 들어왔을 때는 C언어, Verilog, Linux, Git, Tcl을 **각각 다른 과목**처럼 따로 배운다고 생각했습니다.
그런데 실습을 하나씩 하다 보니 이 도구들이 모두 **하나의 칩을 만드는 과정**으로 이어져 있다는 것을 알게 되었습니다.

그래서 이 저장소에 한 학기 동안 직접 해 본 작업을 **세 개의 프로젝트**로 묶어 기록했습니다.

| 프로젝트 | 나의 역할 | 사용 도구 | 한 줄 요약 |
|:---|:---|:---|:---|
| **Project 1** | 회로 설계자 | Verilog, Vivado | D-FF부터 시프트 레지스터까지 순차회로 4개 설계 |
| **Project 2** | 자동화 엔지니어 | Tcl, Linux | Mini SoC의 SDC 생성, 타이밍·면적 분석 자동화 + **기능 직접 추가** |
| **Project 3** | 검증 엔지니어 | C | Verilog 회로와 같은 동작을 하는 C 기준 모델 제작 |

---

## 3. 나의 작업 타임라인

| 순서 | 한 일 | 배운 것 |
|:---:|:---|:---|
| 1 | WSL에 Linux 설치, Vim 사용법 익히기 | 터미널에서 `grep`, 파이프(`\|`), 리다이렉션(`>`)으로 파일 다루기 |
| 2 | Git 설정, SSH Key 등록, 첫 Commit & Push | `pull → add → commit → push` 흐름 |
| 3 | Tcl 기초 문법 실습 (`tclsh`) | 변수, 리스트, `dict`, `proc`, `regexp`, 파일 입출력 |
| 4 | Tcl로 Mini SoC 자동화 스크립트 실습 | SDC, 타이밍 리포트, WNS/TNS 개념 |
| 5 | Vivado에 `seq_lab` 프로젝트 생성, 순차회로 4개 설계 | `reg`, `always`, `<=`, `begin~end`, Concatenation |
| 6 | C로 순차회로 기준 모델 작성 | Blocking과 Non-blocking의 차이를 C로 증명 |
| 7 | **이 README 작성 및 GitHub 업로드** | Markdown 문법, 포트폴리오 정리 |

---

## 4. Project 1. Verilog로 순차회로 만들기

### 내가 설계한 회로

Vivado에서 `seq_lab` 프로젝트를 만들고, **D-FF 하나에서 시작해 점점 큰 회로로 확장**해 나갔습니다.

| No. | 회로 | 파일 | 새로 배운 문법 | Flip-Flop 수 |
|:---:|:---|:---|:---|:---:|
| 1 | 단일 D-Flip Flop | `d_ff.v` | `reg`, `always`, `if` | 1 |
| 2 | Edge 검출 회로 | `edge_det.v` | `begin ~ end` | 2 |
| 3 | Parallel In Parallel Out Register | `reg8.v` | 버스 `[7:0]` | 8 |
| 4 | Serial In Parallel Out Register | `sr8.v` | Concatenation `{ }` | 8 |

모든 회로는 같은 순서로 작업했습니다.

```text
① Verilog 코드 작성 → ② Tcl Stimulus로 시뮬레이션 → ③ RTL 회로도 확인
→ ④ Synthesis 회로도 확인 → ⑤ Implementation 결과 (Utility, Delay) 비교
```

---

### 4.1 단일 D-Flip Flop (`d_ff.v`)

모든 순차회로의 출발점입니다. 클럭 상승 에지에서 `din`을 저장하고, 다음 클럭까지 그 값을 유지합니다.

```verilog
module d_ff
(
input   rst, clk,
input   din,
output  reg qout
);

always @(negedge rst, posedge clk)
    if (rst == 0)
        qout <= 0;      // rst가 0이면 클럭과 상관없이 바로 초기화 (비동기 리셋)
    else
        qout <= din;    // 클럭 상승 에지에서 din 저장

endmodule
```

**🔍 시뮬레이션에서 직접 확인한 것**
일부러 클럭과 클럭 사이에 `din`을 잠깐 1로 튀게 만들어 봤는데, `qout`은 전혀 바뀌지 않았습니다.
D-FF는 **클럭 에지 순간의 값만** 저장한다는 것을 파형으로 눈으로 확인할 수 있었습니다.

---

### 4.2 Edge 검출 회로 (`edge_det.v`)

D-FF 두 개로 **입력이 바뀌는 순간**을 잡아내는 회로입니다.
`q0`에는 현재 값, `q1`에는 한 클럭 전의 값을 저장해서 둘을 비교합니다.

```verilog
module edge_det
(
input   rst, clk,
input   din,
output  redge, fedge
);

reg q0, q1;

always @(negedge rst, posedge clk)
    if (rst == 0)
        begin
            q0 <= 0;
            q1 <= 0;
        end
    else
        begin
            q0 <= din;    // 현재 값
            q1 <= q0;     // 한 클럭 전의 값
        end

assign redge = q0 & ~q1;  // 지금 1, 전에 0 → 상승 에지
assign fedge = q1 & ~q0;  // 지금 0, 전에 1 → 하강 에지

endmodule
```

**동작 결과** (Project 3의 C 모델로 같은 결과를 확인했습니다)

| 클럭 | din | q0 | q1 | redge | fedge | 메모 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | 0 | 0 | 0 | 0 | 0 | |
| 2 | 0 | 0 | 0 | 0 | 0 | |
| 3 | 1 | 1 | 0 | **1** | 0 | 상승 에지 검출! |
| 4 | 1 | 1 | 1 | 0 | 0 | 딱 한 클럭만 1 |
| 5 | 1 | 1 | 1 | 0 | 0 | |
| 6 | 0 | 0 | 1 | 0 | **1** | 하강 에지 검출! |
| 7 | 0 | 0 | 0 | 0 | 0 | |

파형을 확대해 보니 **클럭 에지 → `q0` 변화 → `redge` 변화** 순서로 아주 짧은 지연(Delay)이 있다는 것도 볼 수 있었습니다.

#### 💡 내가 궁금했던 것: `q0 <= din;`과 `q1 <= q0;`의 순서를 바꾸면?

처음에는 C처럼 위에서부터 실행된다고 생각해서, 순서를 바꾸면 결과가 달라질 거라고 예상했습니다.
그런데 직접 바꿔서 시뮬레이션해 보니 **결과가 똑같았습니다.**

이유는 `<=`가 **Non-blocking 할당**이기 때문입니다.

| 할당 방식 | 동작 | 순서를 바꾸면? |
|:---|:---|:---|
| `<=` Non-blocking | 오른쪽 값을 **모두 먼저 읽고**, 클럭 에지에서 **동시에** 저장 | 결과 같음 ✅ |
| `=` Blocking | 위에서부터 **한 줄씩** 바로 저장 (C와 같은 방식) | 결과 달라짐 ⚠️ |

만약 `=`로 `q0 = din; q1 = q0;`라고 쓰면 `q1`에 이미 바뀐 값이 들어가서 `q0`와 `q1`이 항상 같아지고, **에지를 절대 검출할 수 없습니다.**
이 차이는 Project 3에서 C 코드로 직접 증명해 봤습니다.

---

### 4.3 Parallel In Parallel Out Register (`reg8.v`)

D-FF를 8개로 늘려 **8비트를 한 번에 저장**하는 레지스터입니다.
`d_ff.v`에서 입력과 출력의 폭만 `[7:0]`으로 바꿨는데 회로가 8배가 되는 것이 인상적이었습니다.

```verilog
module reg8
(
input   rst, clk,
input   [7:0] din,
output  reg [7:0] qout
);

always @(negedge rst, posedge clk)
    if (rst == 0)
        qout <= 0;
    else
        qout <= din;

endmodule
```

---

### 4.4 Serial In Parallel Out Register (`sr8.v`)

**1비트씩 들어오는 데이터를 모아 8비트로** 만드는 시프트 레지스터입니다.
코드 한 줄(`{pq[6:0], sdin}`)로 D-FF 8개가 줄줄이 연결된 회로가 만들어지는 게 가장 재미있었던 실습입니다.

```verilog
module sr8
(
input   rst, clk,
input   sdin,
output  reg [7:0] pq
);

always @(negedge rst, posedge clk)
    if (rst == 0)
        pq <= 0;
    else
        pq <= {pq[6:0], sdin};   // 왼쪽으로 한 칸 밀고, 맨 오른쪽에 sdin 넣기

endmodule
```

**내가 넣어 본 입력**: `sdin` = 1, 0, 1, 1, 0, 0, 1, 0

| 클럭 | sdin | pq[7:0] |
|:---:|:---:|:---:|
| 1 | 1 | `0000_0001` |
| 2 | 0 | `0000_0010` |
| 3 | 1 | `0000_0101` |
| 4 | 1 | `0000_1011` |
| 5 | 0 | `0001_0110` |
| 6 | 0 | `0010_1100` |
| 7 | 1 | `0101_1001` |
| 8 | 0 | `1011_0010` |

8클럭 뒤에 넣은 순서 그대로 **`10110010`** 이 완성됩니다. UART 수신기가 이런 원리로 한 바이트를 받는다고 합니다.

---

### 4.5 시뮬레이션 입력은 Tcl로 작성

테스트 입력은 Stimulus Tcl 파일(`my_d_ff.tcl`, `my_edge_det.tcl`, `my_reg8.tcl`, `my_sr8.tcl`)로 만들고, 값을 바꿔 가며 여러 번 돌려 봤습니다.

```tcl
# my_edge_det.tcl
restart
add_force clk {0 0ns} {1 50ns} -repeat_every 100ns   ;# 주기 100 ns 클럭
add_force rst {0 0ns} {1 100ns}                      ;# 처음 100 ns 동안 리셋
add_force din {0 0ns} {1 450ns} {0 950ns}            ;# 450 ns에 상승, 950 ns에 하강
run 1200ns
```

> Project 2에서 배운 Tcl을 여기서 다시 만나서 반가웠습니다. Tcl이 EDA 툴 어디에나 쓰인다는 말이 실감났습니다.

---

## 5. Project 2. Tcl로 설계 작업 자동화하기

### 무엇을 자동화했나

[SoC 100 Tcl Lab](https://github.com/siliconground/SoC_100/tree/main/1_TCL_LAB)의 Mini SoC(`soc_top`: CPU + DMA + UART)를 대상으로, 엔지니어가 합성 전후에 반복하는 작업을 Tcl 스크립트로 실행해 봤습니다.

| 작업 | 입력 | 결과 |
|:---|:---|:---|
| Filelist 자동 생성 | RTL 폴더 | 모듈 계층 구조, `filelist.f` |
| SDC 자동 생성 | 클럭 설정 파일 | `soc_top.sdc` |
| Timing Report 분석 | `timing_report.rpt` | 클럭별 WNS / TNS / 위반 개수 |
| Area Report 분석 | `area_report.rpt` | 블록별 면적 막대 그래프 |

**자동으로 찾아낸 SoC 계층 구조**

```text
soc_top (soc_top)
    u_cpu (cpu_core)
        u_alu (alu)
    u_dma (dma_ctrl)
    u_uart (uart_tx)
```

**타이밍 분석 결과**

| Group | WNS (ns) | TNS (ns) | 위반 경로 수 |
|:---|---:|---:|---:|
| clk_core (500 MHz) | -0.1234 | -0.1536 | 2 |
| clk_bus (200 MHz) | -0.1640 | -0.1640 | 1 |
| clk_uart (50 MHz) | 17.6500 | 0.0000 | 0 |
| **ALL** | **-0.1640** | **-0.3176** | **3** |

> Slack이 음수라는 것은 **신호가 다음 클럭보다 늦게 도착**한다는 뜻입니다. 결과는 **Timing FAILED**였습니다.

**면적 분석 결과**

```text
  soc_top           12500.40  100.0%  ####################
    u_cpu            8200.10   65.6%  #############
      u_alu          3100.55   24.8%  #####
    u_dma            1500.40   12.0%  ##
    u_uart            420.70    3.4%  #
    u_sram           2379.20   19.0%  ####
```

---

### ✏️ 내가 직접 추가한 기능

기본 스크립트를 실행하는 데서 끝내지 않고, "실제로 쓴다면 뭐가 더 필요할까?"를 생각해서 기능을 추가했습니다.

#### 추가 기능 1. 심각한 위반 경로만 골라서 파일로 저장

위반 경로가 수백 개라면 전부 볼 수 없으니, **Slack이 -0.1 ns보다 나쁜 경로**만 따로 저장하도록 만들었습니다.

```tcl
set fh [open [file join $OUT_DIR critical_paths.txt] w]
foreach p $sorted {
    if {[dict get $p slack] < -0.1} {
        puts $fh [format "%-9s %-22s -> %-28s %9.4f" \
            [dict get $p group] [dict get $p sp] [dict get $p ep] [dict get $p slack]]
    }
}
close $fh
```

```text
clk_bus   u_dma/addr_reg_12_     -> u_dma/wdata_reg_7_             -0.1640
clk_core  u_cpu/pc_reg_3_        -> u_cpu/u_alu/result_reg_31_     -0.1234
```

#### 추가 기능 2. 어느 블록에 문제가 많은지 세기

Endpoint 이름의 맨 앞(`u_cpu`, `u_dma` …)을 잘라서 **블록별 위반 개수**를 세었습니다. 어느 팀(블록 담당자)에게 알려야 하는지 바로 알 수 있습니다.

```tcl
array set viol {}
foreach p $paths {
    if {[dict get $p slack] < 0} {
        set blk [lindex [split [dict get $p ep] /] 0]
        incr viol($blk)
    }
}
foreach blk [lsort [array names viol]] {
    puts [format "  %-8s %d" $blk $viol($blk)]
}
```

```text
  u_cpu    2
  u_dma    1
```

#### 추가 실험. 클럭을 더 빠르게 하면 어떻게 될까?

설정 파일에서 `clk_core` 주기를 **2.0 ns → 1.6 ns** (500 MHz → 625 MHz)로 바꾸고 SDC를 다시 생성해 봤습니다.
숫자 하나만 바꿨는데 관련된 제약이 모두 자동으로 바뀌었습니다.

```tcl
create_clock -name clk_core  -period  1.600 [get_ports clk_core]
set_input_delay  0.480 -clock clk_core  [get_ports gpio_in[*]]
set_output_delay 0.480 -clock clk_core  [get_ports gpio_out[*]]
```

같은 회로라면 경로의 도착 시간은 그대로이므로, 리포트 숫자로 Slack을 직접 다시 계산해 봤습니다.

> Required time = 1.600 − 0.050(uncertainty) − 0.049(setup) = **1.501 ns**

| 경로 | 도착 시간 | Slack (2.0 ns) | Slack (1.6 ns) |
|:---|---:|---:|---:|
| `pc_reg_3_` → `result_reg_31_` | 2.0244 | -0.1234 | **-0.5234** |
| `pc_reg_1_` → `result_reg_30_` | 1.9312 | -0.0302 | **-0.4302** |
| `state_reg_0_` → `ctrl_reg_2_` | 1.7105 | 0.1905 ✅ | **-0.2095** ❌ |

원래 통과하던 경로까지 위반이 되었습니다.
반대로 계산해 보면, 가장 느린 경로가 통과하려면 클럭 주기가 최소 **2.1234 ns (약 471 MHz)** 는 되어야 합니다.
**"클럭을 올리면 무조건 좋다"가 아니라, 회로가 감당할 수 있는 속도가 정해져 있다**는 것을 숫자로 이해하게 된 실험이었습니다.

---

## 6. Project 3. C로 회로 검증 모델 만들기

### 왜 만들었나

Project 1에서 "`<=`와 `=`가 왜 다른 결과를 내는가?"가 계속 궁금했습니다.
그래서 **제가 가장 익숙한 C언어로 같은 회로를 만들어 보면** 이해가 될 것 같아서 시작했습니다.

### 내가 작성한 코드: `edge_det` + `sr8` 기준 모델

```c
#include <stdio.h>

int main(void)
{
    int din[]  = {0, 0, 1, 1, 1, 0, 0, 0};   /* edge_det 입력 */
    int sdin[] = {1, 0, 1, 1, 0, 0, 1, 0};   /* sr8 입력 */
    int n = sizeof(din) / sizeof(din[0]);
    int q0 = 0, q1 = 0;                       /* rst 후 초기값 */
    unsigned char pq = 0;

    printf("clk | din q0 q1 | redge fedge |   pq (sr8)\n");
    printf("----+-----------+-------------+-----------\n");
    for (int t = 0; t < n; t++) {
        /* Non-blocking(<=) 흉내 : 이전 값으로 다음 값을 먼저 계산 */
        int next_q0 = din[t];
        int next_q1 = q0;
        q0 = next_q0;
        q1 = next_q1;

        pq = (unsigned char)((pq << 1) | sdin[t]);   /* pq <= {pq[6:0], sdin}; */

        int redge = q0 & !q1;    /* assign redge = q0 & ~q1; */
        int fedge = q1 & !q0;    /* assign fedge = q1 & ~q0; */

        printf(" %d  |  %d   %d  %d |   %d     %d   | ", t + 1, din[t], q0, q1, redge, fedge);
        for (int b = 7; b >= 0; b--) printf("%d", (pq >> b) & 1);
        printf("\n");
    }
    return 0;
}
```

**실행 결과**

```text
clk | din q0 q1 | redge fedge |   pq (sr8)
----+-----------+-------------+-----------
 1  |  0   0  0 |   0     0   | 00000001
 2  |  0   0  0 |   0     0   | 00000010
 3  |  1   1  0 |   1     0   | 00000101
 4  |  1   1  1 |   0     0   | 00001011
 5  |  1   1  1 |   0     0   | 00010110
 6  |  0   0  1 |   0     1   | 00101100
 7  |  0   0  0 |   0     0   | 01011001
 8  |  0   0  0 |   0     0   | 10110010
```

Vivado 시뮬레이션 파형과 같은 결과가 나왔습니다. 🎉

### 이 코드를 만들면서 깨달은 것

처음에는 `next_q0`, `next_q1` 없이 이렇게 썼습니다.

```c
q0 = din[t];
q1 = q0;      /* 이미 바뀐 q0가 들어감! */
```

그랬더니 `q0`와 `q1`이 항상 같아져서 `redge`가 한 번도 1이 되지 않았습니다.
이게 바로 Verilog의 **Blocking(`=`)** 과 같은 상황이었습니다.

그래서 **다음 값을 먼저 전부 계산해 두고, 마지막에 한꺼번에 바꾸는 방식**으로 고쳤고, 그제서야 올바른 결과가 나왔습니다.
C는 한 줄씩 실행되지만 하드웨어는 모두 동시에 움직인다는 차이를, 직접 버그를 만들고 고치면서 확실히 이해하게 되었습니다.

---

## 7. 세 프로젝트를 하며 발견한 연결고리

Project 2의 타이밍 리포트를 다시 보다가, 경로의 **출발점과 도착점이 모두 Flip-Flop**이라는 것을 발견했습니다.

```text
u_cpu/pc_reg_3_/CK (DFFRX1)            ← 출발 : D-FF
u_cpu/u_alu/add_0/U12/Y (ADDFX2)       ← 중간 : 덧셈기 (조합회로)
u_cpu/u_alu/result_reg_31_/D (DFFRX1)  ← 도착 : D-FF
```

`DFFRX1`은 **리셋이 있는 D-Flip Flop** 셀입니다. 제가 Project 1에서 `always @(negedge rst, posedge clk)`로 만든 `d_ff.v`가 합성되면 바로 이런 셀이 됩니다.
또 SDC 마지막 줄의 `set_false_path -from rst_n`은, 제가 만든 **비동기 리셋**이 클럭과 상관없이 동작하니 타이밍 검사에서 빼라는 뜻이었습니다.

```text
   [ 내가 만든 D-FF ] ──→ [ 조합회로 ] ──→ [ 내가 만든 D-FF ]
          ↑                                        ↑
       clk 에지                               다음 clk 에지
          └──────── 이 안에 도착해야 타이밍 통과 ────────┘
```

| 프로젝트 | 같은 회로를 본 관점 |
|:---|:---|
| Project 1 (Verilog) | D-FF를 **설계**했다 |
| Project 3 (C) | D-FF의 동작을 **검증**했다 |
| Project 2 (Tcl) | D-FF 사이의 경로가 제때 도착하는지 **분석**했다 |

처음에는 따로 배운다고 생각했던 C, Verilog, Tcl이 **하나의 D-Flip Flop을 중심으로 이어진다**는 것을 알게 된 순간이 이번 학기에서 가장 기억에 남습니다.

---

## 8. 회고: 어려웠던 점과 해결 과정

| 어려웠던 점 | 해결 과정 |
|:---|:---|
| `reg`와 `wire`를 언제 쓰는지 헷갈림 | "클럭이 올 때까지 **값을 유지**해야 하면 `reg`, 계속 연결만 되어 있으면 `wire`"로 정리했습니다. |
| `<=`와 `=`의 차이를 이해하지 못함 | C 모델에서 일부러 같은 버그를 만들어 보고 이해했습니다. (Project 3) |
| `begin ~ end`를 빼먹어서 `if`문이 이상하게 동작함 | 한 조건에 명령이 2개 이상이면 반드시 `begin ~ end`로 묶는 습관을 들였습니다. |
| Tcl에서 `" "`와 `{ }`의 차이 | `" "`는 안의 변수를 바꿔 주고, `{ }`는 그대로 둔다는 것을 직접 `puts`로 찍어 보며 확인했습니다. |
| 타이밍 리포트가 너무 길어서 읽기 힘듦 | `regexp`로 필요한 줄만 뽑아 표로 요약하는 스크립트를 만들었습니다. |
| Git에서 Commit만 하고 Push를 안 해서 GitHub에 반영되지 않음 | `status → add → commit → push` 순서를 외우고 매번 `git status`로 확인합니다. |

---

## 9. 다음 목표

- [x] Linux, Vim, Git 기본 사용
- [x] Verilog 순차회로 4종 설계 및 시뮬레이션
- [x] Tcl로 SDC 생성, 타이밍·면적 리포트 분석 + 기능 추가
- [x] C로 순차회로 기준 모델 작성
- [ ] Verilog로 카운터와 FSM(상태 머신) 설계하기
- [ ] Tcl Stimulus 대신 Verilog 테스트벤치로 자동 검증하기
- [ ] `sr8`을 확장해서 나만의 UART 수신기 만들기
- [ ] 타이밍 위반이 났던 32비트 덧셈기를 파이프라인으로 고쳐 보기
- [ ] Makefile로 시뮬레이션부터 리포트 분석까지 명령 한 줄로 실행하기

---

## 10. 참고 자료

- 디지털 논리회로 설계 (8), (9) 강의자료: 순차회로 설계를 위한 Verilog HDL
- [SoC 100: 디지털 반도체 개발을 위한 기본 도구](https://github.com/siliconground/SoC_100) (Linux, Git/GitHub, Tcl 세션)
- [SoC 100 Tcl Lab 실습 코드](https://github.com/siliconground/SoC_100/tree/main/1_TCL_LAB)
- [Tcl/Tk 공식 사이트](https://www.tcl-lang.org/)

---

<p align="center">
  🌱 Growing one circuit at a time · 가든킴 (김정원) · 가천대학교 반도체설계학과
</p>

