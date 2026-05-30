# 06 · Verification

**Part of [FPGA Journey](https://github.com/YOUR_USERNAME/fpga-journey)**

> A living reference and cookbook for FPGA verification — the skill that separates engineers from hobbyists.

This repo is different from the others. It's not a linear project — it's a reference and pattern library that grows alongside the rest of the journey. Examples are standalone and reusable.

Most self-taught FPGA portfolios show only design. Showing that you can *verify* design — systematically, automatically, and provably — is what makes you stand out.

---

## 🎯 What's Covered

| Technique | When to use it |
|-----------|---------------|
| Self-checking testbenches (SV) | Always. The baseline. |
| cocotb | When you want Python logic in your testbench |
| Coverage-driven verification | When you need to know what you haven't tested |
| Formal verification (SymbiYosys / SVA) | Proving properties hold for all inputs, forever |
| (Intro) UVM | Industry methodology — covered at the pattern level |

---

## 📁 Structure

```
fpga-06-verification/
├── 01_testbench_patterns/
│   ├── self_checking_tb.sv         # Template: stimulus, golden model, assert
│   ├── clocking_block_tb.sv        # Clean clocking block + interface pattern
│   ├── scoreboard_pattern.sv       # Decouple stimulus, DUT, and checker
│   ├── randomized_tb.sv            # $urandom, constraint-like randomization
│   └── README.md                   # When and why each pattern
├── 02_cocotb/
│   ├── basics/
│   │   ├── test_counter.py         # Drive clock, apply reset, check output
│   │   ├── test_uart_tx.py         # Byte → bits, timing verified
│   │   └── Makefile
│   ├── advanced/
│   │   ├── golden_model.py         # Python model as reference for RTL
│   │   ├── protocol_monitor.py     # AXI-Stream bus monitor
│   │   ├── coverage_collector.py   # cocotb-coverage functional coverage
│   │   └── Makefile
│   └── README.md                   # cocotb setup, how the scheduler works
├── 03_formal/
│   ├── fifo_proof/
│   │   ├── sync_fifo_formal.sv     # SVA: no overflow, no underflow, no data loss
│   │   └── fifo.sby                # SymbiYosys config
│   ├── uart_tx_proof/
│   │   ├── uart_tx_formal.sv       # SVA: valid frame, correct baud spacing
│   │   └── uart_tx.sby
│   ├── arbiter_proof/
│   │   ├── arbiter_formal.sv       # SVA: mutual exclusion, liveness (no starvation)
│   │   └── arbiter.sby
│   └── README.md                   # Formal intro: BMC vs. k-induction vs. prove
├── 04_coverage/
│   ├── covergroup_examples.sv      # SV covergroups, bins, cross coverage
│   └── README.md
└── reference/
    ├── sva_cheatsheet.md           # SystemVerilog Assertion quick reference
    ├── cocotb_cheatsheet.md        # Common cocotb patterns
    └── formal_properties.md        # Useful property templates (FIFO, arbiter, bus)
```

---

## ✅ Checklist

**Testbench patterns**
- [ ] Self-checking template — works for any module
- [ ] Scoreboard pattern — input transaction → expected output queue
- [ ] Randomized stimulus — $urandom with targeted edge cases

**cocotb**
- [ ] Counter test with clock generation, reset, and value check
- [ ] UART TX test — bit-by-bit timing verification
- [ ] Golden-model driven test — Python model vs. RTL, auto-diff

**Formal**
- [ ] FIFO proof — no overflow, no underflow, no data corruption
- [ ] UART TX proof — frame always correct, no spurious transitions
- [ ] Arbiter mutual exclusion proof — two grants never asserted together

---

## 🔑 Formal Verification: What It Actually Means

A testbench checks that your design *works for the cases you thought to test*.

Formal verification proves that your design *works for all possible inputs, forever*.

For a sync FIFO:
```
// Testbench: "I ran 10,000 random transactions and it didn't overflow"
// Formal:    "It is mathematically impossible to overflow"
```

The tool (SymbiYosys) explores every reachable state of your FSM. If the assertion `assert(wr_ptr - rd_ptr <= DEPTH)` is unreachable-to-violate, you get a proof. If it's reachable-to-violate, you get a counterexample trace — and that trace is often a bug you'd never have found with simulation.

Start with BMC (Bounded Model Checking) for quick bug finding. Graduate to `prove` mode for full guarantees.

---

## 🛠️ Setup

```bash
# SymbiYosys + Yosys (formal)
pip install symbiyosys        # or build from source on YosysHQ/sby
# Needs: yosys, boolector/z3/bitwuzla as solvers

# cocotb
pip install cocotb cocotb-bus cocotb-coverage

# Run a formal proof
sby -f formal/fifo_proof/fifo.sby
# ✓ PASS or shows counterexample trace

# Run a cocotb test
cd cocotb/basics && make
```

---

## 📖 Resources

- [SymbiYosys docs](https://symbiyosys.readthedocs.io)
- [ZipCPU: Formal verification of FPGA designs](https://zipcpu.com/blog/2017/10/19/formal-intro.html)
- [cocotb docs](https://docs.cocotb.org)
- [SVA quick reference — Clifford Wolf](http://www.clifford.at/papers/2016/yosys-sv/slides.pdf)
- Sutherland, Davidmann, Flake — *SystemVerilog for Design* (SVA chapters)

---

**← See also:** [03 · Peripherals](https://github.com/YOUR_USERNAME/fpga-03-peripherals) · [04 · RISC-V CPU](https://github.com/YOUR_USERNAME/fpga-04-riscv-cpu) · [05 · SoC](https://github.com/YOUR_USERNAME/fpga-05-soc)
