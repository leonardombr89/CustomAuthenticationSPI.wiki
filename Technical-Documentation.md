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

