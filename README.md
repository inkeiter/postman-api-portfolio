# Postman API Testing: Ticket Management Service (Training Project)

> 🇷🇺 Русская версия: [README.ru.md](README.ru.md)

A parameterized Postman collection for testing the REST API of a training ticket management service: token authentication, queues, and tickets (create, list, update, delete), plus negative scenarios.

The first version of this collection used hardcoded data. This version uses environment variables and automated checks, and runs end to end in a single pass.

## What is covered

| Request | Method and endpoint | Checks |
|---|---|---|
| Get a token raw / form-data / x-form | `POST /api/login` | Authentication with three body formats (JSON, form-data, urlencoded): status 200, token returned and saved to `auth_token` |
| Get a token raw_invalid credentials | `POST /api/login` | Invalid credentials are rejected, no token returned |
| Get a queues | `GET /api/queues` | Status 200, list of queues returned |
| Get a queues data | `GET /api/queues/2` | Status 200, requested queue returned |
| Create my own ticket | `POST /api/tickets` | Status 201, ticket id returned and saved to `ticket_id` |
| Get a ticket list info | `GET /api/tickets` | Status 200, the created ticket is present in the list |
| Put a ticket | `PUT /api/tickets/{{ticket_id}}` | Update succeeds, the title in the response matches the request |
| Put a ticket without token | `PUT /api/tickets/{{ticket_id}}` | Status 401, error message returned |
| Delete a ticket | `DELETE /api/tickets/{{ticket_id}}` | Status 204 |
| Delete a non-existent ticket | `DELETE /api/tickets/{id}` | Expected status 404 |

## Variables

| Variable | Set by | Used in |
|---|---|---|
| `baseUrl` | environment (you set it) | all requests |
| `username`, `password` | environment (you set them) | login requests, ticket bodies |
| `auth_token` | login request, in the test script | Put, Delete |
| `ticket_id` | Create ticket, in the test script | List check, Put, Delete |

The requests depend on each other: login saves the token, creation saves the ticket id, and the next requests use them. Negative requests never write to the environment, so they cannot break the chain.

## How to run

The collection was built against a training service. Its address and credentials are not published.

1. Import both JSON files into Postman.
2. In the environment set `baseUrl`, `username` and `password` for your own service.
3. Run the collection in the Collection Runner in the given order.

Result of a full run (all checks passed):

![Collection Runner results](docs/runner-results.png)

## Notes

- The service requires credentials in the request body even for some GET requests, so those requests keep the body.
- Error messages are checked by the presence of the `detail` field, not by exact text, to keep the tests stable.

## What I would add next

- More negative cases: missing required fields, invalid field values
- Response schema validation
- Running the collection in CI with Newman

## About

Training project. Skills shown: REST API testing, Postman (environments, variables, test scripts, Collection Runner), Swagger.
