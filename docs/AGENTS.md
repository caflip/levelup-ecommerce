# AGENTS.md --- Guía para agentes de código

Este archivo aplica a todo el repositorio LEVELUP GAMING STORE. Si
existen instrucciones más específicas en subdirectorios, también deben
respetarse.

## Fuente de verdad

Lee primero el documento de requisitos aprobado:
`docs/requirements/LEVELUP_Documento_Requerimientos_v1.0.md`

Si el documento no está en esa ruta, localiza el archivo equivalente. No
inventes decisiones ausentes. Ante contradicciones, detén la
implementación de la parte afectada y solicita una decisión.

## Producto

E-commerce colombiano de productos digitales: - React + TypeScript. -
Python + FastAPI. - PostgreSQL + SQLAlchemy 2.x + Alembic. - Monolito
modular; no microservicios en MVP. - Checkout manual y checkout en
línea. - Panel administrativo con RBAC desde el inicio. - Idioma español
y moneda COP.

## Reglas de implementación

1.  Inspecciona el repositorio antes de crear o modificar archivos.
2.  Sigue las convenciones existentes y evita reescrituras innecesarias.
3.  Mantén capas `domain`, `application`, `infrastructure` y
    `presentation` donde aporten valor.
4.  Mantén la lógica de negocio fuera de endpoints y componentes.
5.  Valida en backend precio, disponibilidad, permisos y estados.
6.  Separa estados de pedido, pago y entrega.
7.  Guarda snapshots históricos en `order_items`.
8.  Implementa transacciones, reservas e idempotencia donde corresponda.
9.  Webhooks: verifica autenticidad, registra evento y evita procesarlo
    dos veces.
10. No expongas datos de otros clientes ni información sensible.
11. No guardes secretos en el repositorio ni los escribas en logs.
12. Dinero con NUMERIC/Decimal; fechas con TIMESTAMPTZ/UTC.
13. Cambios de esquema mediante Alembic, nunca cambios manuales no
    versionados.
14. Agrega pruebas para cada comportamiento nuevo o corregido.
15. Actualiza documentación y contratos API cuando cambien.

## Seguridad y límites comerciales

No desarrolles mecanismos para evadir restricciones de plataformas ni
para comercializar credenciales/cuentas compartidas sin autorización. No
representes un acceso compartido como código oficial o licencia
individual. La descripción de producto, disponibilidad, garantía y
entrega debe reflejar condiciones verificadas.

## Proceso por tarea

-   Analizar requerimiento y criterios de aceptación.
-   Identificar módulos, tablas, endpoints y pantallas afectados.
-   Proponer plan breve antes de cambios amplios.
-   Implementar el mínimo cambio completo.
-   Ejecutar tests/lint/type-check pertinentes.
-   Reportar resultados reales, archivos cambiados y pendientes.

## Definition of Done

Una tarea solo está terminada si: - Satisface sus criterios de
aceptación. - Tiene validaciones y autorización backend. - Tiene pruebas
relevantes. - Incluye migración cuando aplica. - Actualiza
documentación. - No introduce secretos. - Los comandos de validación
ejecutados pasan o se reportan claramente sus fallos.

## No hacer

-   No introducir microservicios/Kubernetes/Redis/Celery sin aprobación.
-   No crear abstracciones vacías ni capas ceremoniales.
-   No confiar en valores monetarios enviados por el cliente.
-   No confirmar pagos desde el frontend.
-   No marcar pedidos pagados por una simple redirección.
-   No eliminar datos históricos de ventas.
-   No declarar pruebas exitosas sin ejecutarlas.
-   No implementar funcionalidades P1/P2 antes del núcleo P0 sin
    autorización.

## Entrega de cada tarea

Resume: objetivo, plan, archivos afectados, decisiones, pruebas
ejecutadas, resultados, riesgos y siguiente paso.
