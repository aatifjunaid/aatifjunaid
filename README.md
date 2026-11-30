# Hi, I'm Aatif Junaid

Electronics & Communication Engineering graduate (B.Tech, NSUT). 
My engineering background is in RTL design, processor architecture, verification and signal processing/ML.

## Research
**Beyond Ideal Channels: Fading Robustness of Hybrid Knowledge–Data-Driven Modulation Classification with Randomised-Channel Training** | B.Tech Project (BTP), NSUT | MATLAB, Python, Deep Learning
    
    *Paper in preparation.*

- Tested the hybrid (HKDD) modulation classifier under simulated Rayleigh/Rician multipath fading on a 12-class task. It had only been evaluated on channels without fading, and its accuracy drops from 92.1% to 30.0% under three-path Rayleigh fading.
- Proposed per-frame randomised-channel training (random multipath, line-of-sight strength and Doppler for every frame). It adds 13–23 points on unseen Doppler channels at a cost of about 3 points on benign channels.
- The gain holds across six architectures, including re-implemented MCLDNN and PET-CGDNN, each validated to within 0.5 points of its published accuracy.
- With randomised training, HKDD outperforms both IEEE baselines by 3.7–12.2 points under Doppler.
- A Transformer I/Q branch adds no robustness, and 20 of the 228 handcrafted features suffice in the hybrid model.
- Long delay spread remains unsolved (all models reach at most 38%).

## Projects
**Sales and Delivery Dashboard** | Power BI, DAX
- Built an interactive dashboard on retail (Superstore) order data covering 4,922 orders, tracking sales and delivery KPIs by region, category and month.

**5-Stage Pipelined RISC-V (RV32I) Core** | Verilog, SystemVerilog, SVA
- 5-stage pipeline with data forwarding, a 1-cycle load-use stall and branch flush.
- Self-checking testbench against a single-cycle reference model (5/5 programs passing) plus 4 SVA assertions.

**Synchronous FIFO Verification** | SystemVerilog, SVA, Functional Coverage, Xcelium
- Class-based constrained-random testbench with scoreboard, 17 bound SVA assertions and 4 covergroups.
- 100% functional coverage; caught all 10 injected RTL bugs.

**UART Transmitter** | Verilog, FSM, Yosys
- FSM-based transmitter with a parameterized baud rate, self-checking testbench (15 tests passing).
- Synthesized with Yosys to a gate-level netlist (171 cells, 34 flip-flops).

**Blind Assistance Wearable Device** | Arduino, C++
- Wearable obstacle and elevation-change detector using dual ultrasonic sensors and 5 priority-based buzzer alerts.

**Other:** ChargeNow (EV slot finder, Flask) · WhatsApp Sentiment Analyzer (Scikit-learn, Streamlit) · PDF Summarizer with Q&A (NLP, built at NTPC)

## Skills
- **Analytics:** Power BI, DAX
- **Hardware:** Verilog, SystemVerilog, SVA, constrained-random verification, functional coverage, Yosys, Xcelium, Icarus Verilog
- **Programming:** Python, C/C++, Tcl, MATLAB
- **Data/ML:** Scikit-learn, Hugging Face, Streamlit
- **Tools:** Git, GitHub, LTSpice, Arduino

## Experience
- Summer Intern, BHEL, Noida (Jun–Jul 2026)
- Summer Intern/Trainee, NTPC Limited, Noida (Jun–Jul 2025)
