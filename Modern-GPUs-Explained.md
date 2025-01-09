## What is a GPU?

The *Graphics Processing Unit* (*GPU*) is a hardware component with growing relevance today, and applications in graphic rendering, animation, cryptocurrency mining, and machine learning. These specialized chips are optimized for specific tasks, often complex calculations with massive amounts of data that can be done in parallel.  Today, as computer architecture has advanced and AI/ML has taken center stage, GPUs are often integrated directly onto chips with dedicated memory, and have grown in scale and variety to suit their various purposes.
## What makes them special

We likely have all heard of a *Central Processing Unit* (*CPU*) before, which is designed to handle the vast majority of common computations tasks done by everyday computers and phones. Classically, individual CPUs operate on a *Single Instruction Single Data (SISD)* design, where each instruction operates on one set of data. 

Meanwhile, the GPU is designed to handle a certain variety calculations with high amounts of parallelism and low demand for latency, producing high throughput in these situations at the cost of turnaround time.

![gpuvscpu.png](https://github.com/user-attachments/assets/0d809411-f107-4b16-9c85-e9518ae20eca)

*Above Figure: Simply illustrated difference in core and memory organization between CPUs and GPUs. The larger number of ALUs (represented as green squares) in the GPU is made clear, and the grouping of many ALUs into singular control units with shared cache is also shown.*

| CPU                 | GPU                           |
| ------------------- | ----------------------------- |
| Low Latency         | High Latency                  |
| Low Throughput      | High Throughput               |
| SISD                | SIMD / SIMT                   |
| Most computer tasks | Embarrassingly parallel tasks |

### SIMD
GPUs originally operated on the principle of *Single Instruction Multiple Data*, or *SIMD*, which involves repeating one instruction across thousands to millions of computational parameters. Each computational unit would need to move in *lockstep*, meaning that they would execute the same instruction during the same clock cycle. Each subtask must be independent from the others and easily distributed among separate computations, often called *embarrassingly parallel* tasks. 
For example, as video game models are placed into the world environment, there needs to be a mapping from model space to the real world using coordinate addition operations. A single instruction can be done on up to 5,629 objects for 25,000,000 addition calculations at once using a modern GPU!


### SIMT
More recent GPUs operate on the *SIMT*, or *Single Instruction Multiple Threads* paradigm. Each *thread* does not need to move in *lockstep* with other threads, meaning that each thread has its own program counter. Each *thread* is a lightweight version of a CPU *process* with much lower overhead, simply being a series of instructions to be executed in order.

All threads also have shared memory in an L1 cache, allowing for divergence and resynchronization, along with a reduction in bottlenecks. This reduces issues faced by more complex operations run on separate cores, and hence greater use cases for GPUs.

| SIMD                      | SIMT                           |
| ------------------------- | ------------------------------ |
| Older GPUs                | Most Modern GPUs               |
| Data moves in lockstep    | Data not in lockstep           |
| One shared PC             | Separate PCs                   |
| Synchronization each step | Defined synchronization points |


## Programming for GPUs

*Computer Unified Architecture* (*CUDA*) is a software platform for allowing user-written programs to take full advantage of specialized GPU hardware on Nvidia chips, specifically designed for programs in C/C++.
- **Threads**: CUDA allows code to be broken up into a large number of *threads*, designed to run in parallel on separate GPU cores. 
- **Kernel Functions**: *Kernel Functions* are special CUDA functions that define the computation to be performed on the GPU. 
- **Blocks**: Programs written with CUDA can make use of shared memory between threads in a *block*, as well as global and local memory.

## Modern Example: GA102 Architecture

As an architectural example, we can look at an Nvidia chip released in 2020. Nvidia's GeForce RTX 3090, 3080, 3090ti, 3080ti series cards all rely on the GA102 chip. Interestingly enough, while the whole series has different price points and performance results, they all use the same model of chip, with different numbers of defects during the manufacturing process determining the final card series.
![DieShot.jpg](https://github.com/user-attachments/assets/5c78294c-30c6-4cb4-a26d-cae5aa162c5e)

*Above Figure: Labeled Infrared Image of Nvidia's GA102 Silicon with various cores, memory, cache, and I/O visible*

Each chip is surrounded by 32-bit GDDR6x SDRAM, with a 384-bit wide bus capable of transferring data across the chip at 1.15 TB/s. 
- This is very fast compared to replaceable CPU main memory, with a 64-bit wide bus with speeds up to 64 GB/s. 
- Nvidia accomplished this with 3 different voltage levels and a complex encoding scheme, sending 276 binary bits with 176 ternary bits. 

Each chip also contains 7 *Graphics Processing Clusters* (**GPC**s), each containing:
- 12 *Streaming Multiprocessors* (**SM**s)
- *Ray-tracing* cores
- *Tensor* cores
- *CUDA* cores.

In the bottom section, we can see 2 **L2 Cache** units with only 6 MB of capacity total (relatively little), as well as the **GigaThread Engine** used as a scheduler and task manager. 

The chip as a whole has discrete sections designed for graphics tasks, floating point arithmetic, as well as matrix multiplication. Each task can be handled by a separate specialized core:
- *Tensor cores* are optimized for large matrix multiplication and addition operations for machine learning applications
- *Ray-tracing cores* are used for graphics rendering for animation or video games.

## The Future of GPUs

As complex graphics, computer vision, and machine learning algorithms become all the more prevalent, it is likely GPU hardware will continue to specialize for complex tasks. Increasingly, major tech companies are building out their own chips for their own hardware rather than relying on preexisting hardware produced by other companies.
### Virtual and Augmented Reality

Products such as Apple's **Vision Pro** platform make special use of *System on a Chip (SoC)* designs. *SoC* circuits compress all of a system's components onto one piece of silicon, allowing for increased power and speed with a smaller physical footprint. On the Vision Pro, Apple makes use of an integrated 10-core GPU, as well as a separate neural engine.

Meta's much anticipated new **Orion** Augmented Reality platform packs complex hardware into a small pocket-sized puck and glasses, an impressive feat for such as lightweight product. To do this it makes use of a specialized SoC and a custom designed discrete GPU made in-house at Meta. In fact, in recent years many major tech companies has developed their own in-house GPU hardware to fit specialized tasks.

### Machine Learning

As machine learning based programs enter our daily lives, companies have adapted their hardware to give programmers the tools needed to develop them further. *Tensor Processing Units* are specialized *application-specific integrated circuits* (ASICs) designed to accelerate machine learning workloads. Evolved from the same principle behind the GPU, they offload parallel tasks to external hardware, in this case matrix multiply and accumulate operations. Google's TPU uses specialized machine code generated by the *XLA* just-in-time compiler, directly turning machine learning parameters into usable machine code.

![TPU.png](https://github.com/user-attachments/assets/b7186453-3afc-4bec-9630-a351c22443fa)

*Above Figure: A diagram of Google's TPU converting pixels into input values for matrix multiply and accumulate operations for a simple classification model. Pixel inputs shown as red dots on the left, and matrix multiply and accumulate units shown as a grid.*

Apple's *Neural Engine* technology has also been integrated into everything from MacBooks to iPhones to the Vision Pro, and is an example of a *Neural Processing Unit* (*NPU*). These chips are focused on inference and specifically machine learning parallel processing tasks. They are often optimized for multimedia processing tasks, including speech processing and computer vision operations running on smaller devices.

## References
- [How do Graphics Cards Work? Exploring GPU Architecture (Branch Education)](https://www.youtube.com/watch?v=h9Z4oGN89MU)
- [The GPU Hardware and Software Ecosystem (ENCCS)](https://enccs.github.io/gpu-programming/2-gpu-ecosystem/)
- [What is a GPU? (Amazon Web Services)](https://aws.amazon.com/what-is/gpu/)
- [IR Photographer Shared Die Shots of Nvidia 3000 Series GA102 Silicon (Tom's Hardware, Fritzchens Fritz)](https://www.tomshardware.com/news/infrared-photographer-photos-nvidia-ga102-ampere-silicon)
- [A Look at Modern GPUs #3: The CPU Within (Nemez)](https://www.patreon.com/posts/look-at-modern-3-40705914)
- [Understanding CUDA for GPU Computer (Rakesh Rajpurohit, Medium)](https://medium.com/@rakeshrajpurohit/understanding-cuda-for-gpu-computing-330fa792ca1c)
- [Apple Vision Pro Spec Page (Apple)](https://www.apple.com/apple-vision-pro/specs/)
- [What is System on a Chip (Ansys)](https://www.ansys.com/blog/what-is-system-on-a-chip)
- [Meta Orion - The Future Pulled Forward to Today (Creative Strategies, Ben Bajarin)](https://creativestrategies.com/meta-orion-the-future-pulled-forward-to-today/)
- [Intro to Cloud TPU (Google)](https://cloud.google.com/tpu/docs/intro-to-tpu)
- [Neural Processing Unit (IBM)](https://www.ibm.com/think/topics/neural-processing-unit)