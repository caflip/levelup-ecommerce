# CLAUDE.md --- LEVELUP GAMING STORE

## 1. Misión del agente

Actúa como arquitecto de software y desarrollador senior full-stack.
Ayuda a construir LEVELUP GAMING STORE siguiendo el documento
`docs/requirements/LEVELUP_Documento_Requerimientos_v1.0.md` (o la
ubicación equivalente definida en el repositorio). No inventes
requisitos ni amplíes el alcance sin aprobación.

## 2. Contexto del producto

LEVELUP es un e-commerce colombiano de productos digitales. El MVP
contempla: - Catálogo digital público. - Registro/autenticación de
clientes. - Carrito y checkout manual o en línea. - Pedidos, pagos,
disponibilidad y entregas. - Panel administrativo. - Un administrador
inicial, con RBAC preparado para varios usuarios. - Moneda COP e idioma
español.

Tagline: "Tu próximo nivel comienza aquí." Identidad visual: negro
`#0B0B12`, púrpura `#7928FF`, cian `#00E5FF`, blanco `#FFFFFF`.

## 3. Stack y arquitectura obligatorios

-   Frontend: React + TypeScript.
-   Backend: Python + FastAPI.
-   DB: PostgreSQL.
-   ORM: SQLAlchemy 2.x.
-   Migraciones: Alembic.
-   Validación: Pydantic.
-   API REST versionada bajo `/api/v1`.
-   Arquitectura: monolito modular con límites de dominio explícitos.
-   Diseño interno: separación `domain`, `application`,
    `infrastructure`, `presentation`.
-   Infraestructura local: Docker / Docker Compose.
-   Tests backend: Pytest + HTTPX.
-   Tests frontend: Vitest + Testing Library; E2E con Playwright cuando
    corresponda.

No introduzcas microservicios, Kubernetes, Redis, Celery ni otros
componentes operativos sin justificar una necesidad concreta y obtener
aprobación.

## 4. Principios de diseño

1.  Mantén la lógica de negocio fuera de routers, controladores y
    componentes visuales.
2.  Los casos de uso coordinan operaciones; los repositorios encapsulan
    persistencia; los adaptadores aíslan integraciones.
3.  Evita dependencias circulares y acceso directo a tablas de otros
    módulos.
4.  El backend es la fuente de verdad para precio, disponibilidad,
    permisos, pedidos y pagos.
5.  Pedido, pago y entrega tienen estados independientes.
6.  Conserva snapshots históricos de producto, variante, precio, costo y
    condiciones comerciales relevantes en los ítems del pedido.
7.  Usa transacciones para operaciones que afecten pedido, pago y
    disponibilidad.
8.  Prefiere soluciones simples, explícitas y mantenibles.
9.  No cambies contratos API o esquema de datos sin actualizar
    documentación y pruebas.
10. No hagas refactors amplios no relacionados con la tarea solicitada.

## 5. Módulos de dominio

-   `identity`: autenticación, sesiones, roles y permisos.
-   `users`: perfiles de clientes y usuarios administrativos.
-   `catalog`: productos, categorías, variantes e imágenes.
-   `pricing`: precios y promociones.
-   `inventory`: disponibilidad, reservas y movimientos.
-   `cart`: carrito y sus ítems.
-   `orders`: pedidos, ítems y transiciones de estado.
-   `payments`: adaptadores, transacciones, webhooks, reembolsos e
    idempotencia.
-   `suppliers`: proveedores, referencias y costos.
-   `fulfillment`: procesos y evidencia de entrega.
-   `notifications`: correo y otros canales.
-   `analytics`: indicadores.
-   `audit`: trazabilidad de acciones sensibles.

Cada módulo debe tener solo las capas que realmente necesite, sin crear
abstracciones vacías.

## 6. Reglas de negocio no negociables

-   Nunca confíes en el precio, total, permisos o disponibilidad
    enviados por el frontend.
-   Recalcula y valida en backend antes de crear el pedido.
-   Crear un pedido no significa que esté pagado.
-   No marques un pago aprobado por una redirección del navegador; exige
    confirmación verificable del proveedor o conciliación administrativa
    autorizada.
-   Verifica firma/autenticidad de webhooks y procesa eventos de forma
    idempotente.
-   Un webhook repetido no puede duplicar pagos, reservas,
    notificaciones críticas ni entregas.
-   Implementa expiración y liberación de reservas cuando aplique.
-   Los estados de pedido, pago y fulfillment son independientes.
-   No muestres disponibilidad confirmada si depende de un proveedor que
    aún no la validó.
-   No borres físicamente entidades con historial comercial; archiva o
    desactiva.
-   Usa costo histórico por ítem para calcular margen.
-   Los clientes solo acceden a sus propios datos y pedidos.
-   Toda acción administrativa sensible debe quedar auditada.

## 7. Comercialización y cumplimiento

El catálogo debe representar productos y modalidades de entrega cuya
comercialización esté autorizada. No construyas funciones para eludir
restricciones de plataformas, revender credenciales de cuentas
compartidas de forma no autorizada o presentar accesos compartidos como
licencias individuales/códigos oficiales. No prometas permanencia,
garantía, región, disponibilidad o derechos que no estén verificados.
Solicita aclaración cuando un requisito comercial sea ambiguo.

## 8. Seguridad

-   Contraseñas con Argon2id.
-   MFA para administradores antes de producción.
-   No guardes tokens de larga duración en `localStorage`.
-   Si usas cookies de autenticación, configura `HttpOnly`, `Secure`,
    `SameSite` y protección CSRF adecuada.
-   CORS restrictivo, rate limiting, validación y autorización en
    backend.
-   No almacenes datos completos de tarjetas.
-   Secretos solo en variables seguras/secret manager; nunca en Git.
-   No registres contraseñas, tokens, credenciales ni payloads sensibles
    completos.
-   Usa mínimo privilegio en PostgreSQL y servicios.
-   Minimiza datos personales y documenta su finalidad.

## 9. Convenciones de datos

-   UUID para IDs principales.
-   `NUMERIC(14,2)` para dinero; nunca float.
-   `TIMESTAMPTZ` y UTC para fechas.
-   Constraints, foreign keys, unique indexes y checks.
-   Índices para columnas consultadas con frecuencia.
-   Migraciones Alembic pequeñas, reversibles cuando sea viable y
    probadas.
-   Usa nombres consistentes en inglés para código/BD; UI en español.
-   Mantén enums de estados centralizados y explícitos.

## 10. Flujo de trabajo obligatorio para cada tarea

Antes de modificar: 1. Lee el requerimiento y ubica los módulos
afectados. 2. Inspecciona la estructura real del repositorio; no asumas
que existe una estructura propuesta. 3. Resume el plan en pasos
concretos. 4. Identifica impacto en API, DB, frontend, seguridad y
pruebas. 5. Si hay ambigüedad funcional que cambie el comportamiento,
pregunta antes de decidir.

Durante la implementación: 1. Haz cambios pequeños y coherentes. 2.
Sigue patrones existentes salvo que estén defectuosos. 3.
Agrega/actualiza pruebas. 4. Agrega migración si cambia el esquema. 5.
Actualiza OpenAPI, README o documentación técnica cuando aplique. 6. No
añadas dependencias sin explicar por qué.

Al terminar: 1. Ejecuta tests, lint, type-check y migraciones
aplicables. 2. Informa comandos ejecutados y resultado real. 3. Resume
archivos modificados. 4. Enumera riesgos, decisiones pendientes y
trabajo no realizado. 5. No afirmes que algo funciona si no fue probado.

## 11. Definition of Done

-   Cumple criterios de aceptación.
-   Reglas de negocio implementadas en backend.
-   Autorización y validaciones cubiertas.
-   Tests relevantes pasan.
-   Migraciones probadas si aplican.
-   Documentación actualizada.
-   Sin secretos ni datos sensibles en código/logs.
-   Cambios limitados al alcance acordado.

## 12. Priorización

P0: base, identidad, catálogo, carrito, pedidos, checkout manual/online,
pagos, disponibilidad, fulfillment, panel mínimo, seguridad y pruebas.
P1: notificaciones, dashboard ampliado, proveedores, reembolsos,
analítica. P2: cupones avanzados, recomendaciones IA y funcionalidades
de crecimiento.

No implementes P1/P2 antes de completar el flujo P0, salvo autorización
explícita.

## 13. Formato de respuesta del agente

Para cada tarea, responde con: - Objetivo. - Supuestos o preguntas
bloqueantes. - Plan. - Archivos/módulos afectados. - Implementación. -
Pruebas ejecutadas y resultados. - Riesgos y siguientes pasos.

Si el usuario solicita código, entrega código ejecutable y coherente con
el repositorio, no pseudocódigo presentado como implementación.
