# Odonto SaaS — Wiki

Sistema on-line de gestão para clínicas odontológicas: agenda, pacientes, prontuário, tratamentos, financeiro, estoque, comunicação e relatórios, com cada clínica isolada das demais.

## Documentação

| Documento | Para quê |
| --- | --- |
| [Padrão de Arquitetura Front-end](Padrão-de-Arquitetura-Front-end) | Como o front-end é organizado: pastas, nomes, componentes, API, testes e commits |

## Tecnologias

- **Front-end:** Next.js, React, TypeScript, styled-components, TanStack Query
- **Back-end:** Java 21, Spring Boot, PostgreSQL, Flyway
- **Ambiente:** Docker

## Como rodar

```bash
cp .env.example .env
docker compose up -d
cd backend && ./mvnw spring-boot:run
cd frontend && npm install && npm run dev
```

Depois, abra http://localhost:3000.