---
layout: default
title: "📝 Bitácora de Cambios"
nav_order: 12
permalink: /Changelog/
---

# 📝 Bitácora de Cambios (Changelog)
> **Seguimiento de Actualizaciones del Objeto de Aprendizaje**

Todos los cambios notables en este repositorio de monitoría serán documentados en esta página.

---

## [2.8.0] - 2026-12-11
### ✨ Añadido
- **Tutor de progreso** (tutores adaptativos): cada unidad muestra cuánto lleva el estudiante (por ejemplo, 30 %) con una tarjeta al inicio y un botón **Marcar sección como completada** al final de cada sección. En la pregunta de verificación elige **✅ La resolví** o **🔁 Necesito repasar** (que le lista las secciones pendientes); al llegar al 100 % le sugiere la siguiente unidad de su curso. El avance se ve también en las tarjetas de la página de inicio y en el menú lateral, y se guarda en el navegador (sin cuentas ni servidor).
- **Ejercicio práctico en todas las unidades:** cada pregunta de verificación trae un ejercicio con un ejemplo concreto y su respuesta esperada oculta (*intenta primero*). La Guía VS Code Vainilla estrena su sección de verificación y en Pruebas el antiguo *Reto* pasa a ser la pregunta de verificación. Las respuestas sobre mutantes de la Unidad 4 se comprobaron simulando cada mutante.
- **Diapositivas de verificación** en Control de Versiones (16), Diseño MYSD (17) y Diseño DOPO (22), con la respuesta velada hasta que el estudiante la revela.
- **Notación en inglés en diagramas y código** (la prosa sigue en español): los 35 diagramas UML, los bloques de código Java, SQL, Python, C# y TypeScript y los identificadores en el texto usan nombres en inglés por defecto. El botón **Notación: EN** del encabezado muestra la notación original en español. Las diapositivas tienen el mismo botón en el pie (o la tecla `N`). Los comentarios y los textos entre comillas no se traducen.
- **Proyectos Astah con notación en inglés:** `MYSD-Empresa-Comercializadora-EN.asta` y `DOPO-Batalla-Naval-EN.asta` (incluidas las notas L,P,A de los diagramas de secuencia), junto a las versiones en español.

### 🔧 Modificado
- **Una sola fuente para los diagramas:** la wiki carga los diagramas y el diccionario de notación desde el sitio de las presentaciones, así que ya no guarda copias en `assets/diagramas/`. Un cambio de diagrama se hace una vez (`diagrams/specs.py` en el repositorio de presentaciones) y `tools/sync.py` actualiza diapositivas, wiki y proyectos `.asta`; las notas L,P,A se recrean en su misma posición y, si Astah rechazara alguna, la recrea un agente con el servidor MCP de Astah.

## [2.7.2] - 2026-12-09
### ✨ Añadido
- **Unidad 6: Historia y Ecosistema Java:** video de la práctica guiada ([Historia y Ecosistema Java: instalación del JDK 21 y tu primer programa](https://youtu.be/mgAt8PrO4i0)) enlazado en la wiki y en la diapositiva 18, con su miniatura.

## [2.7.1] - 2026-12-07
### 🔧 Modificado
- **Unidad 4: Análisis de Software** (página principal): nota de que Eclipse y VS Code trabajan con el **JDK 21 (LTS)**, con enlace a la Unidad 6.
- **Unidad 5: Diseño con Astah** (página principal): el entorno tecnológico indica el **JDK 21** para el código Java de DOPO.
- **Recursos:** el enlace a Oracle JDK pide la versión 21 (LTS) y remite a Eclipse Temurin como distribución recomendada.
- **Unidad 7: POO:** el entorno tecnológico, la práctica guiada y la nota de `record` indican el **JDK 21 (LTS)** (wiki y diapositivas 2 y 25); todo el código Java de la unidad se verificó compilando con `--release 21`.
- **Unidad 5: Diseño DOPO:** nota en el diseño detallado y punto de la lista de entrega (wiki y diapositiva de cierre): el código Java de cada ciclo compila con el **JDK 21 (LTS)**, con enlace a la Unidad 6.
- **Diapositiva de cierre de Diseño DOPO:** la lista de entrega incluye los casos de uso con su historia de usuario y las secuencias que arrancan en el jugador con su nota **L,P,A**, igual que en la wiki.
- **Unidad 1: Control de Versiones:** nota en la regla del `.gitignore` y en la diapositiva de buenas prácticas: en DOPO todo el equipo compila con el **JDK 21 (LTS)**, con enlace a la Unidad 6.
- **Unidad 2: Pruebas Unitarias** alineada con el **JDK 21 (LTS)**: nota sobre la versión de Java del curso en BlueJ (*Help → About BlueJ*) con enlace a la Unidad 6, y etiqueta JDK 21 en la diapositiva del entorno.
- **Guía VS Code Vainilla** alineada con el **JDK 21 (LTS)**: requisito del JDK para DOPO, fila *JDK del proyecto* en la configuración, sección con `java.configuration.runtimes` para fijar el JDK 21 y enlace a la Unidad 6.
- **Análisis en VS Code** alineado con la versión del curso: la página y las diapositivas piden el **JDK 21 (LTS)**, con la verificación en *Java: Configure Java Runtime*, `maven.compiler.release` = 21 en el `pom.xml` y enlace a la guía de instalación de la Unidad 6.
- **Análisis en Eclipse** alineado con la versión del curso: la página y las diapositivas piden el **JDK 21 (LTS)** en lugar de JDK 11 o 17, con el paso para fijar *Compiler compliance level: 21* y enlace a la guía de instalación de la Unidad 6.

## [2.7.0] - 2026-12-07
### ✨ Añadido
- **Unidad 7: Paradigma Orientado a Objetos (DOPO)** con su página en la wiki y su presentación interactiva (26 diapositivas), a un nivel de abstracción arquitectónico:
  - **S1 · El paradigma:** paradigmas de programación, historia de la POO (de Simula 67 a hoy) y por qué los objetos son el núcleo del software moderno.
  - **S2 · Conceptos y pilares:** objeto, clase, mensaje y glosario esencial; abstracción, encapsulamiento, herencia y polimorfismo, con un reto para pasar de un `switch` al polimorfismo.
  - **S3 · Relaciones:** las seis relaciones entre clases con su notación UML y su código, y composición sobre herencia (principio de Liskov).
  - **S4 · Principios:** cohesión y acoplamiento, DRY, KISS, YAGNI, Ley de Demeter, GRASP y SOLID con inversión de dependencias.
  - **S5 · Patrones:** el catálogo GoF; Strategy y Observer con diagrama y código; Singleton, Factory Method, Builder, Adapter, Decorator, Composite, Iterator y Template Method; capas y MVC.
  - **S6 · Buenas prácticas:** *code smells* y su refactorización, la misma clase en Java, Python, C# y TypeScript y una práctica guiada.
- Seis diagramas UML nuevos en `assets/diagramas/` (`poo-*.svg`).
- Sección **🧩 Paradigma Orientado a Objetos** en Recursos.

### 🔧 Modificado
- Home, README y menú lateral incluyen la Unidad 7 (la Guía VS Code Vainilla, Recursos y esta bitácora bajan una posición).

## [2.6.0] - 2026-12-07
### ✨ Añadido
- **Unidad 6: Historia y Ecosistema Java (DOPO)** con su página en la wiki y su presentación interactiva (19 diapositivas):
  - **S1 · Historia:** del Green Project y *Oak* (1991) a Java 25 LTS, línea de tiempo de versiones, evolución del mismo código y datos curiosos de la industria.
  - **S2 · Ecosistema y arquitectura:** `javac` → *bytecode* → JVM (JIT y *garbage collector*), JDK/JRE/JVM, versiones LTS y distribuciones.
  - **S3 · Instalación:** guía paso a paso del JDK 21 en Windows, macOS y Linux, `JAVA_HOME` y `PATH`, primer programa y configuración de BlueJ, Eclipse y VS Code, con solución de problemas frecuentes.
- Sección **☕ Historia y Ecosistema Java** en Recursos.

### 🔧 Modificado
- Home, README y menú lateral incluyen la Unidad 6 (la Guía VS Code Vainilla, Recursos y esta bitácora bajan una posición).

## [2.5.0] - 2026-12-06
### ✨ Añadido
- **Diseño MYSD:** diagramas de consultas gerenciales y operativas (con sus historias de usuario), diseño físico de datos, componentes y seguridad.
- **Diseño DOPO:** diagrama de casos de uso con la historia de usuario de cada método y la clase `BatallaNavalException` en el código.
- Sección **📚 Verificación y Recursos Adicionales** en las páginas de la Unidad 5, como en las demás unidades.

### 🔧 Modificado
- **Encabezado uniforme en todas las unidades:** línea de fundamentos, monitoría y nota con los **Resultados de Aprendizaje**. PostgreSQL en VS Code, Análisis en Eclipse y Análisis en VS Code pasan de *prerrequisitos* a resultados de aprendizaje sin perder su información; los dos últimos dejan el prefijo "S3 & S4".
- **Unidad 5:** el caso y el ciclo de vida se redactan como resultados de aprendizaje, y las diapositivas y el proyecto Astah pasan a la sección **🖼️ Material de Apoyo Visual**.
- **Diagramas de la wiki y de las diapositivas alineados con los proyectos Astah** y reorganizados para que las relaciones no se crucen:
  - Secuencias que arrancan en `jugador : Jugador`, con barras de activación, numeración anidada (`1`, `1.1`, `1.1.1`), nota roja **L,P,A** y lanzamiento como `«create»` de la excepción.
  - Dominio, presentación (`PanelTablero`), paquetes y mapa de memoria de DOPO; conceptos por gran concepto, funciones y Modelo Mini (PK en rojo, UK en azul punteado, FK en verde) de MYSD.
- Código Java de DOPO (wiki y diapositivas) con las excepciones que muestran sus diagramas de secuencia.

### 🐛 Corregido
- El botón de modo claro / oscuro queda centrado verticalmente en la barra superior.
- El logo de la Escuela en el pie de página se ve en blanco en modo oscuro.

## [2.4.0] - 2026-12-05
### ✨ Añadido
- **Proyecto Astah DOPO completo** con la notación de los proyectos de referencia del curso:
  - **Casos de uso**: actor `Jugador` y un caso por método, con su historia de usuario (`Como jugador, quiero…, para poder…`) y coloreados por ciclo.
  - **`BatallaNavalException`** con las constantes de error (`FLOTA_VACIA`, `SIN_TABLERO`, `SIN_PORTAAVIONES`, `FUERA_DEL_TABLERO`, `COORDENADAS_INVALIDAS`).
  - **Diagramas de secuencia rehechos**: arrancan en `jugador : Jugador`, numeración anidada (`1`, `1.1`, `1.1.1`), nota roja **L,P,A** (lanza, propaga, atiende) y cada uno colgado de su operación.
### 🔧 Modificado
- Diagramas de clases del dominio y de cada versión reorganizados para que las relaciones no se crucen (un solo cruce, inevitable en este grafo).
- Diagrama de presentación ampliado con `PanelTablero` y los componentes y acciones de `BatallaNavalGUI`.
- Mapa de memoria del Ciclo 1 redistribuido por niveles (tablero → flotas → máquinas → marinos) sin enlaces que atraviesen objetos.
- Paquete `Types` renombrado a `Tipos`.

## [2.3.0] - 2026-12-05
### ✨ Añadido
- **Proyecto Astah MYSD completo** con la estructura y notación de los proyectos de referencia del curso:
  - `0. General`: conceptos sin atributos (color por gran concepto) y **ConsultasGerenciales**, cada una con su historia de usuario (`COMO / QUIERO / PARA PODER / Detalle`).
  - `1. Conceptual`: funciones para todas las tablas y **ConsultasOperativas** con su historia de usuario; estereotipos `«I»`/`«U»`, multiplicidades y atributos derivados en el modelo extendido.
  - `2. Logico`: **Modelo Mini** con la notación `Tabla (columnas)`, PK subrayada en rojo, UK en azul punteado, FK en verde hacia la PK referenciada y `!` en las columnas nulas.
  - `3. Fisico`: diagrama de **Datos** (`TABLE`, `PK`/`FK`/`UNIQUE`/`NULLABLE`/`CHECK`, triggers, vistas e índices), **Componentes** (PC_) y **Seguridad** (PA_ por actor).

## [2.2.1] - 2026-12-05
### 🔧 Modificado
- **Proyectos Astah de la Unidad 5 reorganizados** sin cambiar ningún diagrama:
  - **MYSD:** modelos `0. General` y `1. Ciclo Ventas` (`1. Conceptual`, `2. Logico`, `3. Fisico`) para los diagramas; paquetes `Actores`, `Casos de uso`, `Conceptos`, `Tipos` y `xSQL` (`Paquetes`, `Tablas`, `Tipos`) para los elementos.
  - **DOPO:** `Package Diagram` en la raíz; `presentation` y `domain` con su diagrama de clases; los diagramas de secuencia en `domain`, nombrados `Clase.metodo`; versiones anteriores en `versiones` (v1 con el mapa de memoria) y clases de Java en `Types`.
- Esquema Astah de las páginas MYSD y DOPO actualizado a la nueva organización.

## [2.2.0] - 2026-12-01
### ✨ Añadido
- **Unidad 5: proyectos Astah de referencia** (`assets/astah/`): `MYSD-Empresa-Comercializadora.asta` (6 diagramas) y `DOPO-Batalla-Naval.asta` (17 diagramas), enlazados desde la página de la unidad y desde cada sub-unidad.

## [2.1.0] - 2026-10-30
### ✨ Añadido
- **Unidad 5: Diseño con Astah** con página principal y dos sub-unidades independientes con el mismo propósito:
  - **MYSD · Empresa comercializadora:** diseño conceptual (general y extendido), lógico (Modelo Mini, 9 tablas) y físico (datos, componentes `PC_` y actores `PA_`), con el script SQL de tablas y claves y las consultas operativa y gerencial.
  - **DOPO · Batalla N:** diagrama de paquetes, clases de presentación y dominio en cuatro versiones, mapa de memoria y un diagrama de secuencia con su código Java para cada método de `Flota`.
- **Presentaciones interactivas** de la unidad (17 y 22 diapositivas) con pausas de aprendizaje activo: *Reproduce en Astah* y *Resuelve y contrasta* (soluciones veladas).
- Diagramas UML en `assets/diagramas/`, listos para reproducir en Astah.

## [2.0.0] - 2026-10-29
### ✨ Añadido
- **Identidad visual institucional**: logo oficial de la Escuela Colombiana de Ingeniería Julio Garavito en la wiki, en la portada de cada presentación y como emblema en todas las diapositivas.
- **Modo claro y modo oscuro** en la wiki con botón de cambio; respeta la preferencia del sistema y recuerda la elección del estudiante.
- **Página de inicio renovada** con portada y tarjetas de acceso directo a las cuatro unidades.
- **Sistema de diseño de las presentaciones** (`design-system/` en el repositorio de diapositivas): tipografía unificada (Inter + JetBrains Mono), animaciones de entrada, esfera 3D en las portadas, vista general de diapositivas (`G`), modo inmersivo y navegación táctil.
- **Nota sobre mutantes equivalentes** en la Unidad 4 (PIT).

### 🔧 Modificado
- Rediseño visual completo de las 75 diapositivas de las seis presentaciones, conservando su contenido.
- Tema de la wiki: tipografía, tablas, bloques de código, callouts y navegación lateral rediseñados.
- La sección de navegación de la Unidad 3 se llama ahora **"Unidad 3: Bases de Datos"** (antes "Oracle SQL"), ya que agrupa Oracle y PostgreSQL.

### 🐛 Corregido
- **Unidad 4 (PIT):** el mutante de ejemplo `monto > 0 → monto >= 0` en `consignar` es equivalente (ninguna prueba puede matarlo). Se reemplazó por `monto <= saldo → monto < saldo` en `retirar`, que sí se elimina con `shouldDejarSaldoEnCeroWhenRetirarTodoElSaldo()`.
- **PostgreSQL en VS Code:** el atajo de SQLTools para ejecutar la consulta seleccionada es `Ctrl+E Ctrl+E` (`Cmd+E Cmd+E` en macOS), no `Ctrl+Shift+E`.
- **Pregunta de verificación de PIT (Eclipse):** el mutante del reto ahora corresponde al código del ejemplo: `monto <= saldo → monto < saldo` en `retirar()`.
- **JaCoCo en VS Code:** el reporte `jacoco.xml` lo genera Maven (`mvn test` con el plugin `jacoco-maven-plugin`), no el panel de Testing; se agregó la configuración del plugin.
- **Presentaciones:** aserciones JUnit (`assertEquals` en lugar de `assert(...)`), correo de contacto unificado a `fis@escuelaing.edu.co` y acceso a granate sin VPN consistente en la presentación de Oracle.

## [1.3.0] - 2026-06-18
### ✨ Añadido
- **Unidad 4: Análisis de Software** con página principal, sub-unidad Eclipse (SonarLint, PMD, EclEmma, Pitclipse) y sub-unidad VS Code (enfocada en DOPO).
- **Guía: VS Code Vainilla** — página transversal con extensiones, configuración consciente sin IA y `settings.json` para DOPO y MYSD.
- **Unidad 3** reestructurada en dos sub-unidades: Oracle SQL Developer (Granate + XE + videos) y PostgreSQL en VS Code (SQLTools + flujo Vainilla).
- **Recursos**: secciones de análisis de software y PostgreSQL con referencias completas.

### 🔧 Modificado
- **Home y README**: índice actualizado con Unidad 4, Guía VS Code Vainilla y nueva estructura de Unidad 3.
- `nav_order` reordenado para acomodar las nuevas páginas.

## [1.2.0] - 2026-03-14
### ✨ Añadido
- **Unidad 3: Oracle SQL**: Guía completa de conexión remota (Granate) y local (XE).
- **Soporte para VS Code**: Inclusión de la extensión oficial de Oracle SQL Developer como alternativa ligera.
- **Recursos de MYSD**: Actualización de la biblioteca con enlaces a VPN institucional y descargas de Oracle.
- **Integración de diapositivas**: Interacción de páginas web **Canva** en las Unidades 1 (CVS) y 2 (Pruebas).

## [1.1.0] - 2026-03-08
### ✨ Añadido
- Nueva **Unidad 2: Pruebas Unitarias** con enfoque en TDD y BDD.
- Video tutorial práctico: "Pruebas Unitarias con JUnit en BlueJ (Caso Cuenta Bancaria)".
- Página de **Recursos** con bibliografía técnica actualizada.
- Footers institucionales con el logo de la Escuela en todas las páginas.

## [1.0.0] - 2026-02-26
### ✨ Añadido
- Lanzamiento inicial de la Wiki.
- **Unidad 1: Control de Versiones** basada en la teoría de Grafos Dirigidos Acíclicos.
- Videos prácticos de Git para los entornos de **DOPO** (Java) y **MYSD** (SQL).
- Configuración del `.gitignore` estándar para la línea de fundamentos.

---

### 💡 Nota para el Monitor
*Para mantener esta página, usa el formato [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Ayuda a los profesores a ver tu progreso constante en el material.*
