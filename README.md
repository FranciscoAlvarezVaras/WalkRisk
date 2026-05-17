# WalkRisk

> Risk sobre el mundo real — juego de estrategia territorial con estado geolocalizado en vivo.

![Status](https://img.shields.io/badge/status-design%20phase-800020?style=for-the-badge)
![Cloud](https://img.shields.io/badge/cloud-Google%20Cloud-10B981?style=for-the-badge&logo=googlecloud&logoColor=faf9f5&labelColor=10B981)
![License](https://img.shields.io/badge/license-MIT-1E1B4B?style=for-the-badge)

WalkRisk es un juego multijugador donde cada jugador conquista territorios reales caminando por ellos. La partida se simula sobre un mapa del mundo dividido en celdas; el estado se actualiza en streaming y la narrativa diaria se genera con un modelo de lenguaje.

Este repo contiene la **arquitectura, el diseño técnico y el roadmap**. El código se irá publicando por fases conforme avance la implementación.

---

## Arquitectura

```mermaid
flowchart LR
    A[Cliente web<br/>Leaflet + GPS] -->|location events| B[FastAPI<br/>Cloud Run]
    B -->|publish| C[(Pub/Sub<br/>location-events)]
    C --> D[Dataflow<br/>streaming pipeline]
    D -->|cell ownership| E[(Firestore<br/>game state)]
    E -->|reactive subscription| A
    D -->|daily summaries| F[Claude API<br/>narrative]
    F --> E
```

**Flujo en una frase:** el cliente publica eventos de localización → un pipeline de Dataflow los agrega por celda → Firestore mantiene el estado vivo de la partida → la narrativa diaria se enriquece con Claude.

---

## Stack

| Capa | Tecnología | Por qué |
|------|------------|---------|
| Frontend | Leaflet + JS | Mapa interactivo ligero, sin peso de framework |
| Backend | FastAPI sobre Cloud Run | API stateless, escala a cero, despliegue rápido |
| Ingesta | Cloud Pub/Sub | Buffer entre cliente y procesamiento, retención y reintento |
| Procesamiento | Cloud Dataflow (Apache Beam) | Streaming nativo, ventanas temporales, exactly-once |
| Estado | Cloud Firestore | Reactividad nativa para el cliente y lecturas baratas |
| LLM | Claude API | Narrativa diaria con tono consistente |
| Infra | Terraform + GCS remote state | Reproducible y revisable en PR |
| CI/CD | GitHub Actions | Despliegue automático a Cloud Run en merge a `main` |

---

## Roadmap

- [ ] **M0 — Diseño** *(en curso)*: documento de arquitectura, modelo de datos, contratos Pub/Sub.
- [ ] **M1 — Terraform base**: proyecto GCP, bucket de estado remoto, Pub/Sub + Firestore + Cloud Run.
- [ ] **M2 — Backend mínimo**: FastAPI con `POST /events` publicando a Pub/Sub.
- [ ] **M3 — Pipeline Dataflow**: agregación por celda, escritura a Firestore.
- [ ] **M4 — Frontend Leaflet**: mapa con celdas coloreadas por dueño y suscripción reactiva.
- [ ] **M5 — Narrativa Claude**: resumen diario de la partida.
- [ ] **M6 — Beta**: primera partida multijugador en Valencia.

---

## Por qué este proyecto

Tres razones:

1. **Forzarme a streaming de verdad.** La mayoría de proyectos de portfolio son batch (ETL nocturno). Aquí toca pensar en ventanas, ordering, late events y exactly-once desde el día uno.
2. **GCP de punta a punta.** Pub/Sub, Dataflow, Firestore, Cloud Run y Terraform en un mismo flujo, sin parchear con servicios simulados.
3. **Que sea divertido.** Si voy a invertir cientos de horas en un proyecto, prefiero que produzca un juego que se pueda probar caminando.

---

## Estructura del repo

```
WalkRisk/
├── infra/       # Terraform (próximamente)
├── api/         # FastAPI backend (próximamente)
├── pipeline/    # Dataflow / Beam (próximamente)
└── web/         # Cliente Leaflet (próximamente)
```

---

## Autor

Francisco Álvarez Varas — Data Engineer en formación · [LinkedIn](https://www.linkedin.com/in/frankalvarezv/) · [GitHub](https://github.com/FranciscoAlvarezVaras)

## License

[MIT](LICENSE).
