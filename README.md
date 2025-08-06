# AI-Powered Procurement Automation Agent 🚀

[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-blue.svg)](https://opensource.org/licenses/MIT) 
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.31.0-red.svg)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/LangChain-0.1.8-green.svg)](https://www.langchain.com/)
[![Google Gemini 1.5 Pro](https://img.shields.io/badge/Google%20Gemini-1.5%20Pro-orange.svg)](https://ai.google.dev/models/gemini)

## 🌟 Overview: Revolutionizing Procurement with AI

Welcome to the **AI-Powered Procurement Automation Agent**! This cutting-edge web application is designed to transform the traditional procurement process into a streamlined, intelligent, and highly efficient workflow. By harnessing the power of **Generative AI (GenAI)**, specifically **Google Gemini 1.5 Pro**, orchestrated through **LangChain** and a **Retrieval-Augmented Generation (RAG)** architecture, this agent automates every critical stage of procurement.

From initial business requirements to final contract drafting, this tool provides **intelligent, data-driven insights**, significantly reducing manual effort, minimizing errors, and accelerating decision-making for organizations. It's an ideal showcase for leveraging advanced AI to solve complex enterprise challenges.

---

## ✨ Core Capabilities: What It Does

This agent is your end-to-end solution for a smarter procurement journey:

* **Business to Technical Requirements Conversion**: 📝 Translates high-level business needs into precise, actionable technical specifications, ensuring clarity and alignment.
* **Comprehensive RFP Generation**: 📄 Automatically crafts professional Request for Proposal (RFP) documents, complete with detailed technical requirements, timelines, and clear evaluation criteria.
* **Intelligent Vendor Matching & Analysis**: 🔍 Objectively identifies and ranks the most suitable vendors by analyzing historical performance data and aligning capabilities with project needs.
* **Professional Tender Email Generation**: 📧 Drafts clear, concise, and professional tender emails, ready to be sent to prospective suppliers.
* **Bid Evaluation with Interactive Visualizations**: 📊 Compares and evaluates received bids against multiple criteria (price, quality, timeline) and presents insights through dynamic, interactive charts.
* **Negotiation Strategy Development**: 🤝 Develops strategic negotiation points, including **BATNA (Best Alternative To a Negotiated Agreement)** analysis, to empower your team for optimal outcomes.
* **Risk Assessment & Contract Drafting**: ⚠️ Identifies potential procurement risks and drafts essential contract clauses for effective mitigation and robust performance guarantees.
* **Intuitive User Interface**: ✨ Built with **Streamlit** to offer a seamless, stage-by-stage guided experience, making complex processes simple and accessible.

---

## ⚙️ Under the Hood: Architecture & Technologies

This robust application is powered by a modern and integrated tech stack:

* **Frontend**: **Streamlit** with custom CSS for a sleek, responsive, and interactive user interface.
* **NLP Engine**: **Google Generative AI** (`gemini-1.5-pro-latest`) serves as the brain, driving advanced natural language processing and content generation across all procurement stages.
* **Vector Database**: **FAISS** (Facebook AI Similarity Search) ensures efficient and rapid retrieval of relevant procurement knowledge and vendor data within the RAG pipeline.
* **Framework**: **LangChain** orchestrates the entire intelligence, managing complex multi-stage prompts, streamlining RAG processes, and ensuring seamless integration between the LLM and vector store.
* **Visualizations**: **Plotly** is utilized for creating dynamic and insightful charts, providing clear visual summaries for bid evaluation and vendor performance.
* **Data Handling**: **Pandas** is employed for efficient structured data manipulation and analysis, ensuring data integrity throughout the process.

---

## 🚀 Getting Started: Set Up & Run

Follow these steps to get the Procurement Automation Agent up and running on your local machine.

### Prerequisites

* Python 3.9+
* `pip` (Python package installer)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/AI-Procurement-Automation.git](https://github.com/your-username/AI-Procurement-Automation.git)
    cd AI-Procurement-Automation
    ```

2.  **Create a virtual environment (recommended for dependency isolation):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: `venv\Scripts\activate`
    ```

3.  **Install dependencies:**
    Create a `requirements.txt` file in your project root with the following content:
    ```
    streamlit==1.31.0
    langchain==0.1.8
    langchain-google-genai==0.0.7
    faiss-cpu==1.7.4 # Use faiss-gpu if you have a compatible GPU for faster performance
    numpy==1.26.3
    plotly==5.18.0
    pandas==2.1.4
    python-docx # Required for .docx file handling
    PyPDF2 # Required for .pdf file handling
    ```
    Then, install them:
    ```bash
    pip install -r requirements.txt
    ```

### Configuration

1.  **Set your Google API Key:**
    The application requires a Google API Key to access the Gemini 1.5 Pro model. Obtain yours from the [Google AI Studio](https://ai.google.dev/).

    Set it as an environment variable (replace `"YOUR_API_KEY_HERE"` with your actual key):
    ```bash
    export GOOGLE_API_KEY="YOUR_API_KEY_HERE"
    ```
    (On Windows Command Prompt: `set GOOGLE_API_KEY="YOUR_API_KEY_HERE"` | On PowerShell: `$env:GOOGLE_API_KEY="YOUR_API_KEY_HERE"`)

    *Alternatively, the app will prompt you for the API key if it's not set in your environment.*

### Running the Application

1.  **Launch the Streamlit app:**
    ```bash
    streamlit run procurement-agentv3.py
    ```

    The application will automatically open in your default web browser at `http://localhost:8501`.

---

## 💡 How to Use: A Guided Procurement Journey

The application provides a step-by-step guided experience through the entire procurement process. Simply navigate using the sidebar and provide the requested information at each stage:

1.  **Business to Technical Requirements**: Input your high-level business needs, and watch them transform into detailed technical specifications.
2.  **RFP Generation**: Generate a comprehensive Request for Proposal document based on the refined technical requirements.
3.  **Vendor Matching**: Leverage AI to analyze historical data, identify, and rank the most suitable suppliers for your project.
4.  **Tender Email Generation**: Instantly draft professional and clear tender emails to communicate with potential vendors.
5.  **Bid Evaluation**: Compare and evaluate received bids using intuitive interfaces and interactive visualizations to make informed decisions.
6.  **Negotiation Strategy**: Develop robust negotiation tactics, including a critical BATNA analysis, to secure the best possible terms.
7.  **Risk Assessment & Contract Drafting**: Assess potential risks associated with vendors and projects, and generate key contract clauses for robust agreements.

---

## 🤝 Contributing: Join the Evolution!

We welcome contributions to make this Procurement Automation Agent even more powerful! If you have ideas for improvements, bug fixes, or exciting new features, please feel free to:

* Open an [Issue](https://github.com/your-username/AI-Procurement-Automation/issues) to report bugs or suggest enhancements.
* Submit a [Pull Request](https://github.com/your-username/AI-Procurement-Automation/pulls) with your code changes.

Let's build the future of procurement together!

---

## 📄 License

This project is released under a **Proprietary License**. Please review the license file for details.

---

## 📧 Contact

For any questions, support, or feature requests, please open an issue in this repository. We're here to help!
