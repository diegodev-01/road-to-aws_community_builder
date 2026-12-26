# Roadmap hacia AWS Community Builder

Meta para Community Builder, definir y priorizar 3 temas clave con su descripción general, servicios de AWS asociados y próximos pasos en un medio público y compartible.

---

## Resumen de Prioridades

| Prioridad | Tema | Categoría AWS | Estado | Meta del fin de semana |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Empaquetado ligero con `leanpack` (mi proyecto) hacia Serverless | Serverless | ⏳ En progreso | Pulir `README.md` y definir caso práctico en AWS Lambda |
| **2** | Arquitecturas Serverless Orientadas a Eventos y Resiliencia (LocalStack + grafo) | Serverless | 📝 Pendiente | Diseñar diagrama de flujo (`CreateBucket` -> grafo) y manejo de errores |
| **3** | Ingeniería del Caos en Arquitecturas Híbridas (Serverless + Contenedores) | Containers / Serverless (Cloud Native) | 📝 Pendiente | Madurar entorno y definir 2–3 experimentos de caos (Fargate + Lambda) |

---

## Prioridad 1: Empaquetado Ligero con `leanpack` hacia Serverless

- **Categoría AWS:** Serverless
- **Herramientas / Servicios clave:** [`leanpack`](https://www.npmjs.com/package/leanpack) (proyecto propio), Node.js, AWS Lambda, Amazon API Gateway, Amazon S3.
- **Descripción general:** Usar mi paquete `leanpack` como punto de partida para mantener artefactos y dependencias limpias y ligeras antes de desplegar una función o servicio Serverless en AWS.
- **Prioridad 1:** Conectar una herramienta propia de código abierto (en el ecosistema JavaScript/Node.js) con una necesidad crítica en Serverless: reducir peso innecesario, eliminar dependencias sobrantes y lograr despliegues más rápidos y *cold starts* más cortos(o al menos ese es el plan xd).

**Entregables planificados:**

- [ ] Revisar y pulir el `README.md` de `leanpack` destacando el caso de uso para despliegues en AWS Lambda.
- [ ] Crear un mini-caso práctico (por ejemplo, una función ligera en Lambda conectada a API Gateway o procesando eventos de S3) empaquetada con `leanpack`.
- [ ] Documentar el antes y el después en tamaño del paquete y tiempos de despliegue/*cold start*(Esto en una futura version, de momento solo reduce el peso).

---

## Prioridad 2: Arquitecturas Serverless Orientadas a Eventos y Resiliencia en AWS

- **Categoría AWS:** Serverless
- **Servicios clave:** AWS Lambda, Amazon EventBridge, Amazon SQS, Amazon SNS, AWS Step Functions, Amazon CloudWatch (con LocalStack para pruebas locales).
- **Descripción general:** Ir más allá de una función aislada: ingestar eventos (como `CreateBucket` o cambios de recursos) y conectar servicios de forma asíncrona cuidando reintentos, *dead-letter queues* (DLQs), idempotencia, trazabilidad y el uso de esos eventos para construir un grafo de dependencias.
- **Por qué es prioridad 2:** Demuestra criterio de arquitectura distribuida y madurez en AWS. Partir de un caso real (capturar eventos y traducirlos en relaciones/nodos) permite mostrar cómo evitar cuellos de botella, duplicados y fallos silenciosos con valor práctico para la comunidad.

**Entregables planificados:**

- [ ] Dibujar el diagrama del flujo de eventos (`ingesta/productor -> bus/cola -> traductor/función -> DLQ`).
- [ ] Definir el escenario concreto (captura de eventos como `CreateBucket`, traducción a grafo de nodos/aristas y manejo de errores/reintentos).
- [ ] Documentar buenas prácticas de idempotencia, reintentos, DLQs y observabilidad básica en CloudWatch.

---

## Prioridad 3: Ingeniería del Caos en Arquitecturas Híbridas (Serverless + Contenedores)

- **Categoría AWS:** Containers / Serverless (Cloud Native)
- **Servicios clave:** Amazon ECS (con AWS Fargate), AWS Lambda, Amazon EventBridge, Amazon SQS, Amazon CloudWatch (y pruebas locales con LocalStack o inyección de fallos controlada).
- **Descripción general:** Ir más allá de solo levantar un contenedor o una función y probar qué ocurre cuando el sistema falla adrede: inyectar latencia o errores, tumbar tareas en contenedores, provocar cuellos de botella o duplicados, y validar cómo responden reintentos, DLQs, *graceful shutdown* y observabilidad.
- **Prioridad 3:** Demuestra mentalidad de *Day 2* y resiliencia real en arquitecturas híbridas. Mostrar qué se rompe cuando inyectas caos —y cómo blindarlo— aporta muchísimo más valor práctico que un "camino feliz" donde todo sale bien, cabe recalcar que debo considerar mejor el entorno especifico, esta idea aun no esta totalmente madura.

**Entregables planificados:**

- [ ] Definir 2 o 3 experimentos de caos concretos (ej. tumbar una tarea en Fargate a mitad del proceso, retrasar/fallar un consumidor o forzar mensajes duplicados).
- [ ] Documentar qué falló, qué se perdió o se duplicó y qué ajuste de resiliencia/observabilidad lo corrigió.
- [ ] Comparar cómo se comporta ante fallos una pieza Serverless frente a una en Contenedor en el mismo flujo.

---

## 🔗 Recursos y Referencias

- [Paquete `leanpack` en npm](https://www.npmjs.com/package/leanpack)
  - [Primer articulo publicado sobre `leanpack`](https://builder.aws.com/content/3NwJjl5NfIkatVaWXdQi7Y8Hxrx/leanpack-measure-before-you-package-your-lambdas)
- [AWS Community Builders Program](https://aws.amazon.com/developer/community/community-builders/)
