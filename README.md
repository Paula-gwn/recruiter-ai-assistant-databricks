# Recruiter AI Assistant – Databricks Genie Mini Project

This project demonstrates how to design, configure, and evaluate a natural-language analytics assistant using **Databricks Genie**.

The goal was to enable non-technical recruiters to query LinkedIn job posting data using plain English, while ensuring reliable results through semantic data modeling, joins, and benchmark evaluation.

---

## 🔍 Project Overview

**Use case:**  
Recruiters want to analyze hiring trends, skills demand, and job distributions without writing SQL.

**Solution:**  
A Databricks Genie Space configured with:
- Semantic data modeling
- One-to-many joins
- Natural-language benchmarks
- Ground Truth SQL for evaluation

---

## 🧱 Data Model

- **linkedin_jobs** – job postings (company, title, location, job level, data role flag)
- **linkedin_skills** – skills associated with each job (one-to-many)

**Join logic:**  
`job_link` → one job can have multiple skills

---

## 🤖 Genie Space

- Name: **Recruiter AI Assistant**
- Target users: non-technical recruiters
- Queries supported:
  - Top hiring companies by role and location
  - Most common skills for senior roles
  - Jobs requiring multiple skills (Python + SQL)
  - Skill density per job posting

---

## 📊 Benchmarks & Evaluation

Five benchmark questions were defined to validate Genie’s responses.

Examples:
- *Show me the top 5 firms hiring for Data Analyst roles in London*
- *What are the top 5 most common skills required for Senior level jobs?*
- *Find all job titles that require both Python and SQL*

Benchmarks were evaluated using **Ground Truth SQL** where applicable.  
Some queries required **manual review**, highlighting real-world limitations of LLM-driven SQL generation.

---

## 🧠 Key Learnings

- Iterative Benchmarking: Learned that high accuracy is an iterative process.
- One-to-many relationships require explicit semantic guidance
- Semantic Knowledge Engineering; SQL Expressions over Prompts, I discovered that structured SQL Expressions & query are more reliable than natural language instructions for complex business logic (e.g., standardizing how "Senior" roles or "Data Analyst" positions are filtered).
- Relational Logic vs. String Searching: Solved complex relational division problems—such as identifying jobs with both Python and SQL—by teaching the model to use GROUP BY and HAVING COUNT logic across multiple rows rather than searching for both in a single record.

---

## 🚀 Technologies Used

- Databricks (Genie, SQL Warehouses)
- SQL
- Semantic modeling & joins
- LLM evaluation via benchmarks

---

## 📌 Why this matters

This project reflects real analytics platform work:
- Designing semantic layers
- Handling ambiguity in natural-language queries
- Evaluating AI-generated outputs rigorously
- Making pragmatic trade-offs for production readiness
