# Phoenix Inwarranty Flow Collection

A Postman/Newman API test suite covering the complete Phoenix in-warranty service workflow, including:

- Front desk job creation and management
- Supervisor assignment
- Engineer repair operations
- Quality control
- Customer delivery
- Authentication and negative test scenarios

## Technology

- Postman Collection v2.1
- Newman CLI
- `newman-reporter-htmlextra`
- GitHub Actions
- GitHub Pages

## Repository Files

| File | Description |
|---|---|
| `Inwarranty-flow Collection.postman_collection.json` | Postman collection containing 165 API requests |
| `QA.postman_environment.json` | QA environment variables |
| `testData.csv` | CSV test data used for data-driven job creation |
| `.github/workflows/main.yml` | Scheduled and push-triggered test workflow |
| `Notes/` | Supporting Git, GitHub, Postman, and network-testing notes |

## Prerequisites

- Node.js 18 or later
- Newman
- `newman-reporter-htmlextra`

Install Newman:

```bash
npm install -g newman
npm install -g newman-reporter-htmlextra
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Renjith-H/Phoenix-Inwarranty-Flow-Collection.git
cd Phoenix-Inwarranty-Flow-Collection
```

Run the collection:

```bash
newman run "Inwarranty-flow Collection.postman_collection.json" \
  -e QA.postman_environment.json \
  -d testData.csv \
  -r cli,htmlextra \
  --reporter-htmlextra-export ./newman/index.html
```

Open `newman/index.html` to view the HTML test report.

## GitHub Actions

The workflow runs automatically:

- On pushes to `main`
- Through manual workflow dispatch
- Daily at 08:00 AM and 07:00 PM IST

The HTML report is uploaded as a workflow artifact and published through GitHub Pages.

GitHub Pages report: https://renjith-h.github.io/Phoenix-Inwarranty-Flow-Collection/

## Test Coverage

The collection includes positive and negative scenarios for:

- Login and user details
- Dashboard counts and details
- Job creation
- Job search and details
- Engineer assignment
- Repair completion
- Pending repairs
- Quality control
- Pending delivery
- Customer delivery
- Missing authentication
- Invalid authentication
- Invalid payloads
- Invalid job IDs
- Unsupported HTTP methods
- Incorrect endpoints
- CSV-based test data and repeated requests
