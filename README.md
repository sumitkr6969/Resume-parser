# AI Resume Parser and Job Match Ranker

This project is an AI-powered resume screening system built with Python, Groq, Pydantic, and document parsing libraries.

It reads candidate resumes in **PDF** and **DOCX** formats, extracts structured candidate information, compares each candidate against a predefined software engineering job description, calculates a match percentage, and ranks candidates from strongest to weakest.

The script is designed as a batch resume-processing tool and prints the top two and lowest two candidates to the terminal.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
- [Running the Project](#running-the-project)
- [Extracted Resume Information](#extracted-resume-information)
- [Extracted Job Information](#extracted-job-information)
- [Match Evaluation](#match-evaluation)
- [Example Output](#example-output)
- [Configuration](#configuration)
- [Limitations](#limitations)

---

## Project Overview

The resume parser automates part of the candidate screening process:

1. Loads a Groq API key from a `.env` file.
2. Extracts structured requirements from a predefined Amazon Software Development Engineer job description.
3. Scans the `resumes/` folder.
4. Reads each PDF or DOCX resume.
5. Sends resume text to a Groq language model.
6. Converts the model response into a validated Pydantic `Resume` object.
7. Compares the parsed resume with the parsed job description.
8. Generates an overall match score from 0 to 100.
9. Sorts all candidates by score.
10. Displays the top two candidates and the lowest two candidates.

This reduces manual resume screening effort and creates a consistent, structured comparison format for every candidate.

---

## Features

- Supports **PDF** resumes using `pypdf`.
- Supports **DOCX** resumes using `python-docx`.
- Extracts information from resumes even when headings differ.
- Includes internships within the work experience section.
- Uses Pydantic models and JSON schemas to validate AI-generated output.
- Extracts job requirements from an unstructured job description.
- Compares required skills, preferred skills, education, experience, and responsibilities.
- Produces matching skills, missing skills, experience status, and a final verdict.
- Ranks candidates by their overall match percentage.
- Prints only the top two and lowest two candidates.

---

## How It Works

### 1. Environment and API Setup

The script loads environment variables with `python-dotenv`. It expects a Groq API key with the variable name:

```env
groq_API=your_groq_api_key
```

If this variable is missing, the script raises a `ValueError` and stops.

### 2. Job Description Parsing

The Amazon SDE-I job description is stored directly in `resume_parser.py`.

The script sends the description to the Groq model and asks it to return structured JSON for a Pydantic `JobD` object containing:

- Role
- Required skills
- Preferred skills
- Minimum experience
- Education requirements
- Responsibilities

The model must use `null` when minimum experience is not stated and must use empty lists when a category has no extracted information.

### 3. Resume Folder Scanning

The script searches for resumes inside:

```text
resumes/
```

It processes only files with these extensions:

- `.pdf`
- `.docx`

Other files are skipped.

### 4. Resume Text Extraction

#### PDF processing

The `PdfReader` class extracts text from every page of the PDF. Text from each page is combined into one resume document.

#### DOCX processing

The script extracts text from:

- Document paragraphs
- Table cells

This helps capture resume details that may be stored in document tables.

### 5. AI Resume Parsing

The extracted resume text is sent to the Groq model with instructions to identify candidate details by meaning rather than by fixed heading names.

For example, the model recognizes:

- Experience
- Professional Experience
- Work History
- Employment
- Internships

All work history entries are placed inside the resume's `experiences` list.

### 6. Candidate Matching

The `final_score()` function compares the structured resume against the structured job description.

It asks the model to evaluate:

- Candidate name
- Matching skills
- Missing important skills
- Whether the experience requirement is met
- Overall match percentage from 0 to 100
- A short final verdict

The result is converted into a Pydantic `MatchResult` object.

### 7. Candidate Ranking

All successful results are stored in `all_results` and sorted in descending order based on the match score.

The script then prints:

- Top two candidates
- Lowest two candidates

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application language |
| Groq API | Runs AI model requests |
| `openai/gpt-oss-120b` | Job parsing, resume parsing, and candidate matching |
| Pydantic | Creates schemas and validates structured model output |
| `python-dotenv` | Loads the Groq API key from `.env` |
| `pypdf` | Extracts text from PDF resumes |
| `python-docx` | Extracts text from DOCX resumes and tables |
| `uv` | Manages the Python environment and dependencies |

---

## Project Structure

```text
day5/
|-- resume_parser.py       # Main resume parsing and ranking script
|-- resumes/               # Folder containing PDF and DOCX resumes
|-- .env                   # Contains the Groq API key
|-- .gitignore
|-- .python-version
|-- pyproject.toml
|-- uv.lock
`-- README.md
```

---

## Prerequisites

- Python 3.14 or newer
- A Groq account and API key
- Internet access for Groq API requests
- `uv` package manager, or an equivalent Python environment
- PDF and DOCX resume files

---

## Environment Setup

Create a `.env` file in the project directory:

```env
groq_API=your_groq_api_key
```

The key name is case-sensitive and must match the value read by:

```python
os.getenv("groq_API")
```

Keep the `.env` file private and do not commit real API keys to source control.

Install the required packages. At minimum, the script requires:

```powershell
uv add groq pydantic python-dotenv pypdf python-docx
```

You can also sync dependencies defined in `pyproject.toml` and `uv.lock`:

```powershell
uv sync
```

---

## Running the Project

Place PDF and DOCX resumes inside the `resumes/` directory, then run:

```powershell
uv run resume_parser.py
```

The script will:

1. Load the job description.
2. Process each resume.
3. Wait briefly between API calls.
4. Print candidate scores and details.
5. Display the top and lowest ranked candidates.

---

## Extracted Resume Information

Each resume is validated against the following Pydantic `Resume` structure:

| Field | Type | Description |
|---|---|---|
| `name` | string or `null` | Candidate name |
| `email` | string or `null` | Candidate email address |
| `phone` | string or `null` | Candidate phone number |
| `total_experience_years` | number or `null` | Estimated total experience |
| `skills` | list | Skills found across the full resume |
| `experiences` | list | Jobs and internships |
| `education` | list | Degrees and educational qualifications |
| `projects` | list | Listed projects |
| `certifications` | list | Certifications and credentials |

Each experience entry may contain:

- Company
- Role
- Duration
- Description
- Skills used

Missing values are represented by `null` or empty lists rather than guessed content.

---

## Extracted Job Information

The job description is validated against the Pydantic `JobD` structure:

| Field | Type | Description |
|---|---|---|
| `role` | string | Job title or role |
| `required_skills` | list | Skills marked as required |
| `preferred_skills` | list | Skills marked as preferred |
| `minimum_experience` | number or `null` | Required experience when stated |
| `education_requirements` | list | Required or preferred education |
| `responsibilities` | list | Job responsibilities |

---

## Match Evaluation

The `MatchResult` object contains:

| Field | Description |
|---|---|
| `score` | Overall match percentage from 0 to 100 |
| `details` | Matching skills, missing skills, experience status, candidate name, and final verdict |

The evaluation considers the full structured data produced from the resume and job description. It is an AI-assisted recommendation and should be reviewed by a human recruiter before making hiring decisions.

---

## Example Output

```text
Processing: Abhay Resume.pdf
Score: 85

TOP 2 CANDIDATES
Abhay Singh - 85%
{
  "matching_skills": [...],
  "missing_skills": [...],
  "experience_requirement_met": true,
  "verdict": "..."
}

LOWEST 2 CANDIDATES
Candidate Name - 45%
{
  "final_verdict": "..."
}
```

Actual results depend on the content of the resumes and Groq model responses.

---

## Configuration

The following values can be changed in `resume_parser.py`:

| Configuration | Current Value | Purpose |
|---|---|---|
| API environment variable | `groq_API` | Groq authentication |
| Groq model | `openai/gpt-oss-120b` | AI processing model |
| Resume folder | `resumes` | Folder scanned for resumes |
| Supported formats | `.pdf`, `.docx` | Resume file types |
| Batch delay | 5 seconds | Pause between API calls |
| Top and lowest count | 2 | Number of candidates printed |

The delays help reduce the chance of sending too many Groq requests at once. They can be changed or removed, but that may increase API traffic and the risk of rate-limit failures.

---

## Limitations

- The job description is currently hard-coded rather than read from a job-description file.
- Scanned PDF resumes containing only images may not extract readable text.
- AI-generated scores can vary and may not perfectly reflect real hiring decisions.
- The script may fail if the Groq API key, API quota, model availability, or network connection is unavailable.
- Resume processing currently uses fixed 5-second sleeps between calls.
- Unsupported file formats are ignored.
- The script does not save ranking results to a CSV or database.
- Missing or inconsistently formatted resume information can affect parsing accuracy.