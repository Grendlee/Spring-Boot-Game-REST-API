# Spring Boot Game REST API

A **Spring Boot REST API** that exposes backend game functionality over HTTP, enabling a web-based client to create games, retrieve game state, and submit player moves.  
The project demonstrates **RESTful API design**, **MVC principles**, and a **Layered Architecture** separating controllers, domain logic, and data transfer objects (DTOs).

---

## Architecture

### MVC & Layered Design

- **Model**
  - Core game logic and state management
  - No direct input/output responsibilities
- **Controller**
  - REST endpoints for game creation, state retrieval, and move execution
- **DTOs**
  - Lightweight data transfer objects used to serialize game state for the client
  - Preserve strict API contracts expected by the frontend

This structure improves maintainability, testability, and extensibility.

---

## API Endpoints

### General
- `GET /api/about`  
  Returns basic application metadata.

### Games
- `GET /api/games`  
  Returns a list of all active games.

- `POST /api/games`  
  Creates a new game.  
  **Response:** `201 Created`

- `GET /api/games/{id}`  
  Retrieves the state of a specific game.  
  **Response:** `200 OK` or `404 Not Found`

- `GET /api/games/{id}/board`  
  Retrieves the current board state for a game.

- `POST /api/games/{id}/moves`  
  Submits a player move using a JSON request body.  
  **Response:** `202 Accepted`

- `POST /api/games/{id}/cheatstate`  
  Enables cheat mode for a specific game.

---

## Error Handling

The API uses **HTTP status codes** and `ResponseStatusException` to signal errors:

- `400 Bad Request` – Invalid input
- `404 Not Found` – Game does not exist
- `201 Created` – Game successfully created
- `202 Accepted` – Move accepted and processed

