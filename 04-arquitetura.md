# Arquitetura técnica

## Tecnologias

PHP, Laravel, Filament, PostgreSQL, Nginx, Docker Compose, Git e PHPUnit.

## Visão lógica

```mermaid
flowchart TD
    U[Usuário] --> W[Interface web]
    W --> A[Aplicação Laravel / Filament]
    A --> V[Validação e autorização]
    V --> S[Serviços de negócio]
    S --> M[Persistência ORM]
    M --> D[(PostgreSQL)]
    S --> F[Armazenamento documental]
```

Diagrama conceitual, sem topologia operacional ou configurações privadas.

## Decisões

- Separação incremental das regras de negócio em serviços.
- Evolução do esquema por migrations.
- Transações e restrições de integridade para operações relacionadas.
- Ambiente de desenvolvimento conteinerizado.
- Estratégia comercial prevista: instalações independentes por escritório, com base de código unificada.

A separação em serviços ainda é incremental; não se afirma cobertura arquitetural integral.
