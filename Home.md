---
layout: default
title: "🏠 Home"
nav_order: 2
permalink: /home/
---

# 🚀 IS-FUNDAMENTOS: Centro de Objetos de Aprendizaje

Bienvenidos al repositorio central de la línea de **Fundamentos de Ingeniería de Software**. Este espacio funciona como una **Unidad de Aprendizaje (UA)** integral, diseñada para ser autocontenida y autoformativa, apoyando el desarrollo técnico de los estudiantes de **DOPO (Desarrollo Orientado por Objetos)** y **MYSD (Modelos y Servicios de Datos)**.

---

## 🎯 Propósito de la Monitoría
Facilitar la apropiación de conceptos fundamentales de ingeniería mediante recursos digitales reutilizables, enfocados en:
1. **Comprensión conceptual profunda** (El "por qué" antes del "cómo").
2. **Aplicación de buenas prácticas** en el desarrollo por pares.
3. **Dominio de herramientas estándar** de la industria y la academia.

---

## 🧩 Unidades de Aprendizaje Disponibles

### 📦 [Unidad 1: Control de Versiones (CVS)](../Unidad-CVS/)
*Enfoque: Integridad de código y colaboración efectiva.*
* **S1: Teoría:** El Grafo Dirigido Acíclico, vértices (versiones) y arcos.
* **S2: Buenas Prácticas:** Estándares de colaboración por pares.
* **S3: Herramienta:** Implementación técnica con Git y gestión de remotos.
* **Práctica Guiada:** Ejemplos reales para DOPO y MYSD.

### 🧪 [Unidad 2: Pruebas Unitarias (JUnit)](../Unidad-Pruebas/)
*Enfoque: Calidad de software y diseño orientado a objetos.*
* **R1: Conceptos:** Introducción a BDD y anatomía de una prueba de unidad.
* **R2: Buenas Prácticas:** Metodología "Test First" y gestión de bugs.
* **R3: Herramienta:** Uso de JUnit dentro del ecosistema BlueJ.

### 🗄️ [Unidad 3: Gestión de Bases de Datos (MYSD)](../Unidad-SQL/)
*Enfoque: Configuración de entornos y trabajo consciente con SQL.*
* **[Oracle SQL Developer](../Unidad-SQL-Oracle/):** Servidor Granate, Oracle XE local, protocolo de vaciado y troubleshooting.
* **[PostgreSQL en VS Code](../Unidad-SQL-Postgre-VSC/):** SQLTools, configuración Vainilla para MYSD y gestión de scripts con Git.

### 🔬 [Unidad 4: Análisis de Software (DOPO)](../Unidad-Analisis/)
*Enfoque: Evaluación y mejora de la calidad del software.*
* **S1: Teoría:** Análisis estático (SonarLint, PMD) y dinámico (JaCoCo, PIT).
* **S2: Práctica por Ejemplo:** Ciclo completo de análisis sobre `CuentaBancaria`.
* **S3 & S4:** Entornos profesionales — [Eclipse](../Unidad-Analisis-Eclipse/) y [VS Code](../Unidad-Analisis-VSC/).

### 📐 [Unidad 5: Diseño con Astah (MYSD & DOPO)](../Unidad-Diseno/)
*Enfoque: Diseñar antes de construir siguiendo una metodología.*
* **[MYSD](../Unidad-Diseno-MYSD/):** Empresa comercializadora — diseño conceptual, lógico (Modelo Mini) y físico, por áreas de negocio.
* **[DOPO](../Unidad-Diseno-DOPO/):** Batalla N — paquetes, diagramas de clases y de secuencia, por versiones y comportamiento.

### ☕ [Unidad 6: Historia y Ecosistema Java (DOPO)](../Unidad-Java/)
*Enfoque: Conocer el origen de la herramienta y dejarla lista para trabajar.*
* **S1: Historia:** De *Oak* (1991) a las versiones LTS actuales, con datos curiosos de la industria.
* **S2: Ecosistema y Arquitectura:** *Bytecode*, JVM, JDK/JRE/JVM, versiones LTS y distribuciones.
* **S3: Instalación:** JDK 21, `JAVA_HOME`, `PATH` y configuración de BlueJ, Eclipse y VS Code.
* **S4: Práctica Guiada:** Instalación completa y primer programa desde la terminal.

### 🧩 [Unidad 7: Paradigma Orientado a Objetos (DOPO)](../Unidad-POO/)
*Enfoque: Los objetos como núcleo del software moderno, en cualquier lenguaje.*
* **S1: El Paradigma:** Paradigmas de programación, historia de la POO y su papel en la industria.
* **S2: Conceptos y Pilares:** Objeto, clase y mensaje; abstracción, encapsulamiento, herencia y polimorfismo.
* **S3: Relaciones:** Asociación, agregación, composición, dependencia, herencia y realización.
* **S4: Principios:** Cohesión, acoplamiento, GRASP y SOLID.
* **S5: Patrones:** Catálogo GoF, Strategy, Observer y otros patrones esenciales; capas y MVC.
* **S6: Buenas Prácticas:** *Code smells*, refactorización y la POO en Java, Python, C# y TypeScript.

### 💻 [Guía: VS Code Vainilla](../VSCode-Vanila/)
*Referencia transversal para DOPO y MYSD.*
* Extensiones para Java (DOPO) y SQL (MYSD).
* Configuración "Vainilla": programación consciente sin asistencia de IA.
* Archivo `settings.json` listo para copiar y pegar.

---

## 🛠️ Entorno Tecnológico
Para garantizar la modularidad y replicabilidad, trabajamos con:
* **Control de Versiones:** `Git` & `GitHub`
* **Desarrollo OO:** `Java` (JDK 21 LTS) & `BlueJ` → `Eclipse IDE` / `VS Code`
* **Bases de Datos:** `Oracle SQL Developer` & `Oracle XE` · `PostgreSQL` en `VS Code` (SQLTools)
* **Modelado:** Archivos `.asta` (Astah) · UML
* **Diseño:** Principios SOLID y patrones de diseño (GoF)
* **Calidad:** `JUnit` · `SonarLint` · `PMD` · `JaCoCo` · `PIT`

---

## 📊 Metodología Pedagógica
Cada recurso en esta Wiki ha sido validado mediante:
1. **Análisis de Contexto:** Identificación de necesidades de estudiantes de la Escuela.
2. **Diseño Instruccional:** Secuencias didácticas de aprendizaje activo.
3. **Validación:** Retroalimentación de pilotos y revisión por pares docentes.

{: .highlight }
> **¿Eres estudiante nuevo?** Te recomendamos empezar por la **[Unidad 1: CVS](../Unidad-CVS/)** para establecer las bases de colaboración de tu proyecto de curso.