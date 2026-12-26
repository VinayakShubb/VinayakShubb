<p align="center">
  <img src="./forest_circle.png" alt="ASCII art of a person seen from behind in a misty forest" width="300">
</p>

# Hi, I'm Vinayak (Shubb)

Final-year Computer Science student at PES University, Bengaluru. I build backend systems in Python and FastAPI, with a focus on correctness, testing, and LLM-powered features.

## What I've built

- **[Automated Financial Data Analysis System](https://github.com/VinayakShubb/Automated-Financial-Data-Analysis-System)**: fraud investigation platform for bank statements. Deterministic 25-detector fraud engine, NetworkX money-flow graphs, and a RAG chatbot over case data. Validated on 162 real bank statements (200,000+ transactions) from CID investigators. Runner-up at CIDECODE Hackathon 2026 (top 2 of 42 finalist teams, 500+ applicants).
- **[Twiggy Genie](https://github.com/VinayakShubb/twiggy-genie)** ([live app](https://twiggy-genie-tawny.vercel.app)): food-ordering assistant you can type or talk to in English, Hindi or Hinglish, built for India AI Open 2026. A LangGraph agent orders through an MCP server with 12 tools, and any other AI assistant can use the same tools. The model suggests, and code enforces allergies, prices and the final yes. Passes all 40 sample requests and 16 safety trap tests on the live server. Orders are simulated.
- **[Khata Munshi](https://github.com/TejuKumarPS/khata-munshi)** ([live app](https://khata-munshi.amplify.app)): voice-based credit book for small Indian shops, built in a team of three for WeMakeDevs Winter Hacks with AWS. The shopkeeper speaks in Hindi, English or a mix, hears the entry read back, and it is saved only after a "haan". Serverless on AWS Lambda, DynamoDB, API Gateway, Cognito and Polly.
- **[ASCEND](https://github.com/VinayakShubb/ASCEND)** ([live app](https://ascend-iota-one.vercel.app)): AI habit tracker. The FastAPI backend validates the JWT on every route and is the only service that talks to the LLM. React + TypeScript frontend, Supabase Postgres, 196-test pytest suite running in CI.

## Stack

**Backend:** Python, FastAPI, asyncio, REST APIs, PostgreSQL, SQLite, DynamoDB

**AI:** LLM agents, LangGraph, MCP, RAG with ChromaDB, prompt engineering, evals

**Cloud:** AWS (Lambda, API Gateway, DynamoDB, Cognito), Render, Vercel

**Frontend:** React, TypeScript, Next.js

**Testing and CI:** pytest, pytest-cov, mypy, GitHub Actions

## Contact

vinayakshub6@gmail.com · [LinkedIn](https://linkedin.com/in/vinayak-g-k)
