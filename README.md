# Optimización de Performance en Python

## Descripción del proyecto

Este proyecto forma parte del **proceso de formación de la Beca de Ciencia de Datos de Talent Apps**, correspondiente a un **curso intensivo de tres meses**, orientado al desarrollo de competencias técnicas en análisis de datos, procesamiento eficiente de información y buenas prácticas de programación.

En particular, este ejercicio corresponde al contenido del:

**Mes 3 – Herramientas ETL y Proyecto Final**  
**Semana 3 – Proyecto Final: Pipeline Completo**  
**Día 4 de 5 – Optimización y Performance**

El objetivo principal del proyecto es analizar y comprender el impacto de la **optimización de código en Python**, comparando dos implementaciones de una misma función de procesamiento de datos: una versión secuencial (lenta) y una versión optimizada mediante **comprensión de listas**.

A través de la medición de tiempos de ejecución, se evidencia cómo pequeñas mejoras en la estructura del código pueden generar diferencias significativas en términos de **performance**, aspecto clave en contextos reales de procesamiento de datos y construcción de pipelines ETL.

---

## Estructura del proyecto

```

opt_per/
│
├── myenv/                # Entorno virtual de Python
│
├── performance.py        # Script principal con la comparación de performance
│
├── verificacion.md       # Análisis reflexivo y preguntas de verificación
│
└── README.md             # Documentación del proyecto

```

---

## Contenido del proyecto

### `performance.py`

Este archivo contiene:

- Una función **no optimizada**, que procesa los datos de forma secuencial utilizando un ciclo `for`.
- Una función **optimizada**, que realiza el mismo procesamiento utilizando comprensión de listas.
- Un proceso de **medición de tiempos de ejecución** mediante el módulo `time`.
- Una comparación cuantitativa entre ambas implementaciones.

La ejecución del script permitió comprobar de manera práctica la diferencia entre un enfoque lento y uno optimizado, evidenciando mejoras reales en performance.

---

### `verificacion.md`

Este archivo desarrolla una breve reflexión orientada a la toma de decisiones técnicas, abordando:

- Cuándo es recomendable optimizar el rendimiento de un programa.
- Qué **trade-offs** deben considerarse, tales como complejidad del código, legibilidad, mantenibilidad y costo de desarrollo.

---

## Requisitos

- Python 3.x
- Conocimientos básicos de Python
- Familiaridad con conceptos de performance
- Comprensión básica de algoritmos
- Uso de entorno virtual (opcional, pero recomendado)

---

## Aprendizajes clave

- La optimización debe realizarse con base en mediciones y no en suposiciones.
- No todo el código requiere optimización prematura.
- Python ofrece herramientas de alto nivel que permiten mejorar la eficiencia sin perder claridad.
- La performance es un componente fundamental en el diseño de pipelines de datos y soluciones ETL.

---

## Conclusión

Este ejercicio, enmarcado dentro del proceso formativo de la **Beca de Ciencia de Datos de Talent Apps**, permitió comprender de manera práctica la importancia de la **optimización de código en Python**, especialmente en contextos de procesamiento de grandes volúmenes de datos.

La experiencia refuerza la necesidad de equilibrar **eficiencia, claridad y mantenibilidad**, competencias esenciales para el desarrollo profesional en ciencia de datos y en la industria tecnológica.
