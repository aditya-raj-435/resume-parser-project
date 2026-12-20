# Resume Parser Project

A Python project that analyzes a resume against a company's job description using an AI model.

## How It Works

Paste the job description (JD) for a company into the `job_description` section of `resume_parser.py`. The project then reads resume PDF files from the `resumes` folder, sends the resume and JD to a Groq AI model, and compares the candidate's profile with the role requirements.

The project helps identify matching skills and experience, missing requirements, and possible improvements for the resume based on the selected company and role.

## Requirements

- Python 3.11 or newer
- A Groq API key

## Setup

```bash
uv sync
```

Create a `.env` file in the project folder:

```text
GROQ_API_KEY=your_api_key_here
```

## Run

```bash
uv run resume_parser.py
```
