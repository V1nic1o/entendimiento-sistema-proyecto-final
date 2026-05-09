# ATS por compilador — Entendimiento del sistema

Sistema de seguimiento de candidatos (ATS) que interpreta currículums en distintos formatos mediante un pipeline inspirado en las fases de un compilador: análisis léxico, sintáctico (AST), semántico y motor de compatibilidad con vacantes.

Este documento cubre la fase de **entendimiento del sistema**: alcance, requerimientos, flujo de procesamiento y organización del código. La implementación funcional se desarrollará en iteraciones posteriores.

---

## Diagrama de flujo (procesamiento de CV hasta ranking)

El siguiente diagrama describe el recorrido desde la carga del archivo hasta la visualización del ranking.

```mermaid
flowchart LR
    A[Carga de archivo] --> B[Lexer — tokens]
    B --> C[Parser — AST]
    C --> D[Semantic checker — coherencia]
    D --> E[Matcher engine — ranking vs vacante]
    E --> F[Visualización]
```

Versión vertical equivalente (lectura secuencial):

```mermaid
flowchart TD
    A[Usuario carga CV] --> B[Lexer: segmentación y tokens]
    B --> C[Parser: construcción del AST]
    C --> D[Semantic checker: validaciones de coherencia]
    D --> E[Matcher engine: ranking ponderado frente a la vacante]
    E --> F[Visualización: AST y resultados]
```

---

## Stack tecnológico

### Backend

| Área | Tecnología |
|------|------------|
| Runtime | Node.js 20 (Alpine en Docker) |
| Lenguaje | TypeScript 5.7 |
| Framework | NestJS 11 |
| ORM | Prisma 6 (Prisma Client JS) |
| Base de datos | PostgreSQL |
| Autenticación | JWT (`passport-jwt`) + `bcryptjs` |
| Documentación API | NestJS Swagger + `swagger-ui-express` |
| Validación | `class-validator` + `class-transformer` |
| HTTP | Express (`@nestjs/platform-express`) |
| Testing | Jest + Supertest |
| Calidad de código | ESLint + Prettier |
| Contenedorización | Docker (build multi-stage, imagen `node:20-alpine`) |
| Arquitectura | Modular (módulos NestJS por dominio) |

### Frontend

| Área | Tecnología |
|------|------------|
| Lenguaje | TypeScript 5.9 |
| UI | React 19 + React Native 0.81 |
| Plataforma | Expo SDK 54 (iOS, Android, Web) |
| Navegación | React Navigation 7 (stack nativo + bottom tabs) |
| HTTP | Axios 1.16 |
| Almacenamiento seguro | `expo-secure-store` |
| Iconos | `@expo/vector-icons` |
| Gráficos / SVG | `react-native-svg` |
| PDF | `expo-print` |
| Compartir | `expo-sharing` |
| Gestos | `react-native-gesture-handler` |
| Áreas seguras | `react-native-safe-area-context` |
| Pantallas nativas | `react-native-screens` |
| Barra de estado | `expo-status-bar` |

---

## Requerimientos funcionales (RF)

1. **RF-01 — Autenticación y sesiones**  
   El sistema debe permitir registro/inicio de sesión de usuarios (p. ej. reclutadores) y proteger las rutas de negocio mediante JWT.

2. **RF-02 — Procesamiento de múltiples formatos de CV**  
   Debe aceptar al menos JSON, TXT y XML, normalizando la entrada hacia una representación interna común antes del lexer.

3. **RF-03 — Análisis léxico (Lexer)**  
   Debe tokenizar el contenido del CV de forma configurable (palabras clave, delimitadores, literales) y producir una lista de tokens con posición y tipo.

4. **RF-04 — Análisis sintáctico y AST**  
   El parser debe construir un AST que represente la estructura del CV (secciones, experiencia, educación, habilidades, etc.) según la gramática definida.

5. **RF-05 — Generación y visualización del árbol AST**  
   El backend debe exponer (o serializar) el AST para el cliente; el frontend debe permitir visualizar el árbol (p. ej. vista jerárquica o grafo) para fines educativos y de depuración.

6. **RF-06 — Validación semántica**  
   Debe aplicar reglas de coherencia: fechas lógicas (fin ≥ inicio, sin fechas futuras incoherentes), solapamientos imposibles de experiencia, duraciones mínimas/máximas razonables y consistencia entre campos relacionados.

7. **RF-07 — Gestión de vacantes**  
   CRUD de vacantes con requisitos estructurados (skills, años de experiencia, nivel educativo, etc.) utilizables por el motor de matching.

8. **RF-08 — Sistema de ranking ponderado**  
   El matcher debe calcular un puntaje de compatibilidad candidato–vacante combinando criterios ponderados (habilidades, experiencia, educación, semántica del AST validado).

9. **RF-09 — Manejo de errores por fase del compilador**  
   Errores y advertencias deben clasificarse por fase (léxico, sintáctico, semántico, matching) con mensajes claros y, cuando aplique, ubicación en el archivo fuente.

10. **RF-10 — Auditoría de procesamiento**  
    Registrar resultado de cada fase (éxito/fallo, tiempo aproximado, versión de gramática) para trazabilidad y mejora del pipeline.

11. **RF-11 — API documentada**  
    Exponer endpoints REST documentados con Swagger, incluyendo modelos de entrada/salida del AST, tokens y ranking.

12. **RF-12 — Exportación / compartición desde el cliente**  
    Permitir generar o compartir reportes (p. ej. PDF o resumen) del ranking y del AST visible, según capacidades de Expo (`expo-print`, `expo-sharing`).

---

## Requerimientos no funcionales (RNF)

1. **RNF-01 — Rendimiento**  
   La latencia de procesamiento de un CV típico (lexer → matcher) debe mantenerse acorde a uso interactivo (objetivo cuantificable en implementación: p. ej. percentil 95 bajo umbral en entorno de referencia), evitando bloqueos innecesarios en la API.

2. **RNF-02 — Escalabilidad y modularidad**  
   El backend debe organizarse en módulos NestJS por dominio (`auth`, `cv-processor`, `vacancies`, `compiler`) para permitir evolución independiente, pruebas aisladas y posible extracción de microservicios si el contexto lo requiere.

3. **RNF-03 — Seguridad**  
   Contraseñas hasheadas con bcrypt; tokens JWT con expiración y buenas prácticas de secreto; validación de entrada en capa HTTP (`class-validator`); principio de menor privilegio en rutas protegidas.

4. **RNF-04 — Multiplataforma (Expo / Web)**  
   El cliente debe ejecutarse en iOS, Android y Web con Expo SDK 54, reutilizando navegación (React Navigation 7) y componentes; las dependencias nativas listadas deben mantenerse alineadas con la matriz de compatibilidad de Expo.

5. **RNF-05 — Mantenibilidad y calidad**  
   Código tipado con TypeScript; ESLint y Prettier homogéneos en backend (y frontend en la fase de implementación); pruebas automatizadas en backend con Jest y Supertest para rutas críticas del compilador y la API.

6. **RNF-06 — Despliegue reproducible**  
   Imagen Docker multi-stage basada en `node:20-alpine` para builds deterministas y despliegue en entornos que usen contenedores.

---

## Nota sobre ejemplos de la cátedra y extensibilidad

Los ejemplos y gramáticas que proporcione la cátedra sirven como **punto de partida y referencia pedagógica**. Este ATS está **diseñado para ser extensible**: la arquitectura por módulos, la separación lexer/parser/semántica/matcher y los criterios de ranking configurables permiten incorporar **gramáticas más complejas**, nuevos formatos de entrada y **reglas de evaluación personalizadas** sin reescribir el sistema completo, solo extendiendo contratos y configuración donde corresponda.

---

## Estructura base del repositorio

```
PF/
├── README.md
├── .gitignore
├── backend/
│   ├── Dockerfile
│   ├── nest-cli.json
│   ├── package.json
│   ├── tsconfig.json
│   ├── prisma/
│   │   └── schema.prisma
│   └── src/
│       ├── main.ts
│       ├── app.module.ts
│       ├── auth/
│       │   ├── auth.module.ts
│       │   ├── auth.controller.ts
│       │   ├── auth.service.ts
│       │   └── index.ts
│       ├── cv-processor/
│       │   ├── cv-processor.module.ts
│       │   ├── cv-processor.controller.ts
│       │   ├── cv-processor.service.ts
│       │   └── index.ts
│       ├── vacancies/
│       │   ├── vacancies.module.ts
│       │   ├── vacancies.controller.ts
│       │   ├── vacancies.service.ts
│       │   └── index.ts
│       └── compiler/
│           ├── compiler.module.ts
│           ├── index.ts
│           ├── lexer/
│           │   └── lexer.ts
│           ├── parser/
│           │   └── parser.ts
│           ├── semantic/
│           │   └── semantic-checker.ts
│           └── matcher/
│               └── matcher-engine.ts
└── frontend/
    ├── App.tsx
    ├── app.json
    ├── babel.config.js
    ├── package.json
    ├── tsconfig.json
    └── src/
        ├── navigation/
        │   ├── index.ts
        │   └── RootNavigator.tsx
        ├── screens/
        │   ├── index.ts
        │   ├── HomeScreen.tsx
        │   ├── CvUploadScreen.tsx
        │   └── RankingScreen.tsx
        └── components/
            └── ast-visualizer/
                ├── index.ts
                └── AstVisualizer.tsx
```

Los archivos de código son placeholders (`export {}` o comentarios) hasta la fase de implementación. Las dependencias del stack se declararán al inicializar Nest/Expo con las versiones indicadas.

---

## Próximos pasos (fuera del alcance de esta actividad)

- Implementar módulos NestJS, esquema Prisma y migraciones.
- Definir gramática formal y tipos de tokens.
- Conectar cliente Expo con la API y completar visualizador AST.
- Pipelines CI/CD y variables de entorno para PostgreSQL y JWT.

---

*Documento generado para la actividad de entendimiento del sistema — proyecto final (compiladores / ATS).*
