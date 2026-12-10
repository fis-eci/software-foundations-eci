---
layout: default
title: "Unidad 6: Historia y Ecosistema Java"
nav_order: 8
permalink: /Unidad-Java/
---

# ☕ Unidad 6: Historia y Ecosistema Java
> **Línea de Fundamentos de Ingeniería de Software** | *IS-FUNDAMENTOS*
> Monitoría de **DOPO (Desarrollo Orientado por Objetos)** 🎓

{: .note }
> **Resultados de Aprendizaje:** Al finalizar esta unidad, (1) **explicas los orígenes y la evolución de Java** —de *Oak* en 1991 a las versiones LTS actuales— y reconoces su impacto en la industria; (2) **describes la arquitectura de la plataforma** (código fuente → *bytecode* → JVM) y diferencias **JDK, JRE y JVM**, las versiones **LTS** y las distribuciones del ecosistema; y (3) **descargas, instalas y configuras** de forma rigurosa un JDK en tu sistema operativo (`JAVA_HOME` y `PATH`) y lo verificas compilando y ejecutando tu primer programa desde la terminal, BlueJ, Eclipse y VS Code.

---

## 🎯 Contexto

| Aspecto | Descripción |
| :--- | :--- |
| **Perfil** | Estudiantes de DOPO que empiezan a programar en Java y necesitan entender **de dónde viene** la herramienta que usarán todo el semestre y **cómo dejarla lista** en su computador. |
| **Entorno pedagógico** | Narrativa histórica + guía técnica paso a paso, con pausas de aprendizaje activo. |
| **Entorno tecnológico** | **JDK 21 (LTS)** · terminal (CMD, PowerShell o Bash) · BlueJ · Eclipse IDE · VS Code. |

## 🧭 Secuencia

1. **S1 · Historia** — de *Oak* a Java: orígenes, línea de tiempo y datos curiosos de la industria.
2. **S2 · Ecosistema y arquitectura** — JVM, *bytecode*, JDK/JRE/JVM, LTS y distribuciones.
3. **S3 · Instalación y configuración** — descarga, `JAVA_HOME`, `PATH`, verificación e IDEs del curso.
4. **S4 · Práctica guiada** — video con la instalación completa y tu primer programa.

{: .highlight }
> **Aprendizaje activo:** en las diapositivas encontrarás pausas 🟢 **Reproduce** (haz el paso en tu computador) y 🟡 **Resuelve y contrasta** (respóndelo primero; la solución aparece velada hasta que hagas clic).

---

## 📜 S1: Historia — De *Oak* a Java

### 🌱 Los orígenes (1991–1995)

En **junio de 1991**, en **Sun Microsystems**, un pequeño equipo liderado por **James Gosling** —con **Mike Sheridan** y **Patrick Naughton**— inició el **Green Project**. El objetivo no era la web: querían un lenguaje para **dispositivos electrónicos de consumo** (decodificadores, televisión interactiva) que funcionara en *hardware* muy distinto sin reescribir el programa.

* 🌳 **Oak:** el lenguaje se llamó primero *Oak*, por un roble que Gosling veía desde su oficina.
* 📱 **\*7 (Star Seven):** en 1992 el equipo mostró un control portátil con pantalla táctil; su asistente animado era **Duke**, que hoy es la mascota de Java.
* ☕ **Java:** el nombre *Oak* ya estaba registrado por otra empresa (Oak Technology), así que se eligió **Java**, por el café de la isla indonesia del mismo nombre.
* 🌐 **El giro hacia Internet:** la televisión interactiva no despegó, pero la web sí. El **23 de mayo de 1995**, Sun presentó Java en *SunWorld* y **Netscape** anunció su soporte en el navegador: los **applets** llevaron programas interactivos a las páginas web.

{: .important }
> **"Write Once, Run Anywhere" (WORA):** la promesa de Java desde el primer día. Compilas una vez a *bytecode* y ese mismo archivo `.class` se ejecuta en cualquier sistema operativo que tenga una **JVM**.

### 🗓️ Línea de tiempo de las versiones

| Año | Versión | Hito principal |
| :--- | :--- | :--- |
| 1996 | **JDK 1.0** (23 de enero) | Primera versión pública: applets, AWT, hilos y la promesa WORA. |
| 1997 | **JDK 1.1** | Clases internas, JDBC (bases de datos), RMI y reflexión. |
| 1998 | **J2SE 1.2** *"Playground"* | Swing, **Collections Framework** y compilador JIT. Nace la marca "Java 2" (J2SE, J2EE, J2ME). |
| 2000 | **J2SE 1.3** *"Kestrel"* | La JVM **HotSpot** pasa a ser la predeterminada. |
| 2002 | **J2SE 1.4** *"Merlin"* | `assert`, expresiones regulares, NIO y *logging*; primera versión definida en el **Java Community Process (JCP)**. |
| 2004 | **J2SE 5.0** *"Tiger"* | **Genéricos**, anotaciones, `enum`, *autoboxing*, *varargs* y el `for` mejorado. |
| 2006 | **Java SE 6** *"Mustang"* | Mejoras de rendimiento y *scripting*. En noviembre, Sun anuncia que Java será **software libre**: nace **OpenJDK** (GPLv2 con *Classpath Exception*). |
| 2010 | — | **Oracle** completa la compra de Sun Microsystems (27 de enero). |
| 2011 | **Java SE 7** | `try`-with-resources, operador diamante `<>`, `switch` con `String` y *multi-catch*. |
| 2014 | **Java SE 8** (LTS) | **Lambdas**, **Streams**, la API de fechas `java.time` y métodos `default` en interfaces. |
| 2017 | **Java SE 9** | Sistema de módulos (*Project Jigsaw*) y la consola interactiva **JShell**. |
| 2018 | **Java 10** · **Java 11** (LTS) | Desde Java 10 hay **una versión cada seis meses** (marzo y septiembre) y aparece `var`. Java 11 ejecuta un archivo `.java` directamente (`java Hola.java`) e incluye un cliente HTTP estándar. |
| 2021 | **Java 17** (LTS) | Clases selladas (`sealed`), con *records*, *text blocks*, expresiones `switch` y *pattern matching* para `instanceof` ya estables. Desde aquí, **una LTS cada dos años**. |
| 2023 | **Java 21** (LTS) | **Hilos virtuales**, *pattern matching* para `switch`, *record patterns* y colecciones secuenciadas. |
| 2025 | **Java 25** (LTS) | Archivos fuente compactos y métodos `main` de instancia, importación de módulos y cuerpos de constructor flexibles. |
| 2026 | **Java 26** · **Java 27** | La cadencia semestral continúa; Java 26 elimina por completo la antigua API de *applets*. La siguiente LTS será **Java 29** (septiembre de 2027). |

{: .note }
> **¿Qué es una versión LTS (*Long-Term Support*)?** Es una versión que recibe actualizaciones de seguridad y correcciones durante **varios años**. Las versiones intermedias solo reciben soporte hasta que sale la siguiente (seis meses). Para un curso o un proyecto real se elige una **LTS**: por eso en DOPO usamos **Java 21**.

### 🧬 Treinta años de evolución en el mismo código

El mismo problema —sumar los precios de una lista de productos— escrito con tres generaciones de Java:

```java
// Java 1.4 (2002): sin genéricos, se necesita un cast
List productos = new ArrayList();
double total = 0;
for (Iterator it = productos.iterator(); it.hasNext(); ) {
    Producto p = (Producto) it.next();
    total += p.getPrecio();
}

// Java 5 (2004): genéricos y for mejorado
List<Producto> productos = new ArrayList<Producto>();
double total = 0;
for (Producto p : productos) {
    total += p.getPrecio();
}

// Java 8 (2014): lambdas y Streams
double total = productos.stream()
                        .mapToDouble(Producto::getPrecio)
                        .sum();
```

Y en **Java 25**, el primer programa ya no necesita ni siquiera declarar una clase:

```java
// Hola.java · Java 25: archivo fuente compacto
void main() {
    IO.println("¡Hola, DOPO!");
}
```

{: .important }
> En DOPO **seguimos escribiendo la forma clásica** (`public class` con `public static void main(String[] args)`), porque el curso trabaja con clases y objetos desde el primer día. La forma compacta es útil para pruebas rápidas.

### 💡 Datos curiosos de la industria

* ☕ **`0xCAFEBABE`:** todo archivo `.class` empieza con estos cuatro bytes, el "número mágico" con el que la JVM reconoce el *bytecode*. Un guiño al café que le dio nombre al lenguaje.
* 📟 **"3 Billion Devices Run Java":** la frase del instalador de Java se volvió un meme en Internet, pero refleja algo real: Java está en servidores, bancos, tarjetas inteligentes y sistemas embebidos.
* 🦆 **Duke:** la mascota nació en el prototipo \*7 de 1992 y en 2006 se liberó con licencia abierta (BSD), igual que el lenguaje.
* ⛏️ **Minecraft:** la edición original del juego (*Java Edition*, 2009) está escrita en Java, y su enorme comunidad de *mods* también.
* 🤖 **Android:** durante años fue el lenguaje principal de las apps Android (el código se convierte a otro formato, DEX, y se ejecuta en ART, no en la JVM). Desde 2019 Google recomienda primero **Kotlin**, otro lenguaje que nació en el ecosistema Java.
* ⚖️ **Oracle vs. Google:** Oracle demandó a Google en 2010 por usar la API de Java en Android. En **2021** la Corte Suprema de Estados Unidos falló que ese uso fue *fair use* (uso legítimo), una decisión clave para toda la industria del software.
* 🛡️ **Log4Shell (2021):** una vulnerabilidad crítica en **Log4j**, una librería de registro (*logging*) de Java usada por millones de aplicaciones, mostró lo importante que es mantener actualizadas las dependencias.

---

## 🏗️ S2: Ecosistema y Arquitectura

### ⚙️ ¿Cómo se ejecuta un programa Java?

Java es **compilado e interpretado** a la vez: el compilador `javac` traduce tu código a *bytecode*, y la **JVM** lo ejecuta en cada sistema operativo.

```text
 Hola.java ──javac──▶ Hola.class ──java──▶  JVM  ──▶  Windows · macOS · Linux
 (código fuente)      (bytecode)            ├─ Class Loader: carga las clases
                                            ├─ Verificador: revisa que el bytecode sea seguro
                                            ├─ Intérprete + compilador JIT (HotSpot)
                                            └─ Garbage Collector: libera la memoria sin uso
```

| Componente | ¿Qué hace? | ¿Por qué importa? |
| :--- | :--- | :--- |
| **`javac`** | Compila `.java` → `.class` (*bytecode*). | Detecta errores de tipos y sintaxis **antes** de ejecutar. |
| **Bytecode** | Instrucciones para una máquina virtual, no para un procesador real. | Es lo que hace posible *Write Once, Run Anywhere*. |
| **JVM** | Carga, verifica y ejecuta el *bytecode*. | Aísla tu programa del sistema operativo. |
| **JIT (HotSpot)** | Compila a código nativo las partes que más se ejecutan. | Por eso Java es rápido aunque use una máquina virtual. |
| **Garbage Collector** | Libera los objetos que ya no tienen referencias. | No hay `free()` manual: menos errores de memoria. |

### 📦 JDK, JRE y JVM

| | Contiene | ¿Quién lo necesita? |
| :--- | :--- | :--- |
| **JVM** (*Java Virtual Machine*) | La máquina virtual que ejecuta el *bytecode*. | Todo programa Java en ejecución. |
| **JRE** (*Java Runtime Environment*) | JVM + bibliotecas estándar. | Quien solo **ejecuta** programas. |
| **JDK** (*Java Development Kit*) | JRE + herramientas: `javac`, `java`, `javadoc`, `jar`, `jshell`, `javap`… | Quien **desarrolla**: **tú, en DOPO**. |

{: .warning }
> Para programar **siempre instala un JDK**, no un JRE (Oracle dejó de publicar un JRE independiente desde Java 11). Si solo tienes un JRE, `java` funciona pero `javac` no existe.

### 🌍 El ecosistema

* **Distribuciones del JDK** (todas construidas a partir de **OpenJDK**): **Eclipse Temurin** (Adoptium), **Oracle JDK**, **Amazon Corretto**, **Microsoft Build of OpenJDK**, **Azul Zulu** y **GraalVM**.
* **Entornos de desarrollo:** **BlueJ** (enseñanza), **Eclipse IDE**, **VS Code** con *Extension Pack for Java*, **IntelliJ IDEA** y **NetBeans**.
* **Construcción y dependencias:** **Maven** y **Gradle**.
* **Pruebas y calidad:** **JUnit**, JaCoCo, PIT, PMD (las herramientas de las [Unidades 2](../Unidad-Pruebas/) y [4](../Unidad-Analisis/)).
* **Frameworks empresariales:** **Spring** y **Jakarta EE** (antes Java EE / J2EE).
* **Otros lenguajes sobre la JVM:** **Kotlin**, **Scala**, **Groovy** y **Clojure** reutilizan la misma máquina virtual y las mismas bibliotecas.

---

## ⚙️ S3: Guía de Instalación y Configuración

{: .important }
> **Versión del curso:** instala **JDK 21 (LTS)**. Es compatible con BlueJ, Eclipse IDE y VS Code, y los proyectos escritos para versiones anteriores (8, 11, 17) compilan y se ejecutan sin cambios. Recomendamos **Eclipse Temurin**: es gratuito, de código abierto y está disponible para Windows, macOS y Linux.

### Paso 0: ¿Ya tienes Java?

Abre una terminal (Windows: **CMD** o **PowerShell**; macOS/Linux: **Terminal**) y escribe:

```bash
java -version
javac -version
```

* Si **ambos** muestran `21` (por ejemplo `openjdk version "21.0.x"` y `javac 21.0.x`), ya estás listo: salta al **Paso 4**.
* Si aparece un error como `'java' no se reconoce como un comando interno o externo`, o una versión distinta, continúa con el Paso 1.

### Paso 1: Descargar el JDK

1. Entra a [adoptium.net](https://adoptium.net/temurin/releases/?version=21).
2. Selecciona tu **sistema operativo**, la **arquitectura** (`x64` en la mayoría de equipos con Windows y Linux; `aarch64` en Mac con chip Apple M1/M2/M3/M4), el tipo **JDK** y la versión **21 - LTS**.
3. Descarga el **instalador** (`.msi` en Windows, `.pkg` en macOS).

### Paso 2: Instalar

#### 🪟 Windows

1. Ejecuta el archivo `.msi` y acepta la licencia.
2. En **Custom Setup**, revisa las opciones: **Add to PATH** ya viene activa; en **Set JAVA_HOME variable** haz clic y elige **"Will be installed on local hard drive"**.
3. Termina la instalación. El JDK queda en `C:\Program Files\Eclipse Adoptium\jdk-21.x.x-hotspot\`.
4. **Cierra y vuelve a abrir** la terminal para que lea las nuevas variables.

#### 🍎 macOS

1. Abre el `.pkg` y sigue el asistente. El JDK queda en `/Library/Java/JavaVirtualMachines/`.
2. *(Alternativa con Homebrew)*: `brew install --cask temurin@21`
3. Configura `JAVA_HOME` agregando esta línea a `~/.zshrc` y abre una terminal nueva:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

#### 🐧 Linux (Ubuntu / Debian)

```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

Luego agrega a `~/.bashrc` (ajusta `amd64` por `arm64` si tu equipo es ARM):

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
```

### Paso 3: Configurar `JAVA_HOME` y `PATH` manualmente (Windows)

Hazlo solo si en el Paso 2 no activaste las opciones del instalador, o si instalaste otra distribución:

1. Presiona `Win`, escribe **"variables de entorno"** y abre **Editar las variables de entorno del sistema → Variables de entorno…**
2. En **Variables del sistema**, crea **`JAVA_HOME`** con la carpeta del JDK, por ejemplo `C:\Program Files\Eclipse Adoptium\jdk-21.0.x-hotspot` (**sin** `\bin` al final).
3. Edita **`Path`**, agrega **`%JAVA_HOME%\bin`** y súbelo **al inicio** de la lista con **Mover hacia arriba**.
4. Acepta todas las ventanas y abre una terminal **nueva**.

| Variable | Apunta a | Para qué sirve |
| :--- | :--- | :--- |
| `JAVA_HOME` | La carpeta raíz del JDK. | IDEs y herramientas (Maven, Gradle) encuentran el JDK. |
| `PATH` | `%JAVA_HOME%\bin` | La terminal encuentra `java`, `javac` y `jshell` desde cualquier carpeta. |

### Paso 4: Verificar la instalación

```bash
java -version
javac -version
```

```bash
# Windows (CMD)
echo %JAVA_HOME%
where java

# Windows (PowerShell)
$env:JAVA_HOME

# macOS / Linux
echo $JAVA_HOME
which java
```

{: .highlight }
> ✅ **Instalación correcta:** `java` y `javac` muestran la **misma versión (21)** y `JAVA_HOME` apunta a la carpeta del JDK.

### Paso 5: Tu primer programa desde la terminal

Crea una carpeta de trabajo y dentro el archivo **`Hola.java`** (el nombre del archivo debe ser **igual** al de la clase pública):

```java
public class Hola {
    public static void main(String[] args) {
        System.out.println("¡Hola, DOPO! Java " + System.getProperty("java.version"));
    }
}
```

```bash
javac Hola.java      # compila: crea Hola.class (bytecode)
java Hola            # ejecuta la clase (sin la extensión .class)
javap -c Hola        # (opcional) muestra el bytecode que ejecuta la JVM
```

**Salida esperada:** `¡Hola, DOPO! Java 21.0.x`

{: .note }
> **Atajo de Java 11+:** `java Hola.java` compila en memoria y ejecuta en un solo paso, sin crear `Hola.class`. Es práctico para programas de un solo archivo; para proyectos con varias clases usa `javac` o tu IDE.

{: .note }
> **Bonus — JShell:** escribe `jshell` en la terminal para probar expresiones de Java sin crear archivos (por ejemplo `2 + 3 * 4` o `"DOPO".length()`). Sal con `/exit`.

### Paso 6: Configurar los IDEs del curso

| IDE | Configuración |
| :--- | :--- |
| **BlueJ** | Los instaladores de BlueJ para Windows y macOS **incluyen su propio JDK**, así que funciona desde el primer momento. Verifica la versión en **Help → About BlueJ**. |
| **Eclipse IDE** | `Window → Preferences → Java → Installed JREs → Add… → Standard VM` y selecciona la carpeta de `JAVA_HOME`; márcalo como predeterminado. Luego, en `Java → Compiler`, elige **Compiler compliance level: 21**. |
| **VS Code** | Instala el **Extension Pack for Java** (ver la [Guía VS Code Vainilla](../VSCode-Vanila/)). Usa el comando **Java: Configure Java Runtime** para confirmar el JDK 21; si no aparece, define `"java.jdt.ls.java.home"` con la ruta de `JAVA_HOME` en `settings.json`. |

---

## 🩺 Solución de Problemas Frecuentes

| Síntoma | Causa | Solución |
| :--- | :--- | :--- |
| `'java' no se reconoce como un comando interno o externo` | El `PATH` no incluye la carpeta `bin` del JDK. | Agrega `%JAVA_HOME%\bin` al `Path` (Paso 3) y abre una terminal **nueva**. |
| `java -version` y `javac -version` muestran versiones distintas | Hay otro Java antes en el `PATH` (por ejemplo un JRE 8 antiguo en `C:\ProgramData\Oracle\Java\javapath`). | Sube `%JAVA_HOME%\bin` al **inicio** del `Path` o desinstala el Java antiguo. |
| `error: class Hola is public, should be declared in a file named Hola.java` | El archivo no se llama igual que la clase pública. | Renombra el archivo (las mayúsculas cuentan: `Hola.java` ≠ `hola.java`). |
| `Error: Could not find or load main class Hola.class` | Se ejecutó con la extensión `.class`, o desde otra carpeta. | Ejecuta `java Hola` (sin extensión) en la carpeta donde está `Hola.class`. |
| `UnsupportedClassVersionError: ... class file version 65.0 ... only recognizes class file versions up to 61.0` | Compilaste con Java 21 (versión de clase 65) y ejecutas con Java 17 (61). | Ejecuta con un JDK **igual o más nuevo** que el que compiló; revisa `JAVA_HOME` y el JDK configurado en el IDE. |

{: .note }
> **Versiones de archivo `.class`:** Java 8 = **52**, Java 11 = **55**, Java 17 = **61**, Java 21 = **65**, Java 25 = **69**. Con este número sabes qué JDK compiló un archivo: una clase compilada para Java 21 empieza con los bytes `CA FE BA BE 00 00 00 41` (el número mágico y luego la versión; `0x41` = 65).

---

## 🖼️ Material de Apoyo Visual

{: .highlight }
> 🚀 **Diapositivas de la Unidad:** [Presentación Interactiva - Historia y Ecosistema Java](https://fis-eci.github.io/software-foundations-eci-slides/HistoriaJava-presentation.html#1)

---

## 🎥 Práctica Guiada: Instalación del JDK y tu Primer Programa

¿Cómo dejar Java listo en tu computador desde cero? En este tutorial instalamos el JDK 21, configuramos las variables de entorno y comprobamos que todo funciona desde la terminal y desde los IDEs del curso.

* **Herramientas:** Eclipse Temurin (JDK 21), terminal, BlueJ, Eclipse IDE y VS Code.
* **Conceptos aplicados:** JDK vs. JRE, `JAVA_HOME`, `PATH`, compilación con `javac` y ejecución en la JVM.

📺 **Ver el Video:** [Historia y Ecosistema Java: instalación del JDK 21 y tu primer programa (DOPO)](https://youtu.be/mgAt8PrO4i0)

### ⏳ Contenido del Video
* Verificar si ya hay Java instalado (`java -version`, `javac -version`).
* **Paso 1:** Descargar Eclipse Temurin 21 (LTS) desde adoptium.net.
* **Paso 2:** Instalar con las opciones *Add to PATH* y *Set JAVA_HOME variable*.
* **Paso 3:** Revisar `JAVA_HOME` y `Path` en las variables de entorno.
* **Paso 4:** Compilar y ejecutar `Hola.java` con `javac` y `java`; ver el *bytecode* con `javap -c`.
* **Paso 5:** Confirmar el JDK en BlueJ, Eclipse IDE y VS Code.
* Errores frecuentes y cómo resolverlos.

---

## 📚 Verificación y Recursos Adicionales

{: .warning }
> **Pregunta de Verificación:** Un compañero compila `Hola.java` con JDK 21 y te envía `Hola.class`. Tú lo ejecutas con Java 17 y obtienes `UnsupportedClassVersionError`. Explica qué parte de la arquitectura de Java detecta el problema, por qué *Write Once, Run Anywhere* no se cumple en este caso y qué comandos usarías para diagnosticarlo y resolverlo.

**Ejercicio práctico:** Reproduce el error: compila `Hola.java` para Java 21, revisa la versión de la clase y vuelve a compilar para que funcione en Java 17.

<details markdown="1">
<summary>Ver la respuesta esperada (intenta primero)</summary>

La JVM de Java 17 lee el número de versión del archivo `.class` al **cargar** la clase (*class loader*) y rechaza versiones mayores a 61. WORA se cumple para el *bytecode* de una versión igual o menor a la de la JVM, no para una más nueva.

```bash
javac --release 21 Hola.java
javap -v Hola.class | findstr major    # Windows (macOS/Linux: grep major)  → major version: 65
java -version                          # muestra la JVM que estás usando
javac --release 17 Hola.java           # compila para Java 17 → major version: 61
```

La solución correcta en el curso es que todos usen el **JDK 21**; compilar con `--release 17` solo sirve si el código no usa nada posterior a Java 17.

</details>


**Recursos de referencia:**
* ☕ [Eclipse Temurin — descargas (Adoptium)](https://adoptium.net/temurin/releases/)
* 💻 [Oracle JDK — descargas](https://www.oracle.com/java/technologies/downloads/)
* 🌐 [OpenJDK — proyecto oficial](https://openjdk.org/)
* 📘 [Dev.java — aprende Java (sitio oficial)](https://dev.java/learn/)
* 📜 [OpenJDK — versiones del JDK y sus JEPs](https://openjdk.org/projects/jdk/)
* 🧩 [BlueJ](https://www.bluej.org/) · [Eclipse IDE](https://www.eclipse.org/downloads/) · [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
