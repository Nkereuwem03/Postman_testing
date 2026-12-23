# BooksAPI Automated API Testing

[![Postman API Tests](https://github.com/Nkereuwem03/Postman_testing/actions/workflows/api-tests.yml/badge.svg)](https://github.com/Nkereuwem03/Postman_testing/actions/workflows/api-tests.yml)

A functional API testing project using Postman and Newman to validate the BooksAPI. The collection covers API client registration, book retrieval, and order management.

The project supports automated test execution, local HTML reports, interactive Allure dashboards, and continuous integration with GitHub Actions.

## Technologies

- Postman: API requests, environments, and test assertions.
- Newman: command-line execution of Postman collections.
- HTML Extra: detailed HTML test reports.
- Allure: interactive test reporting dashboard.
- Node.js and npm: dependency management and script execution.
- GitHub Actions: automated test execution and report generation.
- Java: required by the Allure command-line tool.

## Test Coverage

The collection includes functional API tests for:

- API client registration.
- Book retrieval.
- Order management.
- HTTP response status codes.
- Response body validation.
- Response time thresholds.

## Project Structure

```text
Postman_testing/
├── .github/
│   └── workflows/
│       └── api-tests.yml
├── postman/
│   ├── collections/
│   │   └── BooksAPI.postman_collection.json
│   └── environments/
│       └── BooksAPI.example.postman_environment.json
├── allure-results/          # Generated test results
├── reports/                 # Generated HTML reports
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

The `allure-results/` and `reports/` directories are generated during test execution and reporting. They are excluded from version control.

## Prerequisites

Install the following before running the project:

- Git
- Node.js and npm
- Java, required for Allure reporting
- Python 3, for serving the Allure dashboard locally

Check your installed versions:

```bash
git --version
node --version
npm --version
java -version
python3 --version
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Nkereuwem03/Postman_testing.git
cd Postman_testing
```

### 2. Install dependencies

```bash
npm ci
```

This installs the dependencies specified in `package-lock.json`.

### 3. Configure the environment

The project uses the example Postman environment:

```text
postman/environments/BooksAPI.example.postman_environment.json
```

Review the environment variables before running the collection.

For local configuration, create a separate environment file:

```bash
cp postman/environments/BooksAPI.example.postman_environment.json \
   postman/environments/BooksAPI.local.postman_environment.json
```

Local environment files matching `*.local.postman_environment.json` are excluded from Git.

If you use the local environment, specify its path when running Newman.

## Running API Tests

### Run the default test suite

```bash
npm test
```

This executes the BooksAPI collection using the example environment and enables three reporters:

| Reporter | Output |
|---|---|
| CLI | Test results in the terminal |
| HTML Extra | `reports/books-api-report.html` |
| Allure | Raw results in `allure-results/` |

### Run with a local environment

```bash
npx newman run postman/collections/BooksAPI.postman_collection.json \
  -e postman/environments/BooksAPI.local.postman_environment.json \
  -r cli,htmlextra,allure \
  --reporter-htmlextra-export reports/books-api-report.html
```

## Test Reporting

### HTML Extra Report

After running the tests, open:

```text
reports/books-api-report.html
```

The report provides a detailed view of API requests, responses, and test assertions.

### Allure Report

Allure converts the raw test results into an interactive HTML dashboard.

#### Generate the report

```bash
npm run allure:generate
```

The generated report is saved to:

```text
reports/allure-report/
```

#### Open the report locally

```bash
npm run allure:open
```

Open the following address in your browser:

http://127.0.0.1:8000

Press `Ctrl+C` in the terminal to stop the server.

#### Generate a fresh report

Allure results can accumulate across multiple test runs. To generate a report from a fresh run, remove the previous generated results before executing the tests:

```bash
rm -rf allure-results
npm test
npm run allure:generate
npm run allure:open
```

## Continuous Integration

The GitHub Actions workflow is located at:

```text
.github/workflows/api-tests.yml
```

The workflow runs when:

- Code is pushed to `main`.
- A pull request targets `main`.
- The workflow is manually triggered through GitHub Actions.

### Pipeline Steps

1. Check out the repository.
2. Set up Node.js.
3. Install dependencies using `npm ci`.
4. Execute the Newman API tests.
5. Generate the Allure report.
6. Upload the report as a downloadable artifact.

The reporting steps are configured to run even if the Newman tests fail, provided the workflow has not been cancelled.

### Download the Allure Report

1. Open the repository on GitHub.
2. Select the **Actions** tab.
3. Open a **Postman API Tests** workflow run.
4. Locate the `allure-report` artifact on the run summary page.
5. Download and extract the ZIP file.

To view the extracted report, open a terminal in the directory containing `index.html` and run:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000 in your browser.

Artifacts are retained for 14 days.

## Available npm Scripts

| Command | Description |
|---|---|
| `npm test` | Runs the API collection and generates test results |
| `npm run allure:generate` | Generates the Allure HTML dashboard |
| `npm run allure:open` | Serves the generated dashboard on port 8000 |

## Security and Generated Files

Do not commit real API credentials, passwords, or access tokens.

Test reports may contain request and response data. Review reports before sharing them or uploading them as CI artifacts.

The following files and directories are excluded from Git:

```gitignore
*.local.postman_environment.json
node_modules/
reports/
allure-results/
```

## Troubleshooting

### Newman command not found

Install the project dependencies:

```bash
npm ci
```

### Allure command not found

Install the dependencies and verify that Java is available:

```bash
npm ci
java -version
```

### Allure report is empty

Run the API tests before generating the report:

```bash
npm test
npm run allure:generate
```

### Browser cannot open the Allure report in WSL

Use the local HTTP server:

```bash
npm run allure:open
```

Then open http://127.0.0.1:8000 in your Windows browser.

### Port 8000 is already in use

Stop the previous server with `Ctrl+C`, or serve the report on another port:

```bash
python3 -m http.server 8001 --bind 127.0.0.1 \
  --directory reports/allure-report
```

Open http://127.0.0.1:8001.

## Author

[Nkereuwem Udoudo](https://github.com/Nkereuwem03)

Software QA Engineer