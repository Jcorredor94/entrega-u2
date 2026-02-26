# Laboratorio Técnico CI/CD - Fundamentos de DevOps

Este repositorio contiene la resolución de la Actividad 3, implementando un pipeline de Integración Continua (CI) y definiendo un pipeline de Entrega Continua (CD) para una aplicación web agnóstica basada en Node.js.

## Flujo CI/CD Implementado

### 1. Integración Continua (CI) - GitHub Actions

El pipeline está definido en `.github/workflows/ci.yml` y se ejecuta automáticamente ante cada `push` o `pull request` hacia la rama principal. Sus pasos son:

- **Checkout:** Clona el código fuente en el runner de GitHub.
- **Instalación:** Descarga e instala las dependencias de Node.js necesarias.
- **Análisis Estático:** Ejecuta herramientas de linting (simulado) para asegurar la calidad del código.
- **Testing:** Ejecuta las pruebas unitarias utilizando el framework Jest.

### 2. Entrega Continua (CD) - Jenkins

El pipeline está definido de forma declarativa en el archivo `Jenkinsfile`. Sus _stages_ son:

- **Clonar el repositorio:** Obtiene la última versión del código validado.
- **Construir imagen Docker:** Utiliza el `Dockerfile` del proyecto para empaquetar la aplicación.
- **Publicar en registro:** Se autentica en DockerHub y sube la imagen lista para ser desplegada en cualquier entorno agnóstico.

## Tecnologías Utilizadas

- Node.js & Express (App Web)
- Jest (Testing)
- Docker (Contenedorización)
- GitHub Actions (CI)
- Jenkins (CD)
# entrega-u2
