# AI-Powered Project Evaluation Automation System
An AI-assisted system that evaluates student projects by analysing public GitHub repositories against a structured, seven-category rubric. It combines a Streamlit interface, n8n workflow automation, Google Gemini models, GitHub REST API integration, and Supabase with pgvector.
Project status: Working prototype. The evaluation workflow has been demonstrated end to end. Large-scale or 500-user concurrent capacity has not been load-tested and is not claimed.

Overview
Students submit a GitHub repository URL through the Streamlit application. The backend workflow retrieves repository information and selected source files, gathers relevant evaluation guidance from a vector database, and asks a Google Gemini LLM to assess the available evidence. A deterministic scoring step normalises the category scores and calculates the total out of 100. Results are stored in Supabase and returned to the application.

The system is designed to make project feedback more structured and consistent. It is an AI-assisted evaluation tool; scores should be reviewed by a person when the evidence is incomplete, ambiguous, or requires human judgement.
Key Features
- GitHub repository analysis: Retrieves repository metadata, README content, directory structure, and selected source files through the GitHub REST API.
- Seven-category evaluation: Assesses projects using a defined rubric with a maximum score of 100.
- LLM-based assessment: Uses the Google Gemini Chat Model to analyse repository evidence and produce structured evaluation feedback.
- Retrieval-Augmented Generation (RAG): Retrieves relevant evaluation guidelines from Supabase pgvector to provide context to the LLM.
- Deterministic score calculation: Uses an n8n Code node to normalise the returned category scores and calculate the overall score.
- Actionable feedback: Returns strengths, areas for improvement, supporting evidence where available, and a generated resume bullet.
- Review-risk indicators: Can flag submissions for human review when the workflow detects a potential concern, such as a mismatch between the submitted student name and repository-owner name.
- Persistent results: Stores evaluation records and review information in Supabase.
Technology Stack
Component	Technology	Purpose
User interface	Python, Streamlit	Accepts repository submissions and displays evaluation results
Workflow orchestration	n8n Cloud	Connects repository analysis, retrieval, LLM evaluation, score calculation, and response handling
LLM evaluation	Google Gemini Chat Model	Analyses project evidence and generates structured feedback
Embeddings	Google Gemini Embeddings	Converts evaluation-guideline text into vectors for semantic retrieval
Vector storage	Supabase, PostgreSQL, pgvector	Stores and retrieves guideline embeddings
Application database	Supabase	Stores evaluation scores, feedback, and review information
Repository data	GitHub REST API	Retrieves repository metadata, README, tree, and selected source files


Evaluation Rubric
Each submission is evaluated across seven categories. The maximum total is 100 points.
#	Evaluation category	Maximum score	What it assesses
1	Functionality and Implementation	25	Evidence that the project implements its intended features
2	AI Usage	15	Meaningful use of AI/ML and evidence of its integration
3	Technical Quality	15	Code organisation, implementation quality, and maintainability
4	Originality and Customization	15	Custom features and evidence of work beyond a basic template
5	Documentation	10	README clarity, setup instructions, usage guidance, and supporting documentation
6	Reliability	10	Evidence of validation, error handling, testing, and robust behaviour
7	Resume Readiness	10	Clarity and credibility of the project's presentation as a resume project
	Total	100	


The total score is calculated by adding the seven category scores. Each category is subject to its stated maximum score.
How It Works
1. Project submission: A student enters a GitHub repository URL in the Streamlit interface.
2. Webhook request: Streamlit sends the submission details to the configured n8n webhook.
3. Repository inspection: The workflow uses the GitHub REST API to retrieve repository metadata, README content, the repository tree, and selected source files.
4. Guideline retrieval: Relevant evaluation-guideline chunks are retrieved from the Supabase vector store using semantic similarity search.
5. LLM evaluation: The retrieved guidance and repository evidence are provided to the Gemini Chat Model, which returns structured scores and feedback for the seven rubric categories.
6. Score calculation: An n8n Code node normalises score values, applies the category limits, and calculates the total score out of 100.
7. Persistence and response: The workflow stores the evaluation record in Supabase and returns the result to Streamlit for display.
High-Level Architecture
```mermaid
flowchart TD
    A[Student submits GitHub URL] --> B[Streamlit application]
    B --> C[n8n webhook workflow]
    C --> D[GitHub REST API]
    D --> E[Repository metadata, README, tree and selected files]
    E --> F[Evaluation context]
    G[Supabase Vector Store] --> H[Retrieve relevant rubric guidelines]
    H --> F
    F --> I[Google Gemini Chat Model]
    I --> J[n8n score calculation]
    J --> K[Supabase submissions table]
    J --> L[Webhook response]
    L --> M[Streamlit results dashboard]
```
Example Output
The application can return the following information for an evaluation:
- Overall score out of 100.
- Individual scores for all seven rubric categories.
- Project strengths.
- Areas for improvement.
- Supporting repository evidence, where available.
- A generated resume-ready project bullet.
- Review indicators such as review_required, review_risk, and a review reason when applicable.
Illustrative response structure (field values are examples):
{
  "total_score": 90,
  "scores": {
    "functionality": 22,
    "ai_usage": 15,
    "technical_quality": 15,
    "customization": 14,
    "documentation": 8,
    "reliability": 7,
    "resume_readiness": 9
  },
  "strengths": ["Example strength based on repository evidence"],
  "improvements": ["Example improvement recommendation"],
  "evidence": [],
  "resume_bullet": "Generated project summary based on the evaluation",
  "review_required": true,
  "review_risk": "medium",
  "review_reason": "Example reason requiring human verification"
}
The example above demonstrates the shape of a possible result; it is not a fixed score or a guarantee that every response will contain identical fields or values.
Run Locally
Prerequisites
- Python 3.x version compatible with the dependencies listed in requirements.txt.
- A GitHub repository containing the application code.
- An active n8n workflow with a production webhook URL.
- The required Gemini and Supabase credentials configured securely in the n8n workflow and its connected services.
1. Clone the repository
git clone <your-github-repository-url>
cd <repository-folder>
2. Create and activate a virtual environment
Windows (PowerShell):
python -m venv .venv
.venv\Scripts\Activate.ps1
macOS / Linux:
python3 -m venv .venv
source .venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Configure the n8n webhook URL
Create a .streamlit directory in the project root if it does not already exist. Inside it, create secrets.toml:
N8N_WEBHOOK_URL = "https://your-n8n-instance/webhook/your-webhook-path"
Replace the example with the production webhook URL for your own n8n workflow. Keep this configuration out of public source control if it contains private endpoints or other sensitive information.
5. Start the Streamlit application
streamlit run app.py
The Streamlit application should open in your browser. Submit a GitHub repository URL to start an evaluation. The n8n workflow must be active and correctly configured for the submission to complete.
n8n and Supabase Configuration
The workflow requires credentials and configuration for the services it uses. Configure these in n8n or the relevant service settings rather than hard-coding secrets in the Streamlit frontend.

At a high level, the workflow needs to:
- Receive project submissions through a webhook.
- Retrieve repository details and selected files through the GitHub REST API.
- Generate and store evaluation-guideline embeddings.
- Retrieve relevant guideline chunks from the Supabase vector store.
- Invoke the Gemini Chat Model with the repository evidence and retrieved guidance.
- Parse and validate the structured evaluation output.
- Calculate the total score deterministically.
- Store the results in the Supabase submissions table.
- Return the evaluation response to the Streamlit application.
Deployment
The Streamlit application can be deployed through Streamlit Community Cloud by connecting the GitHub repository and configuring N8N_WEBHOOK_URL in the app's Secrets settings. The n8n workflow and Supabase project must also be deployed and configured independently.

Do not commit API keys, database passwords, access tokens, private webhook credentials, or .streamlit/secrets.toml to GitHub. Add secret files to .gitignore and use the hosting platform's secret-management settings.
Current Limitations
- The current application is a prototype and has not been load-tested for 500 simultaneous student evaluations.
- Free-tier hosting and API quotas may limit throughput and concurrent workflow execution.
- Repository analysis is based on the information retrieved from GitHub; the workflow does not establish that every submitted project has been executed or tested in a runtime environment.
- LLM-generated scores and feedback may vary and should be treated as decision support rather than unquestionable ground truth.
- Review-risk indicators identify cases that may need further inspection; they do not establish misconduct or prove repository ownership.
Future Improvements
- Add an asynchronous job queue and background workers to manage bursts of submissions.
- Introduce authentication, role-based access, and stronger submission ownership checks.
- Expand automated tests and validate evaluation consistency against a human-reviewed dataset.
- Add monitoring, structured logs, retries, and clearer failure notifications.
- Perform load testing and scale infrastructure based on measured throughput, latency, and provider quotas.
- Improve evidence traceability so each rubric score can be linked to specific repository files or sections.
Responsible Evaluation
The system is intended to assist project assessment, not replace human judgement. Evaluators should review uncertain cases, consider the limitations of repository-only evidence, and avoid treating automated scores or risk indicators as definitive conclusions.
License
No license has been specified yet. Add a LICENSE file before presenting this repository as open source. Until then, reuse and redistribution permissions are not explicitly granted.
