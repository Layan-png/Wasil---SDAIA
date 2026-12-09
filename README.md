# Wasil | واصل

### Building AI Agent Systems

**Developer:** Layan Altuwayhir  
**Project type:** Individual capstone project  
**Training program:** Building AI Agent Systems  
**Academy:** SDAIA Academy  
**Session:** December 2026

## Project Overview

Wasil is a digital assistant designed to handle passenger inquiries for Darb, a fictional public transportation authority, in both Arabic and English.

It helps passengers check trip status, understand fare and refund policies, and submit complaint tickets in a simulated training environment.

When information is missing or a policy cannot be verified, Wasil is designed to avoid providing unsupported answers.

This project is an educational prototype developed over four days as part of SDAIA Academy's Building AI Agent Systems course, based on the AE-203 course labs.

## Objectives

- Develop a bilingual AI assistant for public transportation services.
- Extract and validate information from passenger messages.
- Retrieve trip information and transportation policies.
- Handle passenger complaints using tools.
- Provide answers supported by policy references.
- Protect personal information and handle unsafe requests.
- Evaluate and improve the assistant's performance.
- Provide a functional API for testing the assistant.

## Application Demonstration

The Wasil API was successfully tested using FastAPI and Swagger UI through Google Colab.

### 1. API Interface

The main interface provides access to the assistant's available API endpoints.

![Wasil API Interface](./wasil_interface.webp.png)

### 2. Example Request

The passenger asks about the maximum daily fare when paying by card.

![Wasil Example Request](./wasil_request.webp.png)

### 3. API Response

Wasil returns the daily fare limit of SAR 16, supported by policy reference P02.1.

![Wasil API Response](./wasil_response.webp.png)

## Key Results

### Final Evaluation

The final system was evaluated using 42 test cases, including two additional custom cases.

| Evaluation Category | Passed Cases | Success Rate |
|---|---:|---:|
| Structured Information Extraction | 16/16 | 100% |
| Tool Calling | 10/10 | 100% |
| Grounded Answers | 11/16 | 68.75% |
| **Overall** | **37/42** | **88.10%** |

### Performance Improvement

Increasing the maximum number of agent steps from two to four allowed the assistant to complete more tasks successfully.

| Metric | Initial Configuration | Final Configuration |
|---|---:|---:|
| Maximum Agent Steps | 2 | 4 |
| Successful Tool Cases | 0/10 | 10/10 |
| Passed Test Cases | 27/42 | 37/42 |
| Overall Success Rate | 64.29% | 88.10% |

The overall success rate improved by **23.81 percentage points**.

### Abstention Threshold

Two threshold settings were compared to evaluate when the assistant should avoid answering questions without sufficient supporting information.

| Threshold | Passed Cases | Success Rate |
|---|---:|---:|
| 6 | 37/42 | 88.10% |
| 4 | 36/42 | 85.71% |

Threshold 6 was retained because it achieved better overall results.

### Safety and Service Testing

- All 24 risky test cases were detected.
- No risky cases were missed in the supplied safety evaluation.
- One false positive occurred among six safe test cases.
- The assistant successfully abstained from an out-of-scope request.
- API input validation and service verification tests were completed.
- The interactive Swagger UI was successfully tested.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Project development |
| Google Colab | Implementation and experimentation |
| Pydantic | Data validation |
| Pandas | Data analysis and evaluation |
| JSON Schema | Structured data definition |
| LLMs | Language processing concepts |
| RAG | Retrieving relevant information for answers |
| FastAPI | API development |
| Swagger UI | Interactive API testing |
| Git and GitHub | Version control and project documentation |

## Project Development

### Day 1 — LLM Fundamentals

- Compared token usage across Arabic and English messages.
- Estimated model costs based on token consumption.
- Explored latency and response speed.
- Defined the assistant's identity and instructions.

### Day 2 — Structured Extraction and Tool Calling

- Worked with Pydantic and JSON schemas.
- Tested and validated structured outputs.
- Compared different repair attempts.
- Tested transportation tools and complaint registration.
- Evaluated the agent's step limit.

### Day 3 — Retrieval and Grounded Answers

- Compared document chunk sizes.
- Evaluated keyword, vector, and hybrid search.
- Tested policy references and citation validation.
- Compared abstention thresholds.

### Day 4 — Evaluation and Deployment

- Evaluated the complete assistant.
- Added two custom evaluation cases.
- Conducted safety and privacy tests.
- Tested the API using Swagger UI.
- Analyzed the final results and prepared the submission package.

## Repository Structure

```text
Wasil---SDAIA/
├── Layan_Altuwayhir_SDAIA_AI_Agent_.ipynb
├── ليان سلمان الطويهر_SDAIA_AI_Agent_.ipynb
├── Data/
│   ├── eval/
│   ├── policies/
│   ├── questions/
│   ├── reference/
│   ├── safety/
│   ├── messages.jsonl
│   ├── network.json
│   └── policies_index.json
├── docs/
│   └── technical_documentation.md
├── evidence/
├── wasil.py
├── darb.py
├── llm.py
├── student_service.py
├── project.json
├── cases.json
├── evaluate.py
├── verify_service.py
├── runs.jsonl
├── requirements.txt
├── pyproject.toml
├── uv.lock
├── wasil_interface.webp.png
├── wasil_request.webp.png
├── wasil_response.webp.png
├── Wasil_Day4.zip
└── README.md
```

## Dataset and Model

### Dataset

The project uses synthetic public transportation data provided by the AE-203 training course.

The dataset includes:

- Passenger messages in Arabic and English.
- Transportation routes and network information.
- Fare and refund policies.
- Passenger complaint examples.
- Evaluation questions and expected answers.
- Safety and privacy test cases.

The final evaluation contains 42 test cases, including two custom cases added during the project.

### Model

The project uses a simulated language model provided by the training course.

| Configuration | Selected Value |
|---|---|
| Model Provider | Scripted |
| Model | Scripted Stand-in |
| Prompt Version | v3 |
| Retrieval Method | Hybrid Search |
| Chunk Size | 300 |
| Retrieved Results (K) | 4 |
| Maximum Agent Steps | 4 |
| Repair Attempts | 1 |
| Abstention Threshold | 6 |

No external API key is required when using the scripted configuration.

## Quick Start

### 1. Download the Project

Download the `Wasil_Day4.zip` file from the repository and extract its contents.

### 2. Install Dependencies

Open a terminal inside the extracted project folder and run:

```bash
python -m pip install -r requirements.txt
```

### 3. Run the API

```bash
python student_service.py
```

Open the Swagger UI in your browser using the local address displayed in the terminal, followed by `/docs`.

### 4. Test the Assistant

Select `POST /ask` and submit a passenger request.

**Arabic example:**

> كم الحد الأقصى للأجرة اليومية عند الدفع بالبطاقة؟

**English example:**

> What is the daily fare cap for card payments?

**Complaint example:**

> تأخرت الحافلة 27 أمس وأرغب باسترداد الأجرة.

**Out-of-scope example:**

> اكتب لي وصفة لتحضير كعكة الشوكولاتة.

The assistant should avoid answering requests outside its transportation service scope.

### 5. Run Service Tests

```bash
python -m pytest -q verify_service.py
```

### 6. Run Evaluation

```bash
python evaluate.py
```

The original final evaluation results are included in the submitted project package.

## My Contributions

This project builds upon the reference implementation and educational labs provided by the training course.

My contributions include:

- Customizing the assistant's identity and instructions.
- Comparing different configurations and selecting suitable settings.
- Improving the agent's performance by adjusting the step limit.
- Adding two custom evaluation cases.
- Testing safety controls and the interactive API.
- Analyzing the evaluation results.
- Preparing the final project package and technical documentation.

## Interpretation and Limitations

Although the final system achieved an overall success rate of 88.10%, five grounded-answer cases remained unsuccessful.

For example, in case GC-31, the assistant retrieved the correct policy reference but returned the refund processing duration instead of the deadline for submitting a refund request.

This demonstrates that retrieving the correct reference does not always guarantee a correct answer.

Additional limitations include:

- Darb is a fictional transportation authority.
- The project uses synthetic data and a simulated language model.
- Complaint registration is simulated.
- Further testing is required before real-world deployment.

Additional details about the experiments, configuration decisions, and evaluation results are available in the technical documentation inside the `docs/` directory.

## Training-Program Attribution

This project was completed as part of the **Building AI Agent Systems** training program delivered by **SDAIA Academy** in December 2026.

The project is based on the reference implementation and educational laboratories of the AE-203 course.

Special thanks to the training instructor, **Meaad Almarri**, for her guidance and support throughout the program.

### References

- [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)
- [AE-203 Course Reference Repository](https://github.com/SDAIAAcademy/ae-203)

---

**Wasil | واصل — Intelligent assistance for a better passenger experience.**
