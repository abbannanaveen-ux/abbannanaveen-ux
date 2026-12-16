# Hi, I'm Naveen Abbanna 👋

**ECE '26 Graduate | Aspiring ASIC / Design / SoC Verification Engineer ** based in Bengaluru, India.  
I build SystemVerilog & UVM testbenches, self-checking scoreboards, and regression flows to catch protocol and corner-case bugs before tape-out.

---

## 🛠️ Verification & Design Toolkit

* **Languages & Methodologies:** SystemVerilog, Verilog, UVM, SystemVerilog Assertions (SVA), Constrained-Random Testing, Coverage-Driven Verification (CDV)
* **Protocols & Blocks:** AMBA APB, SPI, Dual-Port RAM, Multi-Chip RAM SoC, FSMs
* **EDA & Debug Tools:** Synopsys VCS, Verdi, Mentor QuestaSim, Cadence Xcelium, Xilinx Vivado, Intel Quartus Prime
* **Scripting & Automation:** Python, TCL, C/C++, Shell, GNU Make

---

## 🚀 Featured Verification Projects

* **[APB-Based SPI Protocol Verification (UVM)](https://github.com/abbannanaveen-ux/APB_SPI_Protocol_Verification_UVM)** — Verifies an APB-to-SPI bridge across SPI clock modes (`CPOL`/`CPHA`), with dedicated APB/SPI agents, a self-checking scoreboard, FSDB waveform dumping, and `Makefile`-driven regressions.
* **UVM Verification Environment for 4-Chip RAM SoC** — Multi-agent UVM environment (4 write agents, 4 read agents, virtual sequencer, config objects, constrained-random + directed virtual sequences, scoreboard, covergroups, and merged coverage in VCS/Questa).
* **Dual-Port RAM Verification Environment** — Class-based SystemVerilog testbench with mailboxes/virtual interfaces, constrained-random stimulus, reference model, scoreboard, and functional coverage.

---

## 💡 How I Approach Verification

* **Check thoroughly, fail loudly:** Build self-checking scoreboards and reference models that flag mismatches as real errors rather than letting subtle bugs slip past.
* **Debug down to the waveform & counter:** Track issues from UVM logs into Verdi/Questa waveforms—whether that means fixing clocking-block sampling, counter bit-widths, or transaction ordering.
* **Keep repos reproducible:** Structure directories cleanly, ignore simulation artifacts with `.gitignore`, and document test plans and run commands in each `README.md`.

---

## 📫 Connect

* **LinkedIn:** [https://www.linkedin.com/in/naveenabbanna]
* **Email:** abbannanaveen@gmail.com
