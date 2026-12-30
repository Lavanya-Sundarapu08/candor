Candor – Code Review Intelligence & Risk Analytics Platform

Candor is a full-stack web application designed to analyze GitHub pull requests and evaluate code review quality. It helps development teams identify superficial reviews, understand reviewer activity, and detect potential post-merge issues through automated analysis.

Candor integrates with the GitHub REST API to retrieve merged pull requests, review comments, changed files, and commit history. Using rule-based classification and post-merge change correlation, it identifies review patterns and highlights potential risks in the code review process.

The platform presents these findings through interactive dashboards, reviewer insights, analytics, and evidence-based reports.

Key Features

- GitHub Repository Analysis: Analyze public GitHub repositories and retrieve pull request information.
- Pull Request Analysis: Examine merged pull requests, review comments, changed files, and commit history.
- Review Comment Classification: Classify review comments as substantive or superficial using rule-based logic.
- Classification Explanations: Provide plain-language reasons for each review comment classification.
- Post-Merge Fix Detection: Identify potential follow-up fixes by correlating changed files with subsequent commits within 14 days after merging.
- Reviewer Insights: Analyze substantive and superficial review patterns for individual reviewers.
- Evidence-Based Reports: Display observed facts, review classifications, and follow-up signals separately.
- Review Analytics: Visualize review coverage, review composition, trends, and repeated-file hotspots.
- Analysis History: Access previously performed repository analyses.
- Interactive Dashboard: Explore repository analysis results through an interactive interface.
- JWT Authentication: Support user registration, login, and user-specific saved analysis history.
- Light/Dark Theme: Switch between light and dark dashboard themes.

How It Works

Candor follows a four-step analysis process:

1. Fetch

Connects to the GitHub REST API to retrieve merged pull requests, review comments, changed files, and commit history.

2. Classify

Analyzes review comments using predefined rules and classifies them as:

- Superficial: Generic approval comments such as "LGTM", "Looks Good", or "Approved".
- Substantive: Comments containing meaningful feedback, suggestions, or technical observations.

Each classification includes a plain-language explanation.

3. Correlate

Examines commits made within 14 days after a pull request is merged. It checks whether the same files were modified in subsequent commits containing fix-related keywords.

This identifies potential follow-up fix signals that may deserve further investigation.

4. Report

Presents the analysis through dashboards, reviewer insights, analytics, timelines, and evidence panels.

The results distinguish observed facts, classification outcomes, and potential follow-up signals rather than treating correlations as proof.

Technology Stack

Backend

- Java 25
- Spring Boot 3
- Spring Data JPA
- Spring Security
- REST APIs
- Maven

Frontend

- React 18
- TypeScript
- Vite
- HTML
- CSS
- Lucide React

Database

- PostgreSQL

Tools and Integration

- GitHub REST API
- Docker
- Docker Compose
- GitHub Actions
- JWT Authentication

Project Structure

candor/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── docker-compose.yml
├── DEPLOYMENT.md
└── README.md

Getting Started

Prerequisites

Make sure you have the following installed:

- Java 25
- Maven
- Node.js and npm
- PostgreSQL
- Git
- Docker Desktop (optional, for containerized setup)

Clone the Repository

git clone https://github.com/Lavanya-Sundarapu08/candor.git

cd candor

Running the Application

Option 1: Using Docker Compose

Run the following command from the project root:

docker compose up --build

This starts the services defined in the Docker Compose configuration.

The application services are available at:

- Backend: http://localhost:8080
- Frontend: http://localhost:3000

Note: The current Docker Compose configuration also contains a Kafka service. The Kafka-based analysis pipeline is not described as an implemented application feature in this version of the README.

Option 2: Running Backend and Frontend Separately

Backend Setup

First, create a PostgreSQL database:

CREATE DATABASE candor;

Configure your database connection in:

backend/src/main/resources/application.properties

Navigate to the backend directory:

cd backend

Run the Spring Boot application:

mvn spring-boot:run

The backend runs at:

http://localhost:8080

Frontend Setup

Open another terminal and navigate to the frontend directory:

cd frontend

Install dependencies:

npm install

Start the development server:

npm run dev

The frontend runs at:

http://localhost:5173

Using Candor

1. Open the Candor application.
2. Enter a public GitHub repository owner and repository name.
3. Provide a GitHub Personal Access Token if required to increase the API rate limit.
4. Click Run Analysis.
5. Candor retrieves the repository's merged pull requests and related review information.
6. The application classifies review comments and identifies potential post-merge fix signals.
7. Explore the dashboard, reviewer insights, analytics, timelines, and evidence panels.

Public repositories can be analyzed without a token, subject to GitHub's anonymous API rate limits.

Analysis Methodology

Candor uses rule-based classification rather than machine learning.

The classification considers comment length and predefined generic approval phrases to distinguish superficial feedback from substantive review comments.

For follow-up fix detection, the application examines subsequent commit messages and changed files within a 14-day period after merging.

Important: These results are indicators for investigation, not definitive judgments about reviewer performance or proof that a review missed a defect.

Testing

To run backend tests:

cd backend
mvn test

The project includes unit tests for the comment classification logic, covering:

- Generic approval phrases.
- Substantive review feedback.
- Keyword-based classification.
- Null and blank comments.

Docker Setup

Build and start the configured application services:

docker compose up --build

To stop the services:

docker compose down

To stop the services and remove the database volume:

docker compose down -v

Warning: The last command deletes the persisted local database data.

CI/CD

Candor includes a GitHub Actions workflow located at:

.github/workflows/ci-cd.yml

The workflow is configured to perform:

- Backend testing.
- Backend build.
- Frontend build.
- Deployment workflow.

The AWS deployment job requires appropriate AWS credentials and secrets to be configured. Refer to "DEPLOYMENT.md" for deployment instructions.

API Endpoints

Method| Endpoint| Description
POST| "/api/analyze"| Analyzes a GitHub repository
GET| "/api/history"| Retrieves previously saved analysis results
GET| "/api/health"| Checks backend health

Future Enhancements

- Asynchronous Processing: Integrate Apache Kafka for background pull request analysis.
- AI-Powered Interpretation: Integrate Spring AI and Ollama with DeepSeek to generate natural-language explanations of review evidence.
- Advanced Review Analysis: Improve classification accuracy and review quality evaluation.
- Enhanced Risk Detection: Introduce more advanced methods to identify potential code review risks.
- Improved Analytics: Expand reviewer insights and repository-level reporting.

Project Goal

The goal of Candor is to improve transparency in the software code review process by identifying review patterns, highlighting potential risks, and providing meaningful insights based on GitHub activity.

Candor aims to help development teams understand code review quality, identify potentially overlooked issues, and encourage more effective and meaningful code reviews.
