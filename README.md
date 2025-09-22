# 🔒 AES-128 Hardware Accelerator for Microwatt

## 📌 Abstract
This project extends the **Microwatt OpenPOWER CPU** with a **hardware AES-128 encryption accelerator**.  
The accelerator is implemented as a **memory-mapped Wishbone peripheral** that performs AES-128 block encryption in hardware.  

The CPU writes plaintext and a secret key into registers, triggers the accelerator, and reads back the ciphertext once encryption is complete.  
This reduces the cycle count compared to software-only AES implementations and demonstrates the usefulness of **custom accelerators in open-source CPUs**.  

---

## 🎯 Goals
- ✅ Implement an **AES-128 encryption core** in VHDL/Verilog.  
- ✅ Integrate it as a **memory-mapped peripheral** connected to Microwatt.  
- ✅ Provide a **simple driver in C** to offload encryption from the CPU.  
- ✅ Compare **software AES vs hardware AES** performance.  
- ✅ Deliver clear documentation, testbenches, and demo programs.  

---

## 🔧 Technical Approach
1. **Peripheral Interface**  
   - Use **Wishbone bus** to connect AES block to Microwatt.  
   - Memory-mapped registers:  
     - `0x00`: Control/Status (start, done)  
     - `0x04-0x13`: Key (128-bit, 4 words)  
     - `0x14-0x23`: Plaintext input (128-bit, 4 words)  
     - `0x24-0x33`: Ciphertext output (128-bit, 4 words)  

2. **AES Core**  
   - Implements standard AES-128 encryption (10 rounds).  
   - Supports **ECB mode** for simplicity.  

3. **Software Driver**  
   - Write key and plaintext via MMIO.  
   - Trigger AES computation.  
   - Poll for completion and read ciphertext.  

4. **Benchmarking**  
   - Compare encryption of multiple blocks in:  
     - (a) pure software AES (C implementation)  
     - (b) hardware accelerator via MMIO.  
   - Measure cycle counts and throughput.  

---

## 📅 Timeline
- **Week 1**: Study Microwatt bus + design AES peripheral interface.  
- **Week 2**: Implement AES-128 core + unit testbenches.  
- **Week 3**: Integrate peripheral with Microwatt, write C driver.  
- **Week 4**: Run benchmarks, verify correctness, prepare final documentation + demo video.  

---

## ✅ Deliverables
- VHDL/Verilog source code for AES-128 accelerator.  
- Wishbone peripheral wrapper.  
- Simulation testbenches for AES correctness.  
- C driver and example programs.  
- Benchmark results (software vs hardware AES).  
- Demo video + screenshots.  

---

## 🌟 Expected Impact
- Demonstrates the **flexibility of Microwatt** by integrating a real-world cryptographic accelerator.  
- Provides a **foundation for security-focused extensions** like AES-256, SHA, or RSA accelerators.  
- Easy to reproduce and extend by other open-source hardware enthusiasts.  

---

## 📚 References
- [Microwatt GitHub](https://github.com/antonblanchard/microwatt)  
- [AES Algorithm Specification (FIPS-197)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf)  
- [Wishbone Bus Specification](https://cdn.opencores.org/downloads/wbspec_b4.pdf)  

---

