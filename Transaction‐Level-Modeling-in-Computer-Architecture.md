# Transaction-Level Modeling in Computer Architecture
System-on-a-Chip’s (SOCs) [1] have played a large role in the advancement of computing in our daily lives. From computers as specialized as embedded systems on door locks to those as versatile as mobile phones; Even the systems behind the massive data centers on which LLM’s are trained rely on the advancing complexity and efficiency of SOCs. The all-time high demand for SOC architecture advancement has led to tighter and tighter turnaround time requirements. However, current gate-level modeling [2] techniques can take months to years for complex systems. Additionally, many early applications for these models do not require the cycle-accurate [3] computation and communication that they provide. For example, software developers hoping to test code on a platform based on the design specifications may only need approximate timing. 

Transaction-Level Modeling (TLM) is a high-level abstraction technique that models data exchanges as "transactions" between components, abstracting away low-level signal details and precise timing to enable faster simulation by orders of magnitude. By abstracting low-level details while maintaining functional accuracy, Transaction-Level Models (TLMs) can still be used for system verification and hardware-software codesign. Thus, Transaction-Level Modeling can be utilized to greatly accelerate the innovation of SOCs in the future.   

## The Transaction
The core concept of TLM is the transaction [5]—an abstraction for communication. As the name implies, TLMs operate at the transaction level, abstracting away low-level details of communication. 

```
// RTL [4] model of data transfer over a bus
void Bus::transfer_data_rtl(sc_uint<8> data) {
    for (int i = 0; i < 8; i++) {
        wait(clk.posedge_event());  // Wait for clock edge
        data_line.write(data[i]);    // Transfer bit-by-bit
        ack.write(true);             // Acknowledge signal
        wait(clk.negedge_event());   // Wait for clock edge
        ack.write(false);            // Reset acknowledge
    }
}

// TLM model of data transfer over a bus
void Bus::transfer_data_tlm(sc_uint<8> data) {
    tlm::tlm_generic_payload trans;
    trans.set_data_ptr(reinterpret_cast<unsigned char*>(&data));
    trans.set_data_length(8);           // Set data length for transfer
    socket->b_transport(trans, delay);  // Send transaction
}
```
*Figure 1. RTL vs. TLM data transfers*

For instance, consider a data transfer over a bus. At the RTL level, which models the physical implementation, the model would include clock signals, an "ack" signal, and a bit-by-bit transfer of data. In TLM, however, the same data transfer can be represented by a simple function call, eliminating low-level signals and timing. This approach preserves the overall functionality of the communication while greatly reducing the complexity of the model.

While abstracting communication as transactions allows for significant performance increases, it still preserves crucial functionalities that algorithmic design abstraction does not. Because algorithmic-level models typically represent only the algorithms and control flow of a system, they may not model details such as data dependencies and operation latencies. On the other hand, transactions can be made both in parallel and sequentially, and delays can be included. Software developers may rely on these details to be accurate to the final product to avoid added debugging. 

## Integrating TLM in the Design Flow
![evolution of a TLM design](https://accellera.org/images/resources/articles/icdesigntrans/evolution.gif)  
*Figure 2. TLM Design and Verification Flow (accelera)*

TLM can be integrated into the design flow between RTL and algorithmic modeling. In this type of design flow, the TLM simulation can be used to test low-level details such as data transfer protocols and hardware/software components while working months ahead of the RTL model. To illustrate this, we can walk through an example system design flow which incorporates TLM.
The design would start with outlining system requirements and specifications which would apply to models at each level of the design flow. If these change, all models must be modified accordingly. 
At the next level would be an algorithmic model done in MATLAB or C/C++. Components would be tested as black boxes and their interactions would not be prioritized in this model. Instead, the control flow and algorithms would be verified. 
A  [6] TLM Simulation would comprise the next level. In this model, components are compartmentalized as processes. Intra-process communication would be modeled with transactions, and the core functionality of the components would be transparent. At this level, different architectural decisions can be made. For example, bus widths, register sizes, and communication protocols could be modified in this model. 
Individual components at this stage could also be modeled using RTL, while communications stay abstracted using TLM. Integration tests can be run, and performance analysis can be done. 
Finally, at the RTL level, microarchitecture verification such as gate-level verification and timing analysis can be done. 

After top-down design, meet-in-the-middle design can be employed. As the IP implementations change, certain details may change at the transaction level. For example, certain IPs may need added registers or interfaces based on debugging needs. Thus, the transaction-level details can be changed to meet both the lower level needs and the higher level system design. 

## A TLM Code Example in SystemC 
```
struct CPU : sc_module {
    tlm_utils::simple_initiator_socket<CPU> socket; // Initiator socket for transactions

    SC_CTOR(CPU) : socket("socket") {
        SC_THREAD(run); // Start the CPU thread to send transactions
    }

    void run() {
        tlm_generic_payload trans; // Transaction object
        sc_time delay = SC_ZERO_TIME; // No delay initially

        // 1. Write Transaction
        int write_data = 42;
        trans.set_command(TLM_WRITE_COMMAND); // Set command to WRITE
        trans.set_address(0x100); // Set memory address
        trans.set_data_ptr(reinterpret_cast<unsigned char*>(&write_data)); // Set data pointer
        trans.set_data_length(4); // Set data length

        cout << "CPU: Writing data = " << write_data << " to address 0x100" << endl;
        socket->b_transport(trans, delay); // Send the transaction

        // 2. Read Transaction
        int read_data;
        trans.set_command(TLM_READ_COMMAND); // Set command to READ
        trans.set_address(0x100); // Set memory address
        trans.set_data_ptr(reinterpret_cast<unsigned char*>(&read_data)); // Set data pointer

        cout << "CPU: Reading data from address 0x100" << endl;
        socket->b_transport(trans, delay); // Send the transaction

        cout << "CPU: Read data = " << read_data << endl;
    }
};
```

In this struct, a CPU module is defined in SystemC. Importantly, it uses the TLM library to model a command issued by the CPU as a transaction. In this case, the transaction has an address, a data pointer, and a size. The blocking transport (b_transport) function allows transactions to be processed in a simplified, high-level sequence, making it easier to model data flow without simulating individual clock cycles or signals.

```
struct Memory : sc_module {
    tlm_utils::simple_target_socket<Memory> socket; // Target socket for receiving transactions
    int mem[256]; // Simple memory array

    SC_CTOR(Memory) : socket("socket") {
        socket.register_b_transport(this, &Memory::b_transport); // Register transport method
    }

    void b_transport(tlm_generic_payload& trans, sc_time& delay) {
        tlm_command cmd = trans.get_command(); // Get command type (READ or WRITE)
        sc_dt::uint64 addr = trans.get_address() / 4; // Get address and divide for word addressing
        unsigned char* data_ptr = trans.get_data_ptr(); // Get data pointer

        if (cmd == TLM_WRITE_COMMAND) {
            // WRITE command: store data at address
            int* data = reinterpret_cast<int*>(data_ptr);
            mem[addr] = *data;
            cout << "Memory: Stored data = " << *data << " at address 0x" << hex << addr * 4 << endl;
        }
        else if (cmd == TLM_READ_COMMAND) {
            // READ command: retrieve data from address
            int* data = reinterpret_cast<int*>(data_ptr);
            *data = mem[addr];
            cout << "Memory: Retrieved data = " << *data << " from address 0x" << hex << addr * 4 << endl;
        }

        // Set transaction status to OK
        trans.set_response_status(TLM_OK_RESPONSE);
    }
};
```
In this code segment, the Memory module is defined. The CPU and Memory use target-initiator socket binding, which is a type of connection that can be made which allows for transactions between the two modules. The CPU is the initiator, or the sender, and the Memory is the target, or the receiver. The transaction-level abstraction in TLM allows the CPU and Memory modules to focus on what data is transferred rather than how the signal timing or other low-level details are managed, simplifying the logic and emphasizing system behavior.

```
SC_MODULE(Top) {
    CPU cpu;        // Instantiate CPU
    Memory memory;  // Instantiate Memory

    SC_CTOR(Top) : cpu("CPU"), memory("Memory") {
        // Connect CPU's socket to Memory's socket
        cpu.socket.bind(memory.socket);
    }
};

int sc_main(int argc, char* argv[]) {
    Top top("top"); // Create top module
    sc_start();     // Start the SystemC simulation
    return 0;
}
```

Finally, the Top module is a testbench or model of the top-level chip. In the constructor of the top-level chip object, a connection is made between the CPU and memory, modeling a hardware bus. 
In a more complex model, the top-level chiplet would call the constructors for all of the modules on the chip, such as different types of memory and logic blocks. Additionally, more connections would be made between these modules. 
The user could modify which modules were included, the implementations of these modules, and the connections between them. Then, they could write testbench top-level modules which could test the functionality of interactions between these modules. With this approach, extensive testing and performance evaluation of different system designs can be done before the RTL design is complete.

## Limitations and Conclusion
As demonstrated, TLM is a powerful technique which can expedite the SoC design process. It offers simulation speed improvement and system validation higher up in the design flow. However, it is not without its limitations.  
Since TLMs are not cycle-accurate, RTL models (or other cycle-accurate models) must still be made for timing verification. To account for this, teams which choose to utilize TLM can allocate less resources to RTL modeling, leading to a net productivity increase. 
As a relatively new technique, TLM may be utilized differently between users, causing poor model reusability. Although an established TLM standard has greatly improved the capability for companies and teams to collaborate and share models, this standard is rapidly evolving. 
Despite these pitfalls, TLM remains a growing technique in the world of computer architecture design, and for good reason. As the standards mature, TLM will certainly become a key topic in computer architecture design. Companies like NVIDIA and Intel already use TLM to rapidly prototype and validate GPU architectures before committing to costly RTL implementations.   
## Key Terms and Advanced Topics
---

#### **1. System-on-a-Chip (SoC)**  
A single integrated circuit that consolidates multiple components of a computer system, such as processors, memory, and I/O controllers, onto a single chip. SoCs are used in diverse applications, including mobile phones and IoT devices.

---

#### **2. Gate-Level Modeling**  
A low-level hardware design technique that models the logical gates and timing of a digital circuit. While highly accurate, it is computationally expensive and time-consuming, especially for complex systems.

---

#### **3. Cycle-Accurate**
A level of simulation or modeling in which the behavior of a system is represented with precise timing down to individual clock cycles. Cycle-accurate models are essential for validating the exact timing relationships and performance of hardware systems but are computationally expensive compared to higher-level abstractions like TLM.

#### **4. Register Transfer Level (RTL)**  
A mid-level hardware design abstraction that represents the flow of data between registers using clocked operations. RTL is commonly used for cycle-accurate simulations and hardware synthesis.

---

#### **5. Transactions**  
High-level representations of data exchanges between hardware components, typically encapsulating details like the address, data payload, and command type (e.g., read or write).

---

#### **6. SystemC**  
A C++-based modeling language and library for system-level design. It provides a platform for simulating hardware/software systems and supports TLM through its extensions.

---

#### **7. TLM-2.0**  
A widely used standard developed by the Accellera Systems Initiative for Transaction-Level Modeling. It defines interfaces, protocols, and guidelines for creating interoperable TLM-based models.

---

#### **8. Initiator and Target Sockets**  
In TLM, components communicate through initiator and target sockets:
- **Initiator Socket:** Initiates transactions (e.g., a CPU sending a memory request).  
- **Target Socket:** Responds to transactions (e.g., memory receiving and processing the request).

---

#### **9. Approximately Timed (AT) Models**
A type of TLM abstraction where timing details, such as communication latencies and delays, are explicitly modeled at a high level. AT models provide finer-grained timing compared to LT but still abstract away individual clock cycles, making them suitable for performance analysis and limited synchronization between components.

---

#### **10. Loosely Timed (LT) Models**
A type of TLM abstraction that prioritizes simulation speed by representing communication with coarse-grained timing markers or blocking transactions. LT models focus on functional correctness and general sequencing but abstract most timing details, making them faster but less detailed than AT models.



---


### Dive in to TLM with SystemC: 
https://www.learnsystemc.com/
https://www.accellera.org/images/downloads/standards/systemc/TLM_2_0_LRM.pdf

---
## References:  
https://community.cadence.com/cadence_blogs_8/b/fv/posts/tlm-driven-design-and-verification-solution
https://accellera.org/resources/articles/icdesigntrans
https://www.cecs.uci.edu/conference_proceedings/isss_2003/cai_transaction.pdf
https://systemc.org/overview/systemc-tlm/
https://eprints.soton.ac.uk/263822/1/jpms-memocode07.pdf