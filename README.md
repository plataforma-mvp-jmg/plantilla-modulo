# plantilla-modulo

Plantilla homologada de los módulos de la plataforma (MVP, datos sintéticos). Cada módulo nuevo
nace de este repo (*template repository*) y hereda sus controles.

## Qué trae

- **Límite de pedidos** por usuario en toda la API (429 al superarlo).
- **API Fastify** con el contrato de módulos: `/health`, `/ready` y `/meta` sin autenticación; todo
  lo demás bajo `/m/<id>/` exige el JWT de plataforma y un rol por endpoint.
- **`modulo.yaml`:** id, versión y roles. Un endpoint que pide un rol no declarado impide arrancar.
- **Verificación del JWT** con una copia de `@plataforma/auth` en `src/vendor/`, protegida por hash
  (`pnpm vendor:check`).
- **CI** que llama al workflow reutilizable de la plataforma (`modulo-pr.yml`) fijado por SHA:
  copia de auth, lint, tipos, tests con cobertura, build, **políticas** (`policy-check`), secretos
  (gitleaks) y dependencias (osv-scanner). `resumen` es el check obligatorio.
- **Gobierno:** CODEOWNERS al team `sistemas`, ruleset `github/rulesets/main-modulo.json`,
  `AGENTS.md` para asistentes de IA y plantilla de PR.
- **Dockerfile** con usuario no root y health check; la imagen se publica sola al mergear en `main`.

## Cómo correrlo

Requisitos: Node 26 y pnpm (`corepack enable pnpm`).

```bash
pnpm install
pnpm verify        # copia de auth, lint, tipos, tests y build
pnpm check         # lo mismo, con salida compacta (la que usa la IA)
pnpm dev           # http://127.0.0.1:3101 (usa la plataforma local en :8080)
```

Para verlo dentro de la plataforma, agregá el módulo al gateway (`GATEWAY_MODULOS` en el `.env` de
`plataforma`), al registry y tu usuario con un rol en `roles.local.yaml`.

## Al generar un módulo desde la plantilla

El aprovisionamiento (I2-3) lo hace solo. A mano, serían estos pasos:

1. Reemplazar `plantilla-modulo` por el id del módulo en `package.json`, `modulo.yaml`, `README.md` y `CHANGELOG.md`.
2. Ajustar los roles de `modulo.yaml` y `docs/permisos.md`.
3. Importar el ruleset y verificar secret scanning, push protection y alertas de Dependabot.

## Versiones de la plantilla

- **0.7.7** — CodeQL con configuración avanzada (ADR 0018 de plataforma): `modulo-ci.yml` llama a `modulo-codeql.yml` fijado en `1459243` y la configuración por defecto se desactiva. Así se analizan también los PRs de Dependabot. Controles fijados en `1459243`.
- **0.7.6** — Roles explícitos (ADR 0016 de plataforma): la documentación y los comentarios dicen "rol requerido" en vez de "rol mínimo", porque los roles no se heredan. Sin cambios de comportamiento.
- **0.7.5** — Dependabot agrupado: un PR por ecosistema y por semana (los de seguridad siguen aparte) y sin saltos mayores de TypeScript mientras typescript-eslint no soporte la 7.
- **0.7.4** — Controles fijados en plataforma `68aeb07` (#35): los PR de Dependabot cumplen GOB-06 sin la sección de IA (el autor sale del evento de GitHub, no de la descripción).
- **0.7.3** — Controles fijados en plataforma `43193dd` (#33, I4-5): la promoción busca el éxito en staging en todo el historial (paginado) y el resumen del run muestra el historial de producción y avisa cuando el pedido es un rollback.
- **0.7.2** — Controles fijados en plataforma `ede8109` (#25): el registry se lee en modo tolerante y un campo nuevo ya no bloquea los PR de los módulos.
- **0.7.1** — Controles fijados en plataforma `6ab11d8`: el registry ya usa `datos.base` y los controles fijados en una versión anterior no lo reconocían.
- **0.7.0** — Base de datos (I4-4, ADR 0015 de plataforma): si el registry declara `datos.base: postgres`,
  el deployer le da al módulo un esquema y un rol propios y le pasa `DATABASE_URL` y `DB_SCHEMA`. Repositorio
  de notas en Postgres (consultas parametrizadas) o en memoria sin base; migraciones en `migraciones/`
  (`node dist/migrar.js`, solo hacia adelante, con control de hash); `/ready` comprueba la base; página
  inicial en `/m/<id>/`.
- **0.6.0** — Promoción a producción: workflow `promover` (Actions → promover, con el digest que está
  sano en staging). GitHub pide la aprobación del PO (riesgo medio/alto) y de Sistemas, y el deployer de
  producción la vuelve a verificar por API (ADR 0014 de plataforma). Los pedidos de despliegue llevan
  `task: deploy:plataforma`.
- **0.5.0** — Al publicar, la CI pide el despliegue a staging; lo ejecuta el deployer de Sistemas tras verificar
  la atestación (ADR 0012 de plataforma).
- **0.4.0** — Al mergear en `main`, la CI publica la imagen en GHCR por digest, con prueba de humo,
  SBOM y atestaciones de procedencia y SBOM (`modulo-publicar.yml`, ADR 0011 de plataforma). Dockerfile
  corregido para Node 26 (corepack). Ruleset con CodeQL obligatorio.
- **0.3.0** — Límite de pedidos por usuario con `@fastify/rate-limit` (120 por minuto,
  `RATE_LIMIT_POR_MINUTO`), declarado en cada ruta de la API: lo exige CodeQL
  (`js/missing-rate-limiting`) en los endpoints que acceden a archivos o a la base. 429 en Problem Details.
- **0.2.0** — CI por workflow reutilizable de la plataforma con `policy-check`; reporte de cobertura
  `json-summary`; piso de cobertura 50 % (el mínimo por riesgo lo exige COD-05); plantilla de PR
  con la sección de asistencia de IA obligatoria.
- **0.1.0** — Versión inicial.

## Documentación

- `docs/funcional/` — qué resuelve el módulo y para quién.
- `docs/tecnica/` — arquitectura y diagramas.
- `docs/permisos.md` — matriz de roles y endpoints.
- `docs/runbook.md` — operación y fallas conocidas.
- `docs/adr/` — decisiones del módulo.
