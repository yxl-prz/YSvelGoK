# ⚡️ YSvelGoK: High-Performance Svelte + Go + MongoDB Kit
YSvelGoK (Yaxel's Svelte + Go Kit) is a robust, full-stack boilerplate designed for rapid application development. It combines the raw speed and stability of Go for the backend with the reactive simplicity of Svelte for the frontend, all powered by the flexible MongoDB database.

<a href="https://www.mongodb.com/" alt="Database MongoDB">
        <img src="https://img.shields.io/badge/Database-MongoDB-00ED64?style=for-the-badge&logo=mongodb&logoColor=00ED64" /></a>
<a href="https://go.dev/" alt="API In Go">
        <img src="https://img.shields.io/badge/API-Go-00ADD8?style=for-the-badge&logo=go&logoColor=00ADD8" /></a>
<a href="https://svelte.dev/" alt="Frontend In Svelte">
        <img src="https://img.shields.io/badge/Frontend-Svelte-FF3E00?style=for-the-badge&logo=svelte&logoColor=FF3E00" /></a>

## Core Component Stack
There are three core components to this project, ensuring separation of workload, and maintainability.

This project follows a Model View Controller (MVC) architecture pattern to maintain. Svelte serves as the view, and the API as both the model (enforcing structure) and controller.

### 💾 Database ([MongoDB](https://www.mongodb.com/))
This layer utilizes MongoDB to provide a flexible and scalable data persistence solution.
* Schemaless Simplicity: Data is securely stored without the need for an intricate, pre-defined schema. New fields are automatically serialized into MongoDB from the Go structs and deserialized back into the User structure.

### ⚙️ [API](./api/)

The backend, built with [Go](https://go.dev/), acts as the central hub, providing high-performance routing, enforcing authorization, and handling core logic.

- ✅ [argon2](https://en.wikipedia.org/wiki/Argon2): Used for password hashing. Argon2 is a memory-hard and time-hard algorithm that securely hashes passwords with a randomized salt, offering strong protection against brute-force and rainbow table attacks.
- ✅ [JWT](https://www.jwt.io/): Provides stateless session management. Authorization status is determined by cryptographically verifying the token's signature, allowing the API to validate users without making an immediate database request for every secured route.


### 🖥️ [Frontend](./frontend/)
The user interface, powered by [Svelte](https://svelte.dev/), delivers an eye-pleasing, reactive, and highly efficient user experience.

- ✅ [Svelte](https://svelte.dev/): Compiles UI components into highly optimized vanilla JavaScript, resulting in fast load times and minimal overhead.
- ✅ [tailwind](https://tailwindcss.com/): To easily create an eye-pleasing interface while optimizing load times by only compiling used classes.
- ✅ [Bun](https://bun.sh/): The development environment is interpreted using [Bun](https://bun.sh/), a fast all-in-one JavaScript runtime and toolkit, ensuring optimal performance.

## 🚀 Getting Started (With Docker 🐋)
This set-up will be made with [Docker](https://www.docker.com/) compose, not only to streamline the deployment process, but to provide the blueprints to run this project in any OS.
### 1. Clone the repository
```sh
git clone https://github.com/yxl-prz/YSvelGoK
cd ./YSvelGoK
```
### 2. Edit neccesary environment variables
Rename `.env.example` to `.env` so Docker can read it once `docker compose` is executed.
```sh
cp ./.env.example ./.env
nano ./.env
```
### 3. ✈️ Deploy!
```sh
docker compose up -d
```