# ved_security_access_controller
Synthesizable Verilog RTL &amp; testbench for an FPGA-based 4-digit PIN Security Access Controller featuring 3-strike lockout, master reset, and 8N1 UART ASCII telemetry (Xilinx Vivado).

FPGA-Based Security Access Controller with UART Telemetry

A modular, synthesizable digital Security Access Controller written in Verilog HDL and verified in Xilinx Vivado. The design validates a 4-digit BCD PIN against a configurable reference code, transmits real-time ASCII status telemetry over an 8N1 UART serial interface, and enforces a permanent hardware lockout after three consecutive failed attempts until a dedicated master reset (hard_reset) is asserted.

Key Features

• Sequential 4-Digit PIN Authentication: Captures four sequential 4-bit BCD digits (digit_in[3:0]) synchronized via single-cycle digit_valid strobes and compares the assembled 16-bit sequence against PREDEFINED_PIN (16'h1234 by default).
• 8N1 UART Serial Telemetry: Automatically transmits human-readable ASCII strings ("ACCESS GRANTED\r\n", "ACCESS DENIED\r\n", and "SYSTEM LOCKED\r\n") at a parameterized baud rate (CLKS_PER_BIT = f_clk / Baud_Rate).
• Three-Strike Lockout & Master Reset: Tracks consecutive authentication failures and locks the system (system_locked = 1) immediately after the 3rd wrong attempt, ignoring all subsequent inputs until hard_reset is asserted.
• Portable RTL: Written in pure IEEE 1364-2005 Verilog with zero vendor-specific IP dependencies—ready for both FPGA prototyping and standard-cell ASIC synthesis.


System Architecture

The design is partitioned into four hierarchical modules to separate control state transitions, variable-length string scheduling, and serial bit framing:
<img width="2580" height="1392" alt="image" src="https://github.com/user-attachments/assets/bec5591d-d820-4df4-a64f-95e5fc1c14ba" />


Module Breakdown

1. security_access_controller: Top-level wrapper exposing PREDEFINED_PIN and CLKS_PER_BIT parameters and interconnecting the control FSM with the UART message subsystem.
  
2.  security_fsm: 9-state synchronous FSM (S_IDLE, S_D1–S_D3, S_CHECK, S_GRANTED, S_DENIED, S_LOCK_MSG, S_LOCKED) managing sequential digit capture, PIN matching, attempt counting, and lockout enforcement.


3. uart_message_controller: 4-state scheduler (M_IDLE, M_SEND, M_WAIT_HIGH, M_WAIT_LOW) mapping 2-bit message codes to combinational ASCII lookup tables (15–16 bytes including \r\n) via tx_busy handshaking.

   
4. uart_tx_core: Parameterized 8N1 UART transmitter framing each byte with 1 active-low Start bit, 8 LSB-first data bits, and 1 active-high Stop bit.




