# File Analysis and Code Execution

## Learning Objectives

- Use assistants' sandboxed code execution for data analysis and file conversion.
- Upload and analyze PDFs, spreadsheets, images, and code.
- Verify AI-generated analyses.

## Theory

### How It Works

When code execution is enabled, the model writes and runs code (usually Python) in a **sandboxed container**: it reads your uploaded files, computes, creates charts, and writes output files. The model sees the outputs (including errors) and iterates. This is a small **agent loop** (Module 13).

Typical capabilities:

- Data cleaning, statistics, and charts (pandas, matplotlib).
- File conversion (CSV ↔ Excel, PDF text extraction, image processing).
- Creating documents (with Skills, Module 9.03).
- Running and testing code snippets.

### Why It Improves Accuracy

LLMs are unreliable at mental arithmetic on large data. Code execution moves the computation into **deterministic code**. The model plans, and Python computes.

### Verification Checklist

1. Ask to **see the code**. Read it.
2. Check the **data loading:** row counts, column types, missing values.
3. Validate **one number by hand** (or with your own script).
4. Watch for **silent assumptions** (dropping rows, wrong aggregations, time zones).
5. Ask for **limitations** of the analysis.

### Limits

Upload size limits, no internet inside some sandboxes, session timeouts, and package availability.

## Practice

### 🧪 Lab 1: Exploratory Data Analysis

Upload a public dataset (e.g., the Kaggle *Stack Overflow Developer Survey* subset, or your own spreadsheet). Ask for a full EDA with five charts and three insights. Then reproduce two of the numbers locally with your own pandas code.

### 🧪 Lab 2: PDF to Structured Data

Upload a PDF with tables (e.g., a public annual report). Extract one table to CSV. Compare the extraction with the source and count the errors.

### 🧪 Lab 3: Same Analysis, Three Tools

Run the same analysis request in Claude, ChatGPT, and Gemini. Compare the correctness, chart quality, and transparency of the code.

## Key Takeaways

- Code execution turns the assistant into an analyst that computes instead of guessing.
- Always inspect the code and spot-check the numbers.

## References

- Claude Help Center: *Code execution and file creation*.
- OpenAI Help: *Data analysis with ChatGPT*.
- Gemini Help: *Analyze files and data*.
