# BooksAPI Postman Testing
[![Postman API Tests](https://github.com/Nkereuwem03/Postman_testing/actions/workflows/api-tests.yml/badge.svg)](https://github.com/Nkereuwem03/Postman_testing/actions/workflows/api-tests.yml)

A Postman collection for automated functional API testing of the BooksAPI, covering API client registration, book retrieval, and order management.

## Features

- Automated HTTP status code validation
- Response time assertions
- Dynamic test data generation using pre-request scripts
- Bearer-token authentication
- Environment variable management
- Dynamic access token and order ID capture
- End-to-end order lifecycle testing
- Automated cleanup of environment variables

## Project Structure

```text
Postman_testing/
├── README.md
└── postman/
    └── collections/
        └── BooksAPI.postman_collection.json
```

## API Test Coverage

| Request | Method | Endpoint | Expected Status |
|---|---|---|---|
| Register | POST | `/api-clients` | 201 |
| List of Books | GET | `/books` | 200 |
| Submit an Order | POST | `/orders` | 201 or 202 |
| Get all Orders | GET | `/orders` | 200 |
| Get an Order | GET | `/orders/{{orderId}}` | 200 |
| Update an Order | PATCH | `/orders/{{orderId}}` | 204 |
| Delete an Order | DELETE | `/orders/{{orderId}}` | 204 |

## Test Workflow

1. Register an API client using dynamically generated test data.
2. Capture and store the access token.
3. Retrieve available books.
4. Submit an order and capture the order ID.
5. Retrieve all orders.
6. Retrieve the specific order.
7. Update the order.
8. Delete the order and clear temporary environment variables.

## Environment Variables

| Variable | Purpose |
|---|---|
| `baseUrl` | Base URL of the BooksAPI service |
| `clientName` | Dynamically generated API client name |
| `clientEmail` | Dynamically generated API client email |
| `accessToken` | Access token returned during registration |
| `orderId` | Identifier returned when an order is created |

The collection's scripts populate the dynamic variables during execution.

## Getting Started

### Prerequisites

- Postman
- Access to a running BooksAPI instance

### Import the Collection

1. Open Postman.
2. Select **Import**.
3. Select `postman/collections/BooksAPI.postman_collection.json`.
4. Create an environment and configure the `baseUrl` variable with your API's base URL.
5. Select the environment.

### Run the Tests

Use the Postman Collection Runner to execute the requests in their existing order.

The registration and order submission requests generate values required by subsequent requests.

## Automated Assertions

The collection includes assertions for:

- Expected HTTP response status codes
- Response time thresholds
- Presence of the access token in the registration response

## Future Improvements

- Add response body and schema validation.
- Expand negative and boundary test coverage.
- Add a reusable environment example.
- Integrate Newman for command-line execution.
- Configure GitHub Actions for automated test execution.
- Generate automated test reports.
