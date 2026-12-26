# Codex de los fundamentos a la práctica de proyectos - Listados de código

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | Español

## Sobre este libro

Este libro es una introducción práctica y sistemática a OpenAI Codex. Codex no es una herramienta de sugerencia de código «de autocompletado», sino un asistente de programación agéntico capaz de operar directamente el sistema de archivos, ejecutar comandos y gestionar Git; el libro explica a fondo su sistema de configuración, sus mecanismos de extensión y sus límites de seguridad, y ayuda a los desarrolladores a integrar de verdad la programación con IA en sus flujos de ingeniería cotidianos.

El libro se organiza con un enfoque «guiado por el objetivo de la aplicación»: cada capítulo comienza dejando claro «qué podrá entregar al terminar este capítulo», y todos los objetivos de entrega son resultados de ingeniería reales y utilizables, no «entender un concepto». Los volúmenes 1 a 3 consolidan las bases de CLI, configuración, extensiones y colaboración; los volúmenes 4 y 5 llevan las capacidades a negocios reales con dos proyectos completos de nivel producción (un sistema de gestión de laboratorio de ingeniería de la construcción y una plataforma SaaS de gestión unificada de identidades multiinquilino). Es adecuado para desarrolladores que quieren pasar de «saber usar el autocompletado» a «saber orquestar agentes», responsables técnicos y equipos que evalúan la adopción de herramientas de programación con IA.

## Características del libro

**Primero, guiado por el objetivo de la aplicación.** Cada capítulo parte del entregable y explica las funciones al revés, de modo que lo aprendido se reutiliza de inmediato en el trabajo, sin enumeraciones al estilo de un manual de parámetros.

**Segundo, dos proyectos completos de nivel producción.** Los volúmenes 4 y 5 están vinculados a dos proyectos full-stack reales y ejecutables en Next.js 15 (el sistema de gestión de laboratorio y la plataforma SaaS de identidad), que recorren todo el proceso de desarrollo agéntico desde los requisitos hasta el despliegue.

**Tercero, configuración y límites de seguridad explicados a fondo.** Gestión de configuración en varios niveles, el sistema de reglas AGENTS.md, los modos de aprobación y sandbox: no solo «cómo configurar», sino también «cuándo usarlo y qué pasa si no se usa».

**Cuarto, una línea base de versión actual.** El libro se escribió sobre la base de Codex CLI / App / extensión de IDE y el modelo GPT-5.4 de mayo de 2026, y el SDK cubre tanto TypeScript como Python.

## Repositorios de ejemplo

| Repositorio | Descripción |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | Proyecto práctico de sistema de gestión de laboratorio de ingeniería de la construcción basado en Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM, que cubre módulos de negocio como muestras de ensayo, catálogo de ítems de ensayo y flujos de informes |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | Proyecto práctico de plataforma SaaS de gestión unificada de identidades multiinquilino basado en Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM, que cubre multiinquilinato, autenticación JWT, tokens OAuth e intercepción de auditoría |

> Los repositorios de ejemplo que lo acompañan son proyectos ejecutables de forma independiente, con etiquetas congeladas, pruebas completas y CI; clone y ejecute.

## Sobre los listados de código

Todos los listados de código del libro están recopilados en este directorio y corresponden a los bloques de título «代码清单 N-M» (Listado N-M) del manuscrito.

### Entorno de ejecución

```bash
# Requisitos del entorno: Node.js 18+ (la CLI se distribuye mediante npm; el SDK de TypeScript depende del entorno de ejecución de Node.js); los ejemplos del SDK de Python requieren Python 3.10+
npm install -g @openai/codex
codex --version
# Los capítulos prácticos de proyecto (volúmenes 4/5) dependen de los repositorios de ejemplo: clone, cambie a la etiqueta congelada, entre en el directorio del proyecto e instale las dependencias
npm install
```

### Estructura de directorios

```
src/
├── 代码清单2-* … 代码清单41-*   # Capítulos 2-41, 176 archivos de listado en total (nombrados 「代码清单N-M_ 描述.扩展名」, es decir, ListadoN-M_ descripción.extensión)
└── extracted_code_manifest.json   # Índice de todos los listados (title/lang/chapter_file/line/extracted_file/source)
```
