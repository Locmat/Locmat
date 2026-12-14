# Matías Ziade

**Ingeniería Civil en Computación (UTEM) · Full-Stack, Datos & Infraestructura Linux/Cloud**

Estudiante de 5° año de Ingeniería Civil en Computación, mención Informática, en la Universidad Tecnológica Metropolitana (UTEM), Santiago de Chile. Experiencia construyendo software full-stack en producción (**Python / FastAPI**, **TypeScript / Next.js**, **PostgreSQL**), pipelines de datos con búsqueda híbrida (`pgvector`), administración **Red Hat Enterprise Linux (certificación RH124)** y despliegue en contenedores y nube (**Docker**, **Microsoft Azure**, **Vercel**).

---

## Experiencia en Producción

- **[Acredittia](https://acredittia.cl/)** — *Desarrollador Full-Stack & Cloud*: Plataforma SaaS B2B de acreditación y certificación laboral mensual con IA. Implementación end-to-end en **FastAPI**, **SQLAlchemy 2.0**, **PostgreSQL 16** (RLS / `pgvector`), **Next.js 14**, **Microsoft Azure** (Container Apps, ACR, Key Vault, Blob Storage) e integraciones resilientes con **Buk API** y **WhatsApp Cloud API**.

---

## Proyectos Destacados (Open Source)

| Proyecto | Área | Descripción técnica | Estado |
|---|---|---|---|
| **[DocuLens](https://github.com/Locmat/doculens)** | Datos & IA (`pgvector`) | Pipeline ETL idempotente (SHA-256) y buscador híbrido SQL (`tsvector` GIN + `pgvector` HNSW con *Reciprocal Rank Fusion*) sobre normativa chilena en FastAPI, PostgreSQL 16 y Next.js 14. | [![CI](https://github.com/Locmat/doculens/actions/workflows/ci.yml/badge.svg)](https://github.com/Locmat/doculens/actions/workflows/ci.yml) |
| **[SysPulse](https://github.com/Locmat/syspulse)** | Infraestructura Linux & DevOps | Agente de observabilidad y auditoría de *hardening* para servidores RHEL/Linux (`systemd`, `/var/log/secure`), API FastAPI + PostgreSQL 16 con alertas deduplicadas, CI con Trivy e IaC en Azure Bicep. | [![CI](https://github.com/Locmat/syspulse/actions/workflows/ci.yml/badge.svg)](https://github.com/Locmat/syspulse/actions/workflows/ci.yml) |
| **[ParBench](https://github.com/Locmat/parbench)** | Cómputo Paralelo (C++20 / OpenMP) | Suite reproducible de benchmarks paralelos (*cache-tiled MatMul*, convolución 2D y Monte Carlo determinista), alcanzando hasta **6.96x** de *speedup* con verificación numérica automatizada (`CTest`). | [![CI](https://github.com/Locmat/parbench/actions/workflows/ci.yml/badge.svg)](https://github.com/Locmat/parbench/actions/workflows/ci.yml) |
| **[Análisis de Accidentes — DWH](https://github.com/Locmat/Analisis-de-Accidentes-de-Transito)** | Data Warehouse & BI | Proceso ETL en Python (`COPY` masivo y auditoría) y modelo dimensional en esquema estrella en PostgreSQL 16 (`FACT` + 4 dimensiones) sobre **670.679 registros** viales (DfT UK). | [Repositorio](https://github.com/Locmat/Analisis-de-Accidentes-de-Transito) |
| **[Escuela de Conductores CR](https://github.com/Locmat/escuela-conductores-cr)** | Web Comercial | Sitio web en producción con SEO local y captación directa vía WhatsApp para cliente real en Santiago. | [Ver sitio en vivo](https://escuela-conductores-cr.vercel.app/) |

---

## Stack Técnico & Certificaciones

| Categoría | Tecnologías y herramientas |
|---|---|
| **Lenguajes** | Python, TypeScript, SQL, C++20, Bash, HTML5 / CSS3 |
| **Backend & Datos** | FastAPI, SQLAlchemy 2.0, PostgreSQL 16 (`RLS`, `pgvector`, `tsvector`), Pytest, APIs REST, RBAC, Data Warehousing (Esquema Estrella), ETL |
| **Frontend** | Next.js 14, React, Tailwind CSS, Accesibilidad WCAG AA |
| **Cloud, Contenedores & CI/CD** | Docker, Docker Compose, Microsoft Azure (Container Apps, ACR, PostgreSQL Flexible Server, Key Vault, Blob Storage, Bicep IaC), GitHub Actions, Trivy, Vercel |
| **Sistemas & Certificación** | **Red Hat System Administration I (RH124)** — Red Hat Enterprise Linux 9.3, `systemd`, WSL |

---

## Contacto

- **LinkedIn:** [linkedin.com/in/matias-ziade-parada-469332401](https://www.linkedin.com/in/matias-ziade-parada-469332401)
- **Email:** [Matias.ziade@hotmail.com](mailto:Matias.ziade@hotmail.com)
- **Ubicación:** Santiago, Chile
