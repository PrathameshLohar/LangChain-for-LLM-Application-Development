# LangChain for LLM Application Development

This repository provides hands-on experience with developing language model (LLM)-based applications using the LangChain framework. It walks through the core concepts and skills necessary to expand the capabilities of LLMs for real-world applications.

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Learning Path](#learning-path)
3. [Notebooks Overview](#notebooks-overview)
4. [Getting Started](#getting-started)

---

## Repository Structure

The repository is organized as follows:

```
.
├── Data
│   ├── Data.csv
│   └── OutdoorClothingCatalog_1000.csv
├── L1-Model_prompt_parser.ipynb
├── L2-Memory.ipynb
├── L3-Chains.ipynb
├── L4-QnA.ipynb
├── L5-Evaluation.ipynb
├── L6-Agents.ipynb
└── images
    ├── 2-additional-memory-types.png
    ├── 2-memory-types.png
    ├── 3-router-chain.png
    ├── 3-sequential-chains.png
    ├── 4-LLM's-on-docs.png
    └── 4-stuff-method.png
```

* **Data**: Contains sample datasets (`Data.csv` and `OutdoorClothingCatalog_1000.csv`) that are used throughout the notebooks.
* **Notebooks**: A series of Jupyter notebooks covering key concepts in LangChain development.
*  Contains relevant images used to visualize concepts in the notebooks.

---

## Learning Path

By working through the notebooks in this repository, you will gain essential skills in the following areas:

1. **Models, Prompts, and Parsers**: Learn how to call LLMs, craft effective prompts, and parse their responses for application-specific tasks.
2. **Memories for LLMs**: Understand how to use memories to store conversations and manage context limits, helping LLMs to maintain more coherent and useful interactions.
3. **Chains**: Learn how to create and manage sequences of operations, such as chaining multiple LLMs or other tools.
4. **Question Answering over Documents**: Use LLMs to perform document-based question answering, applying LLMs to proprietary data and specific use cases.
5. **Agents**: Explore the emerging power of LLMs as reasoning agents, capable of performing complex decision-making tasks in real-world applications.

---

## Notebooks Overview

### `L1-Model_prompt_parser.ipynb`

In this notebook, you will start by learning how to interact with LLMs, sending prompts and parsing the responses. This foundational step sets the stage for more complex operations down the line.

---

### `L2-Memory.ipynb`

In this section, you will explore the use of **memories** to store interactions, allowing your LLM to retain context across multiple inputs. This is particularly useful when dealing with long-running conversations or tasks that require the LLM to remember prior information.



<p align="center">
  <img src="images/2-memory-types.png" alt="Memory Types" width="500"/>
</p>

<p align="center">
  <img src="images/2-additional-memory-types.png" alt="Additional Memory Types" width="500"/>
</p>

These images explain different memory types and configurations that are important when working with LangChain’s memory management.

---

### `L3-Chains.ipynb`

Chains in LangChain allow you to combine multiple steps into a single process. This notebook walks through how to create and use sequential and router chains to enhance your applications. Learn to design flexible workflows that chain different operations together.



<p align="center">
  <img src="images/3-sequential-chains.png" alt="Sequential Chains" width="550"/>
</p>

<p align="center">
  <img src="images/3-router-chain.png" alt="Router Chain" width="550"/>
</p>

These visualizations help clarify the structure and use of chains.

---

### `L4-QnA.ipynb`

Here, you will apply LLMs to **Question Answering (QA)** tasks, specifically over your proprietary documents or datasets. This is a critical step for developing applications that can answer complex questions based on available data.

<p align="center">
  <img src="images/4-LLM's-on-docs.png" alt="LLMs on Documents" width="550"/>
</p>

<p align="center">
  <img src="images/4-stuff-method.png" alt="Stuff Method" width="500"/>
</p>

This image demonstrates the use of LLMs to process and answer questions from documents.

---

### `L5-Evaluation.ipynb`

Learn how to evaluate the effectiveness of your LLM-based application, focusing on performance metrics and benchmarking. This step ensures your models are producing the best results for your specific use case.

---

### `L6-Agents.ipynb`

In the final notebook, you will dive into **agents**, exploring how LLMs can reason and perform tasks autonomously. This is one of the most powerful features of LangChain, allowing the LLM to act as an agent that can make decisions, call external services, and interact with users.

---

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/langchain-llm-development.git
   ```

2. Install dependencies (in a virtual environment is recommended):

   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter notebooks and start working through the lessons.

---

## Contributing

Feel free to submit issues or pull requests if you have suggestions for improvements or if you encounter any bugs. We appreciate contributions to help improve this resource for the LangChain community.

---

## License

This repository is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.

---