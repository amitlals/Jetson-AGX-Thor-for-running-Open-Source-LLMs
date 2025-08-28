# Exploring NVIDIA Jetson AGX Thor: A Guide to Running Open-Source LLMs for Robotics

## Introduction

The NVIDIA Jetson series has revolutionized edge AI and robotics development, offering powerful, compact boards for hands-on learning and prototyping. In this article, we dive into the best Jetson boards for robotics enthusiasts, with a spotlight on the latest flagship—the Jetson AGX Thor. Released in August 2025, the Thor is designed for physical AI, humanoid robots, and generative AI applications. We'll also explore how to run open-source large language models (LLMs) on it, including OpenAI's newly released GPT-OSS family, with step-by-step setup guides. This guide is ideal for beginners and advanced users looking to integrate AI into robotics projects.

Whether you're building autonomous drones, robot arms, or humanoid systems, the Jetson AGX Thor's Blackwell architecture provides unprecedented performance. All information is current as of August 27, 2025.

## Best NVIDIA Jetson Boards for Learning Robotics

NVIDIA's Jetson boards are tailored for AI-driven robotics, supporting tools like JetPack SDK, CUDA, TensorRT, and Isaac ROS for simulation and deployment. Here's a curated list of the best boards, from beginner-friendly to advanced, based on performance, features, and suitability for robotics education.

### Comparison Table

| Board              | AI Performance          | GPU                          | CPU                          | Memory          | Power (W) | Suitability for Robotics Learning                  | Price (Approx.) |
|--------------------|-------------------------|------------------------------|------------------------------|-----------------|-----------|----------------------------------------------------|-----------------|
| Jetson Nano       | 472 GFLOPs             | 128-core Maxwell            | Quad-core ARM Cortex-A57    | 4 GB LPDDR4    | 5–10     | Beginners: Basic AI, vision projects              | $100–150       |
| Jetson Orin Nano  | Up to 67 TOPS          | 512-core Ampere             | 6-core ARM Cortex-A78AE     | 4–8 GB LPDDR5  | 7–25     | Entry-Mid: Generative AI, mobile robots           | ~$500          |
| Jetson Orin NX    | Up to 157 TOPS         | 1024-core Ampere            | 6-core ARM Cortex-A78AE     | 8–16 GB LPDDR5 | 10–40    | Mid: Drones, multi-sensor tasks                   | $300–500       |
| Jetson AGX Orin   | Up to 275 TOPS         | 1024–2048-core Ampere       | 8–12-core ARM Cortex-A78AE  | 32–64 GB LPDDR5| 15–75    | Advanced: Industrial automation                   | $900–2000      |
| Jetson AGX Thor   | Up to 2070 FP4 TFLOPS  | Blackwell architecture      | 14-core ARM Neoverse V3     | 128 GB LPDDR5x | 40–130   | Expert: Humanoid robotics, physical AI            | ~$3499         |

For beginners, start with the Jetson Nano or Orin Nano for affordable experimentation. Advanced users should opt for the AGX Thor for cutting-edge projects.

## Deep Dive into Jetson AGX Thor

The Jetson AGX Thor is NVIDIA's newest robotics powerhouse, announced at GTC 2024 and available since August 25, 2025. It offers 7.5x the AI performance and 3.5x the efficiency of the AGX Orin, making it ideal for generative AI in robotics.

### Key Specifications

| Component       | Details (Developer Kit / T5000 Module)                  |
|-----------------|---------------------------------------------------------|
| **AI Performance** | Up to 2070 FP4 TFLOPS / 1035 FP8 TFLOPS (Sparse)      |
| **GPU**         | NVIDIA Blackwell architecture                          |
| **CPU**         | 14-core ARM Neoverse V3                                |
| **Memory**      | 128 GB LPDDR5x                                         |
| **Storage**     | 1 TB NVMe SSD (expandable)                             |
| **Networking**  | 4x 25 GbE                                              |
| **Interfaces**  | 6x MIPI CSI-2 cameras, PCIe Gen5, USB 3.2, 10GbE/GbE, DisplayPort, UART/SPI/I2C/CAN/GPIO |
| **Power**       | 40–130 W (configurable)                                |
| **Software**    | JetPack SDK, CUDA, TensorRT, Isaac ROS                 |

Early adopters include companies like Boston Dynamics and Figure for humanoid robots. The developer kit costs around $3,499 and is available from NVIDIA's store, Seeed Studio, Arrow Electronics, and others.

## Running Open-Source LLMs on Jetson AGX Thor

The Thor's massive compute power enables local LLM inference for robotics tasks like real-time decision-making and natural language interfaces. Focus on quantized models (INT4/FP4) to fit within 128 GB memory. Recommended tools: Ollama for ease, or TensorRT-LLM for optimization.

### Recommended Open-Source LLMs

| Model                  | Parameters | Memory (Quantized) | Est. Performance | Why Suitable                  |
|------------------------|------------|--------------------|------------------|-------------------------------|
| Llama-3.2-3B-Instruct | 3B        | 1.5–2 GB          | 80–100 tokens/s | Conversational, robotics VLA |
| Phi-3.5-mini-Instruct | 3.8B      | 2–3 GB            | 80–90 tokens/s  | Efficient reasoning          |
| Gemma-2-2B            | 2B        | 1–2 GB            | 90–100 tokens/s | Multilingual, NVIDIA-optimized |
| Mistral-7B-Instruct   | 7B        | 4–5 GB            | 50–70 tokens/s  | Instruction-following        |

## Spotlight on OpenAI's GPT-OSS Models

OpenAI released the GPT-OSS family on August 4, 2025—their first open-weight models since GPT-2. These include **gpt-oss-120b** (120B parameters) and **gpt-oss-20b** (20B parameters), licensed under Apache 2.0. They excel in reasoning, tool use (e.g., web search, code execution), and agentic workflows, making them perfect for robotics on the Thor.

- **gpt-oss-120b**: Matches o4-mini benchmarks; ~60–70 GB unquantized, fits quantized on Thor.
- **gpt-oss-20b**: Lighter version; ~10–12 GB unquantized, ideal for edge robotics.

These text-only models support chain-of-thought (CoT) and structured outputs. Integrate with Isaac ROS for tasks like navigation or sensor fusion.

### Why Choose the GPT-OSS Family?
The GPT-OSS models stand out in the open-source LLM landscape because they bridge the gap between proprietary AI capabilities and community-driven innovation. Released by OpenAI, they leverage the company's expertise in advanced reasoning and tool integration, which were previously locked behind APIs like GPT-4. This makes them particularly sensible for developers and researchers who want high-performance models without ongoing subscription costs or data privacy concerns associated with cloud-based services.

In the context of robotics on the Jetson AGX Thor, GPT-OSS makes even more sense due to its alignment with edge AI needs. The models are optimized for agentic tasks—such as executing Python code for robot control or querying external tools for real-time decision-making—which directly enhances robotic autonomy. For instance, you can fine-tune gpt-oss-20b for specific robotics scenarios like obstacle avoidance or natural language commands, all running locally on Thor's powerful Blackwell GPU without latency from cloud inference.

### Key Benefits of GPT-OSS
- **Open-Weight Accessibility**: Under Apache 2.0, you can freely modify, fine-tune, and deploy the models, fostering innovation in robotics without vendor lock-in.
- **Performance on Edge Hardware**: With quantization support (e.g., mxfp4), they run efficiently on devices like the Thor, achieving high token rates (e.g., 100+ tokens/s for 20b) while fitting in limited memory—ideal for battery-powered robots.
- **Advanced Capabilities**: Superior reasoning, CoT, and tool use enable complex workflows, such as integrating with sensors for Vision Language Action (VLA) or generating code for Isaac ROS pipelines.
- **Cost Savings and Privacy**: Local execution eliminates API fees and keeps sensitive robotics data (e.g., sensor feeds) on-device, crucial for industries like healthcare or manufacturing.
- **Community and Ecosystem Growth**: As OpenAI's first open models in years, they spur collaborations, with early Hugging Face integrations and Jetson-specific optimizations accelerating adoption.
- **Scalability**: Start with the lightweight 20b for prototyping, then scale to 120b for production-level reasoning, all on the same Thor hardware.

Overall, GPT-OSS democratizes advanced AI for robotics, making it a logical choice for anyone pushing the boundaries of physical AI on platforms like the Jetson AGX Thor.

### Setup Guide for GPT-OSS on Jetson AGX Thor

1. **Install JetPack SDK**:
   - Download from [NVIDIA Developer](https://developer.nvidia.com/jetson-downloads) and flash the Thor.

2. **Install Ollama** (Easiest Tool):
   ```bash
   mkdir ~/ollama-data/
   docker run --rm -it -v ${HOME}/ollama-data:/data ghcr.io/nvidia-ai-iot/ollama:r38.2.arm64-sbsa-cu130-24.04
   ```

3. **Download and Run GPT-OSS**:
   - Get weights from Hugging Face (e.g., [gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b)).
   - Run:
     ```bash
     ollama create gpt-oss-20b -f <path-to-model>
     ollama run gpt-oss-20b
     ```

4. **Web Interface (Optional)**:
   ```bash
   docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway ghcr.io/open-webui/open-webui:main
   ```
   Access at `http://<JETSON_IP>:3000`.

5. **Monitor with jtop**:
   ```bash
   sudo jtop
   ```

For **gpt-oss-120b**, apply quantization using llama.cpp or TensorRT-LLM to optimize.

## Conclusion

The Jetson AGX Thor bridges the gap between AI research and real-world robotics, especially with open-source LLMs like GPT-OSS enabling local, efficient inference. Start with the setup guides here to build your next project. For more resources, check NVIDIA's developer forums or OpenAI's model cards.

Would you buy and test it?
