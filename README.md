# 🔐 Secure REST API Example

A secure RESTful API built with **Node.js**, **Express**, and **SQLite** for managing a registry of persons (*personnes*). The API includes built-in security features such as **CORS**, **Rate Limiting**, and optional **Keycloak** authentication, along with **Swagger** API documentation.

![Swagger UI](swagger.png)

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Usage](#-usage)
- [API Endpoints](#-api-endpoints)
- [API Documentation (Swagger)](#-api-documentation-swagger)
- [Security Features](#-security-features)
- [Testing](#-testing)
- [Keycloak Integration (Optional)](#-keycloak-integration-optional)
- [License](#-license)

---

## ✨ Features

- Full **CRUD** operations for managing persons (nom, adresse)
- **CORS** support for cross-origin requests
- **Rate Limiting** — 100 requests per 15 minutes per IP
- **Swagger UI** for interactive API documentation
- **SQLite** database with auto-creation
- Optional **Keycloak** integration for OAuth2/OpenID Connect authentication
- **Postman** collection included for API testing
- CORS test page included (`test-cors.html`)

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| [Node.js](https://nodejs.org/) | Runtime environment |
| [Express 5](https://expressjs.com/) | Web framework |
| [SQLite3](https://www.sqlite.org/) | Embedded database |
| [cors](https://www.npmjs.com/package/cors) | CORS middleware |
| [express-rate-limit](https://www.npmjs.com/package/express-rate-limit) | Rate limiting |
| [swagger-ui-express](https://www.npmjs.com/package/swagger-ui-express) | API documentation |
| [yamljs](https://www.npmjs.com/package/yamljs) | YAML parser for OpenAPI spec |
| [Keycloak](https://www.keycloak.org/) | Identity & Access Management (optional) |

---

## 📁 Project Structure

```
secure-rest-api-example/
├── index.js                          # Main application entry point
├── database.js                       # SQLite database connection & schema
├── openapi.yaml                      # OpenAPI 3.0 specification
├── package.json                      # Node.js dependencies & scripts
├── keycloak-config.json              # Keycloak client configuration
├── api-realm-export.json             # Keycloak realm export for setup
├── Tests API.postman_collection.json # Postman collection for API testing
├── test-cors.html                    # HTML page to test CORS in browser
├── swagger.png                       # Swagger UI screenshot
└─�� .gitignore                        # Git ignore rules
```

---

## 📦 Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- (Optional) [Keycloak](https://www.keycloak.org/) server for authentication
- (Optional) [Postman](https://www.postman.com/) for API testing

---

## 🚀 Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Khaledblel/secure-rest-api-example.git
   cd secure-rest-api-example
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Start the server:**

   ```bash
   node index.js
   ```

4. The server will start on **http://localhost:3000**

   ```
   Connecté à la base de données SQLite.
   Server running on port 3000
   ```

---

## 💡 Usage

Once the server is running, you can interact with the API using `curl`, Postman, or any HTTP client.

### Example: Create a person

```bash
curl -X POST http://localhost:3000/personnes \
  -H "Content-Type: application/json" \
  -d '{"nom": "Jean Dupont", "adresse": "123 Rue de Paris"}'
```

### Example: Get all persons

```bash
curl http://localhost:3000/personnes
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Welcome message |
| `GET` | `/personnes` | Retrieve all persons |
| `GET` | `/personnes/:id` | Retrieve a person by ID |
| `POST` | `/personnes` | Create a new person |
| `PUT` | `/personnes/:id` | Update an existing person |
| `DELETE` | `/personnes/:id` | Delete a person |
| `GET` | `/api-docs` | Swagger UI documentation |

### Request/Response Format

**Create / Update a person (POST/PUT body):**

```json
{
  "nom": "Jean Dupont",
  "adresse": "123 Rue de Paris"
}
```

**Success response:**

```json
{
  "message": "success",
  "data": {
    "id": 1
  }
}
```

**Get all persons response:**

```json
{
  "message": "success",
  "data": [
    {
      "id": 1,
      "nom": "Jean Dupont",
      "adresse": "123 Rue de Paris"
    }
  ]
}
```

---

## 📖 API Documentation (Swagger)

Interactive API documentation is available via Swagger UI at:

```
http://localhost:3000/api-docs
```

The documentation is generated from the `openapi.yaml` file following the **OpenAPI 3.0** specification.

---

## 🔒 Security Features

### 1. CORS (Cross-Origin Resource Sharing)

CORS is enabled for all origins by default. To restrict to specific domains, modify `index.js`:

```javascript
// Restrict to specific origins:
app.use(cors({ origin: ['http://localhost:3000', 'http://localhost:4200'] }));
```

You can test CORS by opening `test-cors.html` in your browser and checking the console (F12).

### 2. Rate Limiting

The API is protected against abuse with rate limiting:

- **Window:** 15 minutes
- **Max requests:** 100 per IP per window
- **Message:** Returns a 429 status with a descriptive message when limit is exceeded

### 3. Keycloak Authentication (Optional)

See [Keycloak Integration](#-keycloak-integration-optional) section below.

---

## 🧪 Testing

### Using Postman

A Postman collection is included in the repository:

1. Open Postman
2. Import the file `Tests API.postman_collection.json`
3. Run the collection to test all API endpoints

### Using the CORS Test Page

1. Start the API server
2. Open `test-cors.html` in a web browser
3. Open Developer Tools (F12) → Console
4. Verify the CORS response in the console output

### Using curl

```bash
# Get all persons
curl http://localhost:3000/personnes

# Get person by ID
curl http://localhost:3000/personnes/1

# Create a person
curl -X POST http://localhost:3000/personnes \
  -H "Content-Type: application/json" \
  -d '{"nom": "Alice Martin", "adresse": "456 Avenue des Champs"}'

# Update a person
curl -X PUT http://localhost:3000/personnes/1 \
  -H "Content-Type: application/json" \
  -d '{"nom": "Alice Martin-Dupont", "adresse": "789 Boulevard Saint-Germain"}'

# Delete a person
curl -X DELETE http://localhost:3000/personnes/1
```

---

## 🔑 Keycloak Integration (Optional)

The project includes configuration files for integrating **Keycloak** as an identity provider using **OpenID Connect**.

### Setup

1. Install and run a Keycloak server
2. Import the realm configuration from `api-realm-export.json`
3. Configure the Keycloak client settings in `keycloak-config.json`
4. Uncomment the Keycloak-related code in `index.js`:

   ```javascript
   const session = require('express-session');
   const Keycloak = require('keycloak-connect');

   const memoryStore = new session.MemoryStore();

   app.use(session({
       secret: 'api-secret',
       resave: false,
       saveUninitialized: true,
       store: memoryStore
   }));

   const keycloak = new Keycloak({ store: memoryStore }, './keycloak-config.json');
   app.use(keycloak.middleware());
   ```

5. Protect routes by adding `keycloak.protect()` middleware to your endpoints

### Keycloak Client Configuration

| Property | Value |
|---|---|
| Client ID | `api-personne` |
| Protocol | `openid-connect` |
| Public Client | `false` |
| Direct Access Grants | `true` |
| Service Accounts | `true` |
| Authorization Services | `true` |

---

## 📄 License

This project is licensed under the **ISC** License.

---

## 👤 Author

**Khaledblel** — [GitHub Profile](https://github.com/Khaledblel)
