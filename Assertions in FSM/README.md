<h1 align="center">One-Hot FSM with SystemVerilog Assertions</h1>

<p align="center">
A three-state, one-hot Mealy FSM, verified with a self-checking testbench built from concurrent assertions.
</p>

---

## Overview

This project contains a small finite state machine and a testbench that checks it with SystemVerilog assertions (SVA). The FSM toggles between two states each time `din` is 1, and it raises `dout` in the cycle where it toggles back. In other words, `dout` is 1 on the 2nd, 4th, 6th... `1` seen on `din` since reset, and zeros in between do not change the count.

| File | Contents |
|------|----------|
| `top.sv` | The FSM (module `top`) |
| `tb.sv` | Testbench (module `tb`) with the stimulus and all assertions |

## FSM Diagram

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> S0 : rst = 0
    S0 --> S0 : din=0 / dout=0
    S0 --> S1 : din=1 / dout=0
    S1 --> S1 : din=0 / dout=0
    S1 --> S0 : din=1 / dout=1
```

Transitions are labeled `din / dout`.

## Interface

| Name | Direction | Description |
|------|-----------|-------------|
| `clk` | input | Clock, the state updates on the rising edge |
| `rst` | input | Synchronous, active-high reset |
| `din` | input | Serial input |
| `dout` | output reg | 1 when the FSM is in `S1` and `din` is 1 |

## State Encoding

The states are one-hot encoded, so exactly one bit of `state` is high at any time.

| State | Encoding |
|-------|----------|
| `idle` | `3'b001` |
| `s0` | `3'b010` |
| `s1` | `3'b100` |

## Behavior

| State | `din` | Next state | `dout` |
|-------|-------|------------|--------|
| `idle` | x | `s0` | 0 |
| `s0` | 0 | `s0` | 0 |
| `s0` | 1 | `s1` | 0 |
| `s1` | 0 | `s1` | 0 |
| `s1` | 1 | `s0` | **1** |
| any unused code | x | `idle` | 0 |

- While `rst` is high, the state is held at `idle`.
- After `rst` is released, the FSM leaves `idle` for `s0` on the next clock, whatever `din` is.
- `dout` depends on both the state and `din`, so this is a **Mealy** machine.

## Design

```systemverilog
module top(input clk,rst,din,output reg dout);

  enum bit [2:0]
  {
   idle = 3'b001,
   s0   = 3'b010,
   s1   = 3'b100
  } state = idle, next_state = idle;

  always@(posedge clk)
    begin
      if(rst == 1'b1)
         state <= idle;
      else
         state <= next_state;
    end

  always@(state,din)
    begin
      case(state)
        idle:
          begin
          dout = 1'b0;
          next_state = s0;
          end

        s0: begin
          if(din == 1'b1)begin
            next_state = s1;
            dout = 0;
          end
          else begin
            next_state = s0;
            dout = 0;
          end
        end

        s1: begin
          if(din == 1'b1)begin
            next_state = s0;
            dout = 1'b1;
          end
          else begin
            next_state = s1;
            dout = 0;
          end
        end

        default:
          begin
            next_state = idle;
            dout = 0;
          end
      endcase
    end

endmodule
```

It uses the usual two-process style: one clocked block for the state register, and one combinational block for the next state and the output. The `default` branch sends any illegal code back to `idle`.

## Verification

### Verification requirements

1. All states are one-hot encoded.
2. If `rst` is asserted, the system stays in `idle`.
3. If `rst` is deasserted, the system moves to the correct state based on the value of `din`.
4. All the states are covered at least once.
5. If `rst` is deasserted, the output must have the expected value.

### Stimulus

The testbench uses a clock with a period of 10 time units and drives the following sequence:

| Time | Event |
|------|-------|
| 3 | `rst = 1` |
| 33 | `rst = 0`, `din = 1` |
| 78 | `din = 0` |
| 103 | `rst = 1` (reset in the middle of a run) |
| 143 | `rst = 0` |
| 180 | `$finish` |

Waveforms are written to `dump.vcd`.

### Assertions

| Name | What it checks | Requirement |
|------|----------------|-------------|
| `state_encoding` | `$onehot(state)` holds on every clock | 1 |
| `state_rst_high` | When `rst` is high, the state is `idle` on the next clock | 2 |
| `state_thr_rst_high` | After `rst` rises, the state stays `idle` for the whole reset pulse | 2 |
| `state_din_high` | While not in reset and `din = 1`, the next-state sequence follows `idle→s0`, `s0→s1` or `s1→s0` | 3 |
| `state_din_low` | While not in reset and `din = 0`, it follows `idle→s0`, `s0→s0` or `s1→s1` | 3 |
| `state_din` | The two checks above written as one `if / else` property | 3 |
| unnamed `initial` assertion | The state visits `idle`, then `s0`, then `s1`, each within 18 cycles | 4 |
| unnamed assertion | When the FSM moves `s1→s0`, `dout` is 1 | 5 |

The `din` assertions use the helper sequences `s1` to `s6`, which describe the pairs of consecutive `next_state` values for each transition.

### Observed behavior

The simulation waveform shows the intended behavior:

- `state` is `idle` while `rst` is high, then moves to `s0` on the first clock after reset is released.
- With `din = 1`, `state` alternates `s0`, `s1`, `s0`, `s1`, and `dout` is high in each cycle where the state is `s1` and `din` is 1. That gives two `dout` pulses.
- Once `din` returns to 0 the state holds in `s0`, and `dout` stays 0.
- The mid-run reset at time 103 returns the state to `idle`, and the FSM leaves `idle` again after reset is released.

![Simulation waveform](docs/waveform.png)

<details>
<summary>Testbench source</summary>

```systemverilog
module tb;
  reg clk = 0;
  reg din = 0;
  reg rst = 0;
  wire dout;

  top dut (clk,rst,din,dout);

  always #5 clk = ~clk;

  initial begin
    #3;
    rst = 1;
    #30;
    rst = 0;
    din = 1;
    #45;
    din = 0;
    #25;
    rst = 1;
    #40;
    rst = 0;
  end

  initial begin
    $dumpfile("dump.vcd");
    $dumpvars;
    $assertvacuousoff(0);
    #180;
    $finish;
  end

  state_encoding : assert property (@(posedge clk) 1'b1 |-> $onehot(dut.state));

  state_rst_high : assert property (@(posedge clk) rst |=> (dut.state == dut.idle));

  state_thr_rst_high : assert property (@(posedge clk) $rose(rst) |=>
      (((dut.state == dut.idle)[*1:18]) within (rst[*1:18] ##1 !rst)));

  sequence s1;
    (dut.next_state == dut.idle) ##1 (dut.next_state == dut.s0);
  endsequence

  sequence s2;
    (dut.next_state == dut.s0) ##1 (dut.next_state == dut.s1);
  endsequence

  sequence s3;
    (dut.next_state == dut.s1) ##1 (dut.next_state == dut.s0);
  endsequence

  state_din_high : assert property (@(posedge clk) disable iff(rst) din |-> (s1 or s2 or s3));

  sequence s4;
    (dut.next_state == dut.idle) ##1 (dut.next_state == dut.s0);
  endsequence

  sequence s5;
    (dut.next_state == dut.s0) ##1 (dut.next_state == dut.s0);
  endsequence

  sequence s6;
    (dut.next_state == dut.s1) ##1 (dut.next_state == dut.s1);
  endsequence

  state_din_low : assert property (@(posedge clk) disable iff(rst) !din |-> (s4 or s5 or s6));

  property p1;
    @(posedge clk)
    if(din)
      (s1 or s2 or s3)
    else
      (s4 or s5 or s6);
  endproperty

  state_din : assert property (disable iff(rst) p1);

  initial assert property (@(posedge clk)
      (dut.state == dut.idle)[->1] |->
      ##[1:18] (dut.state == dut.s0) ##[1:18] (dut.state == dut.s1));

  assert property (@(posedge clk) disable iff(rst)
      ((dut.next_state == dut.s0) && ($past(dut.next_state) == dut.s1)) |->
      (dout == 1'b1));

endmodule
```

</details>

## Running

Use a SystemVerilog simulator that supports concurrent assertions. Compile `top.sv` and `tb.sv` with `tb` as the top module, run the simulation until `$finish` at time 180, and open `dump.vcd` in a waveform viewer.

## Notes

- **Initial value of `dout`.** The combinational block runs only when `state` or `din` changes, so depending on the simulator `dout` can be `X` until the first such event. Writing the block as `always_comb`, which also runs once at time zero, avoids that.
- **Mealy output.** `dout` depends on `din` directly, so it can change in the middle of a cycle when `din` does. A registered output would give a glitch-free `dout`, one cycle later.
- **Synchronous reset.** The reset is only checked on the clock edge, so the state goes to `idle` on the first rising edge after `rst` is high.
