# Mapa de Procesos y Modelo de Ciclo de Vida

> Generado con el workflow de flujo único. La definición formal del
> modelo de ciclo de vida (justificación, orden, relación entre
> procesos) se documenta en la wiki, página `04c-Modelo-Ciclo-Vida`,
> no en este archivo.

## Etapa 0: Base común

### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
- **Alcance en la etapa:** Base general del producto y distribución de funcionalidades entre los tres incrementos.
- **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
- **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
- **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
- **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
- **Alcance en la etapa:** Estructura modular inicial y decisiones técnicas necesarias para iniciar (incluye condición de pasarela en sandbox).
- **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
- **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
- **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
- **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

## Etapa 1: Incremento 1 — Acceso y catálogo

### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
- **Alcance del incremento:** Detalle y revisión de requisitos para MOD-01 Registro y acceso (incluye autenticación externa RI-05), MOD-02 Catálogo e inscripción (cursos gratuitos) y gestión administrativa de cursos (RF-18).
- **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
- **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
- **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
- **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
- **Alcance del incremento:** Diseño detallado de vistas, flujos, estructuras de datos e interfaces para registro/acceso, catálogo e inscripción gratuita.
- **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
- **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
- **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
- **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

### Proceso: P-05 Implementación e integración (ISO 6.4.7 / 6.4.8)
- **Alcance del incremento:** Construcción e integración de MOD-01, MOD-02 y RF-18 con base de datos y autenticación externa.
- **Entradas previstas:** Diseño, requisitos del incremento, especificaciones de interfaz y recursos de desarrollo.
- **Actividades previstas:** Codificar componentes, realizar pruebas unitarias e integrar la aplicación, la base de datos y los servicios externos.
- **Salidas previstas:** Componentes implementados, incrementos integrados y resultados de pruebas unitarias e integración.
- **Recursos previstos:** Desarrolladores, entornos de desarrollo y pruebas, repositorio y servicios externos.

### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
- **Alcance del incremento:** Verificación de requisitos y validación con usuarios piloto de acceso, catálogo e inscripción gratuita.
- **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
- **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
- **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
- **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

## Etapa 2: Incremento 2 — Experiencia de aprendizaje

### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
- **Alcance del incremento:** Detalle y revisión de requisitos (incorporando ajustes del Incremento 1) para MOD-03 Contenidos y actividades, MOD-04 Interacción y retroalimentación y MOD-05 Evaluaciones y progreso.
- **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
- **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
- **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
- **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
- **Alcance del incremento:** Diseño detallado de contenidos multimedia, actividades, interacción, evaluaciones y seguimiento de progreso.
- **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
- **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
- **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
- **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

### Proceso: P-05 Implementación e integración (ISO 6.4.7 / 6.4.8)
- **Alcance del incremento:** Construcción e integración de MOD-03, MOD-04 y MOD-05 sobre la base del Incremento 1 y servicios multimedia.
- **Entradas previstas:** Diseño, requisitos del incremento, especificaciones de interfaz y recursos de desarrollo.
- **Actividades previstas:** Codificar componentes, realizar pruebas unitarias e integrar la aplicación, la base de datos y los servicios externos.
- **Salidas previstas:** Componentes implementados, incrementos integrados y resultados de pruebas unitarias e integración.
- **Recursos previstos:** Desarrolladores, entornos de desarrollo y pruebas, repositorio y servicios externos.

### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
- **Alcance del incremento:** Verificación acumulada y validación con usuarios piloto de la experiencia de aprendizaje y evaluación.
- **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
- **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
- **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
- **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

## Etapa 3: Incremento 3 — Certificación, administración y pagos

### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
- **Alcance del incremento:** Detalle y revisión de requisitos (incorporando ajustes del Incremento 2) para MOD-06 Certificación, MOD-07 Administración e informes (incluida la encuesta RF-33) y MOD-08 Compras y pagos.
- **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
- **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
- **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
- **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
- **Alcance del incremento:** Diseño detallado de certificación, administración e informes, flujo de compras y contratos de integración con la pasarela de pagos.
- **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
- **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
- **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
- **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

### Proceso: P-05 Implementación e integración (ISO 6.4.7 / 6.4.8)
- **Alcance del incremento:** Construcción e integración de MOD-06, MOD-07 y MOD-08, completando la integración con la pasarela de pagos externa.
- **Entradas previstas:** Diseño, requisitos del incremento, especificaciones de interfaz y recursos de desarrollo.
- **Actividades previstas:** Codificar componentes, realizar pruebas unitarias e integrar la aplicación, la base de datos y los servicios externos.
- **Salidas previstas:** Componentes implementados, incrementos integrados y resultados de pruebas unitarias e integración.
- **Recursos previstos:** Desarrolladores, entornos de desarrollo y pruebas, repositorio y servicios externos.

### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
- **Alcance del incremento:** Verificación, auditoría de seguridad de pagos (RNF-15) y validación con usuarios piloto de certificación, administración y compras.
- **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
- **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
- **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
- **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

## Etapa 4: Estabilización, lanzamiento y operación

### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
- **Alcance en la etapa:** Verificación y validación integral del producto completo antes de la transición a producción.
- **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
- **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
- **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
- **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

### Proceso: P-07 Transición, operación y mantenimiento (ISO 6.4.10 / 6.4.12 / 6.4.13)
- **Alcance en la etapa:** Despliegue en producción, carga de los cinco cursos iniciales, comprobaciones de puesta en servicio y operación asistida hasta el cierre del proyecto.
- **Entradas previstas:** Versión validada, cinco cursos iniciales, infraestructura prevista y requisitos operativos.
- **Actividades previstas:** Preparar y desplegar la beta; comprobar su disponibilidad inicial; atender reportes de funcionamiento y realizar las correcciones correspondientes durante el periodo contemplado.
- **Salidas previstas:** Beta puesta en servicio, registros de operación y actualizaciones verificadas.
- **Recursos previstos:** Equipo técnico, infraestructura, herramientas de soporte y documentación de despliegue.

