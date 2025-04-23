# 🛠️ Technical Documentation: CustomAuthenticationSPI

## ✨ What This SPI Does

This project implements a **custom authentication SPI** for Keycloak 26, allowing **external, decoupled login pages** to authenticate users securely through Keycloak. With this approach:

- You can build your **own login screen** (like with React) completely outside of Keycloak’s UI
- But still benefit from **Keycloak’s security model**, user management, and token issuance
- The login is triggered using a **JWT sent via a custom header `X-Konneqt-Token`**

---

## 🧩 How It Works

1. The SPI exposes a custom REST endpoint:  
   `POST /realms/test/authenticator/konneqt`
2. A frontend (like React) generates a valid JWT and sends it via `X-Konneqt-Token`
3. The SPI:
   - Validates the token
   - Creates the user in Keycloak if not found
   - Generates a new signed token
   - Redirects the user to a frontend profile page with this token in the URL

This enables seamless external login while preserving the full power of Keycloak.

---

## ⚙️ How We Built It

1. The Java class `KonneqtAuthenticatorResource.java` implements the custom logic
2. It's registered via `KonneqtAuthenticatorFactory.java`
3. The code is packaged as a `.jar` with Maven using:
   ```bash
   mvn clean package
   ```
4. Then we copy the JAR into Keycloak:
   ```bash
   docker cp target/CustomAuthenticationSPI-1.0-SNAPSHOT.jar keycloak_web:/opt/keycloak/providers
   ```
5. Finally, Keycloak is rebuilt to load the SPI:
   ```bash
   docker exec -it keycloak_web /opt/keycloak/bin/kc.sh build
   ```

You can also run all of this with:
```bash
make start-all
```

---
# 🛠️ Technical Documentation: CustomAuthenticationSPI

## 🔍 Overview

This project introduces a **custom Keycloak SPI** (Service Provider Interface) that enables authentication via a custom header `X-Konneqt-Token`. It supports:

- 🔐 Token-based login  
- 👤 Automatic user creation in the `test` realm  
- 🔁 Redirection with a user JWT  
- 🌐 React frontend for simple interaction  

---

## ⚙️ SPI Structure

### 📁 Java Package: `org.conneqt.authenticator`

- **`KonneqtAuthenticatorFactory.java`**
  - Registers the provider with ID: `authenticator`
  - Injects `KonneqtAuthenticatorResource` in `KeycloakSession`

- **`KonneqtAuthenticatorResource.java`**
  - REST endpoint for `POST /realms/test/authenticator/konneqt`
  - Reads JWT from `X-Konneqt-Token`
  - Validates and decodes JWT
  - If user doesn’t exist, it creates one automatically
  - Generates new JWT and responds with redirect (via `Location` header)

### 🔐 Token Signing

- Algorithm: `HS256`
- Secret: `super-strong-key-that-is-very-secure!`
- Fields: `sub`, `iat`, `exp`, etc.

---

## 📦 Token Format

Example JWT payload (sent by frontend or Postman):

```json
{
  "iss": "Online JWT Builder",
  "iat": 1710000000,
  "exp": 1710001200,
  "aud": "",
  "sub": "user@example.com"
}
```

---

## 🗂️ Frontend (React)

- Page: `/`  
  Allows email input and token submission.
- Page: `/profile`  
  Displays decoded JWT payload from the token returned by SPI.

---

## 🧪 How to Test

### ✅ Option 1: Via React Frontend

- Open: [http://localhost:3000](http://localhost:3000)
- Enter email and submit
- You’ll be redirected to `/profile?token=...`

### 🧪 Option 2: Via Postman or Curl

```bash
curl --location --request POST 'http://localhost:8080/realms/test/authenticator/konneqt' \
  --header 'X-Konneqt-Token: PUT_YOUR_JWT_HERE'
```

- JWT Generator: [http://jwtbuilder.jamiekurtz.com](http://jwtbuilder.jamiekurtz.com)
- Secret Key: `super-strong-key-that-is-very-secure!`
- Algorithm: `HS256`

---

## 🐳 Dockerized Setup

All services are orchestrated using `docker-compose`. The `Makefile` automates:

- SPI compilation
- `.jar` copy to Keycloak
- Keycloak `build` with custom provider
- Starting containers

---

## 🔧 Useful Commands

```bash
make build-spi            # Compile the SPI .jar
make copy-spi             # Copy JAR into Keycloak container
make rebuild-keycloak     # Rebuild Keycloak with new provider
make start-all            # All-in-one: build, inject, run everything
```

---

## 📁 Realm Auto Import

- File: `realm-export.json`
- Imported automatically on startup
- Contains realm `test` and configs

---

## 🛡️ Security Considerations

- JWT must be validated and signed server-side
- Expiration and iat are enforced
- No client credentials are required

---

## 🤝 Contributing

Want to extend this SPI? Fork it and explore the `KonneqtAuthenticatorResource.java` as your entry point.

---

## ✅ Unit Testing

This project includes unit tests to ensure the reliability of the authentication logic.

### 🧪 Testing Tools

- **JUnit 5**: For structuring and running tests
- **Mockito**: For mocking Keycloak’s internal services like `KeycloakSession`, `RealmModel`, and `UserModel`

### 🧬 What is Tested

- JWT validation logic (via `TokenValidator`)
- User creation logic:
  - User is retrieved from the realm
  - If not found, it is created and initialized with email, username, and enabled status
- JWT generation for the response

### 📁 Example Test Classes

- `KonneqtAuthenticatorResourceTest.java`
- `TokenValidatorTest.java`

You can run the tests with:

```bash
mvn test
```

These tests ensure that your SPI logic works in isolation, even without a running Keycloak instance.

