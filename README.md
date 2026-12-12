# Plataforma E-commerce — OpenMind

> **Repositorio oficial del equipo OpenMind** | Asignatura de Consultoría de Software — Universidad Autónoma de Chile

Plataforma tecnológica de **comercio electrónico** diseñada e implementada bajo el marco ágil **SCRUM** para optimizar la gestión, personalización y operación comercial de **3 emprendedores independientes**.

El sistema sigue el principio de **una instalación, una tienda** e incluye:
- **Tienda pública:** catálogo con variantes, carrito de compras, checkout multipasarela, cotización de envíos y seguimiento de pedidos.
- **Panel de administración:** gestión de productos e inventario, pedidos, promociones, medios de pago, operadores logísticos, informes, textos legales y configuración visual personalizable.

---

## Tabla de Contenidos

- [Equipo de Trabajo (OpenMind)](#equipo-de-trabajo-openmind)
- [Stack Tecnológico](#stack-tecnológico)
- [Pruebas y Aseguramiento de Calidad (QA)](#pruebas-y-aseguramiento-de-calidad-qa)
- [Inicio Rápido](#inicio-rápido)
- [Arquitectura del Directorio](#arquitectura-del-directorio)
- [Documentación Técnica](#documentación-técnica)
- [Flujo de Trabajo en Git](#flujo-de-trabajo-en-git)

---

## Equipo de Trabajo (OpenMind)

| Rol | Responsable | Funciones Principales |
| :--- | :--- | :--- |
| **Product Owner (PO)** | Marianela Pareja | Definición y priorización del product backlog, gestión de requerimientos y comunicación directa con el cliente. |
| **Scrum Master (SM)** | Lorenzo Cotta | Facilitación de ceremonias ágiles (Sprint Planning, Daily, Review, Retrospective), gestión de impedimentos y cumplimiento de SCRUM. |
| **Líder de QA** | Patricio Jaramillo | Diseño de la matriz de pruebas, ejecución de pruebas unitarias y de integración con Postman, aseguramiento de calidad y control de tickets. |
| **Responsable de Git** | Felipe Amaya | Administración de repositorios, definición de flujos de trabajo (*GitFlow*), políticas de ramas y revisión técnica de Pull Requests. |
| **Documentación Técnica** | Ismael Herrera | Redacción de actas, arquitectura de software, manuales técnicos y especificaciones funcionales en Confluence. |
| **Frontend Developer** | Francisco Salas | Diseño e implementación de interfaces de usuario (UI/UX), integración de servicios y lógica del cliente web. |
| **Backend Developer & Encargado de Despliegue** | Franco Hidalgo | Diseño e implementación de bases de datos y lógica de negocio, además del despliegue del proyecto. |

---

## Stack Tecnológico

### Frontend
- **Framework y Enrutamiento:** React 18, Vite 5 y React Router DOM 7
- **Lenguaje:** TypeScript 5
- **Estilos:** Tailwind CSS 4 y `magic.css`
- **Autenticación Cliente:** `@react-oauth/google` (Google Identity Services)

### Backend & Servicios
- **Lenguaje:** Python 3.11
- **Framework:** Django 5 & Django REST Framework (DRF) con `django-cors-headers`
- **Arquitectura:** Organización modular por capas (`presentation`, `application`, `domain`, `infrastructure`) con adaptadores para servicios externos
- **Seguridad y Autenticación:** Hashing con `argon2-cffi`, cifrado con `cryptography`, `google-auth` y autenticación por tokens / cookies
- **Procesamiento Multimedia y Documentos:** `Pillow` y `pillow-heif` (imágenes y HEIC/HEIF), `av` / PyAV (compresión de video MP4/WebM), `reportlab` y `pypdf` (PDF), `openpyxl` (exportación a Excel)

### Base de Datos & Persistencia
- **Relacional:** PostgreSQL 15 con Django ORM y `psycopg2-binary` (tiendas, usuarios, pedidos, promociones, pagos, envíos y configuraciones)
- **NoSQL:** MongoDB con `pymongo` (catálogo de productos, variantes, atributos y control atómico de stock)

### Infraestructura & Entorno Local
- **Virtualización:** Docker & Docker Compose (`db`, `mongodb`, `backend`, `expirador_pedidos`, `frontend` y `mailpit`)
- **Correo de Pruebas Local:** Mailpit (captura SMTP y visor web en el puerto `8025`)
- **Control de Versiones:** Git / GitHub

### Integraciones Externas
- **Pasarelas y Medios de Pago:** Transbank Webpay Plus, PayPal (con tipo de cambio del Banco Central de Chile), Mercado Pago, TUU, Linkify y transferencia bancaria
- **Envíos y Logística:** Chilexpress, Starken, tarifas configurables y retiro en tienda (con geocodificación opcional)
- **Comunicaciones y Analítica:** Google OAuth / Gmail API, Google Analytics y Meta Pixel

### Gestión & QA
- **Gestión Ágil:** Atlassian Jira & Confluence
- **Pruebas y Calidad:** Pruebas unitarias (`Django TestCase` en backend, `node --test` y `tsc` en frontend) y pruebas de API con Postman
- **Entorno de Desarrollo:** Visual Studio Code

---

## Pruebas y Aseguramiento de Calidad (QA)

El control de calidad del proyecto combina **pruebas unitarias automatizadas** en backend y frontend junto con **pruebas funcionales y de integración de APIs en Postman**:

| Tipo de Prueba | Herramienta / Enfoque | Alcance Cubierto |
| :--- | :--- | :--- |
| **Pruebas Unitarias (Backend)** | `Django TestCase` (`backend/apps/*/test*.py`) | Lógica de dominio, autenticación y seguridad (`authentication`), catálogo y stock (`catalog`), checkout, pagos, correos e informes (`core`), envíos (`shipping`), landing/actividades (`landing`) y configuración visual (`visual_config`). |
| **Pruebas Unitarias y Regresión (Frontend)** | `node --test` / Node (`frontend/tests/*.cjs`) y verificación estática con TypeScript (`tsc`) | Flujos de carrito y checkout, dashboard, reportes, editor visual, SEO/píxeles, consentimiento comercial y regresiones de interfaz. |
| **Pruebas de API (Postman)** | Colecciones Postman (ej. `backend/scripts/marketing-centralizado.postman_collection.json`, `backend/scripts/scrum521.postman_collection.json`) | Validación de endpoints REST, formato estándar de respuesta JSON (`exito`, `mensaje`, `data`), códigos HTTP, autenticación y flujos de integración end-to-end. |

### Ejecución rápida de verificaciones

**Frontend (verificación de tipos y baterías de prueba):**
```bash
cd frontend
npm run typecheck
npm run test:reports
npm run test:analytics
npm run test:dashboard
npm run test:visual
npm run test:editor-ux
```

**Backend (pruebas unitarias con Django sobre bases de prueba aisladas):**
Consultar el procedimiento seguro con bases temporales en [`EJECUCION_LOCAL.md`](EJECUCION_LOCAL.md) para evitar afectar datos locales de desarrollo.

---

## Inicio Rápido

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Felipeamaya15/ua-consultoria-openmind.git
   cd ua-consultoria-openmind
   ```

2. **Configurar variables de entorno:**
   ```powershell
   Copy-Item .env.example .env
   ```
   Completar los valores `REEMPLAZAR_*` en `.env` según el entorno local.

3. **Levantar servicios con Docker Compose:**
   ```bash
   docker compose up --build
   ```

Para requisitos previos, puertos, migraciones y mantenimiento detallado, revisar [`EJECUCION_LOCAL.md`](EJECUCION_LOCAL.md) y [`docs/instalacion-y-configuracion/requisitos-instalacion.md`](docs/instalacion-y-configuracion/requisitos-instalacion.md).

---

## Arquitectura del Directorio

```text
ua-consultoria-openmind/
├── backend/
│   ├── apps/                     # Módulos independientes de Django (Backend)
│   │   ├── authentication/       # Gestión de usuarios, tokens y configuración de login
│   │   ├── catalog/              # Catálogo, productos, carrito y gestión de stock
│   │   ├── core/                 # Tienda, pedidos, checkout, promociones, pagos e informes
│   │   ├── landing/              # Página de inicio, actividades y marketing
│   │   ├── shipping/             # Cotización y seguimiento de envíos
│   │   └── visual_config/        # Configuración visual y plantillas
│   └── scripts/                  # Scripts de soporte y colecciones Postman
├── frontend/                     # Aplicación cliente en Vite / React / TypeScript
│   ├── public/                   # Recursos estáticos (imágenes, iconos)
│   ├── src/
│   │   ├── components/           # Componentes UI reutilizables
│   │   ├── features/             # Módulos de negocio (storefront, admin)
│   │   └── services/             # Clientes HTTP y llamadas a la API REST
│   └── tests/                    # Pruebas unitarias y de regresión en Node
├── docs/                         # Documentación técnica, arquitectura e instalación
├── scripts/                      # Scripts de automatización y QA
├── docker-compose.yml            # Orquestación de contenedores
├── EJECUCION_LOCAL.md            # Guía de instalación, ejecución y actualización
└── README.md                     # Documentación general del repositorio
```

---

## Documentación Técnica

- **Índice técnico general:** [`docs/DOCUMENTACION_TECNICA.md`](docs/DOCUMENTACION_TECNICA.md)
- **Estándar de API REST:** [`docs/arquitectura/estandar-api.md`](docs/arquitectura/estandar-api.md)
- **Requisitos de instalación:** [`docs/instalacion-y-configuracion/requisitos-instalacion.md`](docs/instalacion-y-configuracion/requisitos-instalacion.md)
- **Guía de ejecución local:** [`EJECUCION_LOCAL.md`](EJECUCION_LOCAL.md)

---

## Flujo de Trabajo en Git

Para mantener la estabilidad del código, todo el equipo sigue las convenciones definidas por el Responsable de Git:

1. **La rama `main` está protegida.** No se realizan *commits* directos sobre ella.
2. Toda nueva funcionalidad o corrección debe desarrollarse en una rama dedicada (ej. `feature/nombre-tarea` o `bugfix/descripcion`).
3. Para integrar cambios a `main`, se debe abrir un **Pull Request (PR)** y contar con al menos una aprobación de QA u otro desarrollador.
4. Los mensajes de *commit* deben ser claros, descriptivos y, cuando corresponda, referenciar el identificador de la tarea en Jira.
