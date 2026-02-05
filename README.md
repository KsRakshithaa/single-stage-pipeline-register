# Single-Stage Pipeline Register (Valid/Ready)

This repository contains a synthesizable SystemVerilog implementation
of a single-stage pipeline register using a standard valid/ready handshake.

## Features
- Handles backpressure correctly
- No data loss or duplication
- Clean reset behavior
- Fully synthesizable RTL

## Interface
- Input side: in_valid, in_ready, in_data
- Output side: out_valid, out_ready, out_data
