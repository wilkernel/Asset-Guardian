# Asset Guardian

[![CI](https://github.com/wilkernel/Asset-Guardian/actions/workflows/ci.yml/badge.svg)](https://github.com/wilkernel/Asset-Guardian/actions/workflows/ci.yml)

Sistema de gestão de manutenção de ativos industriais: cadastro de equipamentos, ordens de manutenção,
análise de falhas (FMEA) e indicadores MTBF, MTTR e OEE.

**Stack:** TypeScript · Node.js · Express · Prisma · PostgreSQL · React · Material UI · Recharts

## Executar com Docker

```bash
docker compose up --build
```

| Serviço | Endereço |
|---|---|
| Aplicação | http://localhost:8080 |
| API | http://localhost:3000/api |
| PostgreSQL | localhost:5432 |

As migrações do Prisma são aplicadas na subida do backend.

## Executar localmente

```bash
# Backend (porta 3000)
cd backend
cp .env.example .env
npm install
npx prisma migrate dev
npm run seed      # dados de exemplo (opcional)
npm run dev

# Frontend (porta 5173, com proxy para /api)
cd frontend
npm install
npm run dev
```

## API

| Recurso | Rota |
|---|---|
| Ativos | `/api/assets` |
| Manutenções | `/api/maintenance` |
| FMEA | `/api/fmea` |
| Relatórios e KPIs | `/api/reports` |

## Modelo de dados


```mermaid
erDiagram
    Asset {
        String id PK
        String code UK
        String name
        String manufacturer
        String model
        AssetType type
        String location
        DateTime acquisitionDate
        Int estimatedLife
        Float cost
        String serialNumber UK
        AssetStatus status
        DateTime lastMaintenance
        DateTime nextMaintenance
        Float mtbf
        Float mttr
        Float oee
        String description
    }

    MaintenanceRecord {
        String id PK
        String assetId FK
        MaintenanceType type
        String description
        Float cost
        DateTime date
        MaintenanceStatus status
        String responsible
        String technicianId FK
        Int duration
    }

    Technician {
        String id PK
        String name
        String email UK
        TechnicianSpecialty specialty
        TechnicianStatus status
    }

    FMEARecord {
        String id PK
        String assetId FK
        String failureMode
        String failureEffects
        Int severity
        Int occurrence
        Int detection
        Int rpn
    }

    Report {
        String id PK
        String assetId FK
        ReportType type
        String content
        ReportStatus status
    }

    Asset ||--o{ MaintenanceRecord : "possui"
    Asset ||--o{ FMEARecord : "possui"
    Asset ||--o{ Report : "gera"
    Technician ||--o{ MaintenanceRecord : "é atribuído a"
```

## Estrutura

```
backend/   API Express (controllers, routes, services) e schema Prisma
frontend/  Aplicação React (Vite)
```
