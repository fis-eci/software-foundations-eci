---
layout: default
title: "Unidad 7: Paradigma Orientado a Objetos"
nav_order: 9
permalink: /Unidad-POO/
---

# 🧩 Unidad 7: Paradigma Orientado a Objetos (POO)
> **Línea de Fundamentos de Ingeniería de Software** | *IS-FUNDAMENTOS*
> Monitoría de **DOPO (Desarrollo Orientado por Objetos)** 🎓

{: .note }
> **Resultados de Aprendizaje:** Al finalizar esta unidad, (1) **explicas por qué los objetos son el núcleo del software moderno** y qué valor tiene para la industria dominar este paradigma; (2) **aplicas los conceptos y los cuatro pilares** (abstracción, encapsulamiento, herencia y polimorfismo) y modelas las **relaciones entre clases**; (3) **evalúas y mejoras un diseño** con principios (cohesión, acoplamiento, SOLID) y **patrones de diseño**; y (4) **reconoces que estas bases son independientes del lenguaje**: las mismas ideas se escriben en Java, Python, C# o TypeScript.

---

## 🎯 Contexto

| Aspecto | Descripción |
| :--- | :--- |
| **Perfil** | Estudiantes de DOPO que ya escriben clases en Java y ahora deben **pensar en objetos**: decidir qué responsabilidades tiene cada clase y cómo colaboran. |
| **Nivel de abstracción** | Arquitectónico: del concepto de objeto a los principios y patrones que usa la industria. |
| **Entorno pedagógico** | Explicación con ejemplos de código y diagramas UML, con pausas de aprendizaje activo. |
| **Entorno tecnológico** | Java con el **JDK 21 (LTS)** como lenguaje principal (instalación en la [Unidad 6](../Unidad-Java/)); comparaciones con Python, C# y TypeScript. Diagramas en notación UML (como en la [Unidad 5](../Unidad-Diseno-DOPO/)). |

## 🧭 Secuencia

1. **S1 · El paradigma** — qué es un paradigma, la historia de la POO y por qué domina la industria.
2. **S2 · Conceptos y pilares** — objeto, clase, mensaje; abstracción, encapsulamiento, herencia y polimorfismo.
3. **S3 · Relaciones entre clases** — asociación, agregación, composición, dependencia, herencia y realización.
4. **S4 · Principios de diseño** — cohesión, acoplamiento, DRY, KISS, YAGNI, Ley de Demeter, GRASP y SOLID.
5. **S5 · Patrones de diseño** — el catálogo GoF y los patrones esenciales con código.
6. **S6 · Buenas prácticas y POO en cualquier lenguaje** — *code smells*, refactorización y la misma clase en cuatro lenguajes.

{: .highlight }
> **Aprendizaje activo:** en las diapositivas encontrarás pausas 🟢 **Reproduce** (escribe el código en tu IDE) y 🟡 **Resuelve y contrasta** (diseña tu solución primero; la respuesta aparece velada hasta que hagas clic).

---

## 🌍 S1: El Paradigma

### ¿Qué es un paradigma de programación?

Un **paradigma** es una **forma de pensar** la solución de un problema y de organizar el código. No es un lenguaje: muchos lenguajes permiten varios paradigmas.

| Paradigma | Unidad central | Idea principal | Ejemplos |
| :--- | :--- | :--- | :--- |
| **Imperativo / procedimental** | El procedimiento (función) | Una secuencia de instrucciones que modifica datos compartidos. | C, Pascal |
| **Orientado a objetos** | El **objeto** | Objetos que **guardan su estado** y **colaboran enviándose mensajes**. | Java, C#, Python, Smalltalk |
| **Funcional** | La función pura | Transformar datos inmutables con funciones sin efectos secundarios. | Haskell, Elixir; *Streams* y lambdas en Java |

{: .important }
> **La idea central de la POO:** en lugar de datos sueltos y funciones que los manipulan desde afuera, cada **objeto** junta **sus datos y el comportamiento que los cuida**. El programa es una **colaboración entre objetos** que se piden cosas unos a otros.

### 🕰️ Breve historia

| Año | Hito |
| :--- | :--- |
| **1967** | **Simula 67** (Ole-Johan Dahl y Kristen Nygaard, Noruega) introduce **clases, objetos, subclases** y métodos virtuales para hacer simulaciones. Ambos recibieron el Premio Turing en 2001. |
| **1972–1980** | **Smalltalk** (Alan Kay, Dan Ingalls y Adele Goldberg, Xerox PARC): todo es un objeto y los objetos se comunican **enviando mensajes**. Alan Kay acuñó el término *object-oriented programming*. |
| **1985** | **C++** (Bjarne Stroustrup) lleva las clases al lenguaje C y la POO a la industria. |
| **1991–1995** | **Python** (1991), **Java** (1995) y **Ruby** (1995) hacen de la POO la corriente principal. |
| **1994** | El libro *Design Patterns* de la **"Gang of Four"** (GoF) cataloga 23 patrones de diseño orientado a objetos. |
| **2000 – hoy** | **C#**, **Kotlin**, **Swift** y **TypeScript** combinan la POO con ideas funcionales. |

{: .note }
> Alan Kay imaginaba los objetos como **células biológicas** o computadores en una red: cada uno protege su interior y solo se comunica mediante **mensajes**. Esa imagen sigue siendo la mejor intuición de la POO.

### 🏭 ¿Por qué la POO es el núcleo del software moderno?

* **Modela el dominio:** las clases (`Estudiante`, `Curso`, `Flota`) hablan el lenguaje del problema, así que el código es comprensible para el equipo y para el cliente.
* **Controla la complejidad:** el **encapsulamiento** permite cambiar el interior de una clase sin romper a las demás.
* **Escala a equipos grandes:** cada equipo trabaja contra **interfaces** acordadas.
* **Es la base de los frameworks:** Spring y Jakarta EE (Java), .NET (C#), el SDK de Android y motores de videojuegos como Unity están diseñados con clases, interfaces y patrones.
* **Facilita las pruebas:** si una clase depende de una interfaz, en las pruebas se reemplaza por una versión falsa (*mock*). Esto conecta con la [Unidad 2](../Unidad-Pruebas/).
* **Sostiene la arquitectura:** el diseño por capas, el diseño guiado por el dominio (DDD) y los microservicios se construyen sobre las mismas ideas de responsabilidad y contratos.

---

## 🧱 S2: Conceptos y Pilares

### Conceptos fundamentales

| Concepto | Definición | En Java |
| :--- | :--- | :--- |
| **Objeto** | Entidad con **estado** (sus datos), **comportamiento** (lo que sabe hacer) e **identidad** (es único aunque otro tenga los mismos datos). | `new CuentaBancaria(50000)` |
| **Clase** | El **molde** que define los atributos y métodos de sus objetos. | `public class CuentaBancaria { ... }` |
| **Instancia** | Cada objeto concreto creado a partir de una clase. | `cuentaAna`, `cuentaLuis` |
| **Atributo** | Dato que forma parte del estado del objeto. | `private double saldo;` |
| **Método** | Comportamiento del objeto; puede consultar o modificar su estado. | `public void consignar(double monto)` |
| **Mensaje** | La **petición** que un objeto le hace a otro: invocar un método. | `cuenta.consignar(100)` |
| **Constructor** | Inicializa el objeto en un estado **válido** al crearlo. | `public CuentaBancaria(double saldoInicial)` |
| **`this`** | Referencia al objeto que está ejecutando el método. | `this.saldo = saldoInicial;` |
| **Miembro `static`** | Pertenece a la **clase**, no a cada objeto. | `static int cuentasCreadas;` |
| **Interfaz** | **Contrato**: qué métodos debe ofrecer una clase, sin decir cómo. | `interface Notificacion` |
| **Clase abstracta** | Clase que **no se instancia**; puede tener métodos implementados y otros abstractos. | `abstract class Figura` |
| **Sobrecarga** (*overloading*) | Mismo nombre de método, **distintos parámetros**, en la misma clase. Se resuelve al compilar. | `area()` y `area(double escala)` |
| **Sobrescritura** (*overriding*) | Una subclase **redefine** un método heredado. Se resuelve al ejecutar. | `@Override public double area()` |

**Visibilidad** (con su símbolo UML):

| UML | Java | ¿Quién puede acceder? |
| :---: | :--- | :--- |
| `+` | `public` | Cualquier clase. |
| `#` | `protected` | La clase, sus subclases y las clases del mismo paquete. |
| `~` | *(sin modificador)* | Solo las clases del mismo paquete. |
| `-` | `private` | Solo la propia clase. |

### Los cuatro pilares

#### 1. Abstracción

Quedarse con **lo esencial** para el problema e ignorar el resto. Una `CuentaBancaria` para un banco necesita `saldo` y `consignar()`, no el color favorito del titular. En código, la abstracción se expresa con **clases abstractas** e **interfaces**, que describen **qué** se hace sin decir **cómo**.

#### 2. Encapsulamiento

El objeto **protege su estado**: los atributos son `private` y solo cambian a través de métodos que **garantizan que el objeto siempre sea válido**.

```java
public class CuentaBancaria {
    private double saldo;                       // nadie lo modifica desde afuera

    public CuentaBancaria(double saldoInicial) {
        if (saldoInicial < 0) {
            throw new IllegalArgumentException("El saldo inicial no puede ser negativo");
        }
        this.saldo = saldoInicial;
    }

    public void consignar(double monto) {
        if (monto <= 0) {
            throw new IllegalArgumentException("El monto debe ser positivo");
        }
        saldo += monto;
    }

    public void retirar(double monto) {
        if (monto <= 0 || monto > saldo) {
            throw new IllegalArgumentException("Monto inválido para retirar");
        }
        saldo -= monto;
    }

    public double getSaldo() {
        return saldo;
    }
}
```

{: .warning }
> **Encapsular no es poner `get` y `set` a todo.** Un `setSaldo(double)` público destruiría la regla "el saldo nunca es negativo". Expón **comportamiento** (`consignar`, `retirar`), no datos.

#### 3. Herencia

Una subclase **"es un"** tipo de su superclase: hereda sus atributos y métodos y puede **especializarlos**. En Java se escribe con `extends` (herencia simple: una sola superclase).

#### 4. Polimorfismo

Un mismo mensaje produce **comportamientos distintos** según el objeto que lo recibe. La variable se declara con el tipo general y la JVM decide **en tiempo de ejecución** qué método ejecutar (**ligadura dinámica**).

![Abstracción, herencia y polimorfismo]({{ '/assets/diagramas/poo-figuras.svg' | relative_url }})

```java
public abstract class Figura {
    protected final String nombre;

    protected Figura(String nombre) {
        this.nombre = nombre;
    }

    public abstract double area();             // abstracción: cada figura sabe calcularla

    public String describir() {
        return nombre + " con área " + String.format("%.2f", area());
    }
}

public class Circulo extends Figura {           // herencia: un Circulo ES UNA Figura
    private final double radio;

    public Circulo(double radio) {
        super("Círculo");
        this.radio = radio;
    }

    @Override
    public double area() {                     // sobrescritura
        return Math.PI * radio * radio;
    }
}

public class Rectangulo extends Figura {
    private final double base;
    private final double altura;

    public Rectangulo(double base, double altura) {
        super("Rectángulo");
        this.base = base;
        this.altura = altura;
    }

    @Override
    public double area() {
        return base * altura;
    }
}

// Polimorfismo: el mismo mensaje, distintos comportamientos
List<Figura> figuras = List.of(new Circulo(1), new Rectangulo(2, 3));
for (Figura f : figuras) {
    System.out.println(f.describir());          // la JVM elige el area() de cada objeto
}
```

{: .highlight }
> **Reto (Resuelve y contrasta):** ¿qué imprime el ciclo anterior? ¿Qué tendrías que cambiar en ese ciclo si mañana agregas la clase `Triangulo`? *(Respuesta: imprime "Círculo con área 3.14" y "Rectángulo con área 6.00" —con coma decimal si tu sistema usa la configuración regional de Colombia—; y **nada**: ese es el poder del polimorfismo.)*

---

## 🔗 S3: Relaciones entre Clases

![Relaciones entre clases]({{ '/assets/diagramas/poo-relaciones.svg' | relative_url }})

| Relación | Significado | Notación UML | En Java |
| :--- | :--- | :--- | :--- |
| **Generalización** (herencia) | "Es un". | Línea continua con **triángulo vacío** hacia la superclase. | `class Circulo extends Figura` |
| **Realización** | "Cumple el contrato de". | Línea **punteada** con triángulo vacío hacia la interfaz. | `class NotificacionEmail implements Notificacion` |
| **Asociación** | "Conoce a" de forma duradera. | Línea continua (flecha = navegabilidad), con rol y multiplicidad. | Atributo: `private Curso curso;` |
| **Agregación** | "Tiene" partes que **existen por sí solas**. | Rombo **vacío** en el todo. | `List<Jugador> jugadores` recibidos desde afuera |
| **Composición** | "Está compuesto de" partes que **nacen y mueren con el todo**. | Rombo **lleno** en el todo. | El `Pedido` crea sus `LineaPedido` |
| **Dependencia** | "Usa" temporalmente. | Línea **punteada** con flecha abierta. | Parámetro o variable local: `imprimir(Impresora i)` |

```java
// Composición: el Pedido crea y controla sus líneas; nadie más las tiene
public class Pedido {
    private final List<LineaPedido> lineas = new ArrayList<>();

    public void agregar(Producto producto, int cantidad) {
        lineas.add(new LineaPedido(producto, cantidad));
    }
}

// Agregación: los jugadores existen antes y después del equipo
public class Equipo {
    private final List<Jugador> jugadores = new ArrayList<>();

    public void incorporar(Jugador jugador) {
        jugadores.add(jugador);
    }
}
```

### ⚖️ Composición sobre herencia

{: .important }
> **"Favorece la composición de objetos sobre la herencia de clases"** (GoF, 1994). La herencia acopla fuertemente la subclase con los detalles de la superclase; la composición permite **combinar y cambiar comportamientos en tiempo de ejecución**.

Usa herencia **solo** si se cumple el **Principio de Sustitución de Liskov**: un objeto de la subclase debe poder usarse **donde se espera la superclase** sin cambiar el resultado esperado del programa.

```java
// ❌ El clásico error: un Cuadrado "es un" Rectangulo en geometría, pero no en código
public class Rectangulo {
    protected double base, altura;
    public void setBase(double base)     { this.base = base; }
    public void setAltura(double altura) { this.altura = altura; }
    public double area()                 { return base * altura; }
}

public class Cuadrado extends Rectangulo {
    @Override public void setBase(double lado)   { base = lado; altura = lado; }
    @Override public void setAltura(double lado) { base = lado; altura = lado; }
}

Rectangulo r = new Cuadrado();
r.setBase(5);
r.setAltura(4);
System.out.println(r.area());   // quien usa un Rectangulo espera 20, pero obtiene 16
```

Pregúntate siempre: **¿"es un" o "tiene un"?** Un `Carro` *tiene un* `Motor` (composición), no *es un* `Motor`.

---

## 📐 S4: Principios de Diseño

### Cohesión y acoplamiento

| Principio | Meta | Señal de alerta |
| :--- | :--- | :--- |
| **Alta cohesión** | Cada clase tiene **una responsabilidad clara** y todos sus métodos trabajan sobre ella. | Una clase `Utilidades` o `Sistema` que hace de todo. |
| **Bajo acoplamiento** | Las clases dependen **poco** unas de otras, y preferiblemente de abstracciones. | Cambiar una clase obliga a cambiar muchas otras. |

### Principios generales

| Principio | Significado |
| :--- | :--- |
| **DRY** (*Don't Repeat Yourself*) | Cada conocimiento debe tener **una sola representación** en el sistema. Si copias y pegas, extrae un método o una clase. |
| **KISS** (*Keep It Simple*) | La solución más simple que funciona es la mejor. |
| **YAGNI** (*You Aren't Gonna Need It*) | No construyas lo que todavía no se necesita. |
| **Ley de Demeter** | "Habla solo con tus amigos cercanos": evita cadenas como `a.getB().getC().hacer()`. |
| **Tell, Don't Ask** | **Dile** al objeto qué hacer en lugar de **pedirle** sus datos y decidir por él: `cuenta.retirar(m)` en vez de `if (cuenta.getSaldo() >= m) cuenta.setSaldo(...)`. |
| **Programa contra interfaces** | Declara variables y parámetros con el tipo más general: `List<Figura> figuras = new ArrayList<>();` (GoF). |

### GRASP: ¿a quién le doy esta responsabilidad?

Los patrones **GRASP** (Craig Larman) guían la asignación de responsabilidades. Los más usados:

* **Experto en información:** la responsabilidad va a la clase que **tiene los datos** para cumplirla (la `Flota` calcula su número de máquinas porque las conoce).
* **Creador:** quien **contiene o agrega** objetos de una clase es quien los crea (el `Pedido` crea sus `LineaPedido`).
* **Controlador:** una clase recibe los eventos del usuario y los delega al dominio (la GUI no contiene lógica de negocio).
* **Bajo acoplamiento**, **alta cohesión** y **polimorfismo** como criterios para decidir entre alternativas.

### SOLID

Cinco principios reunidos por **Robert C. Martin** (el acrónimo lo propuso Michael Feathers):

| Principio | Enunciado | En la práctica |
| :--- | :--- | :--- |
| **S** — Responsabilidad única (*SRP*) | Una clase debe tener **una sola razón para cambiar**. | Separa `Factura` (datos y cálculos) de `ImpresoraFactura` (formato) y `RepositorioFacturas` (almacenamiento). |
| **O** — Abierto/cerrado (*OCP*, Bertrand Meyer) | **Abierto a la extensión, cerrado a la modificación**. | Para un nuevo tipo de figura **agregas una clase**; no editas un `switch` existente. |
| **L** — Sustitución de Liskov (*LSP*, Barbara Liskov) | Las subclases deben poder **sustituir** a su superclase. | El ejemplo `Cuadrado`/`Rectangulo` lo viola. |
| **I** — Segregación de interfaces (*ISP*) | Muchas interfaces **pequeñas y específicas** son mejores que una general. | `Imprimible` y `Escaneable` en lugar de una `Multifuncional` que obliga a implementar todo. |
| **D** — Inversión de dependencias (*DIP*) | Los módulos de alto nivel **no dependen de los de bajo nivel**: ambos dependen de **abstracciones**. | El servicio recibe un `RepositorioMatriculas` (interfaz), no un `RepositorioPostgres`. |

![Inversión de dependencias]({{ '/assets/diagramas/poo-dip.svg' | relative_url }})

```java
public interface RepositorioMatriculas {
    void guardar(Matricula matricula);
}

public class ServicioMatriculas {
    private final RepositorioMatriculas repositorio;

    public ServicioMatriculas(RepositorioMatriculas repositorio) {   // inyección de dependencias
        this.repositorio = repositorio;
    }

    public void matricular(Estudiante estudiante, Curso curso) {
        repositorio.guardar(new Matricula(estudiante, curso));
    }
}

// En producción: new ServicioMatriculas(new RepositorioPostgres());
// En las pruebas: new ServicioMatriculas(new RepositorioEnMemoria());
```

---

## 🧰 S5: Patrones de Diseño

Un **patrón de diseño** es una **solución probada a un problema recurrente** de diseño, con un nombre que el equipo comparte. La idea viene del arquitecto **Christopher Alexander** (*A Pattern Language*, 1977) y la llevaron al software **Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides** —la *Gang of Four*— en *Design Patterns: Elements of Reusable Object-Oriented Software* (1994).

### El catálogo GoF: 23 patrones en 3 familias

| Familia | Propósito | Patrones |
| :--- | :--- | :--- |
| **Creacionales** (5) | Cómo se **crean** los objetos. | Abstract Factory · **Builder** · **Factory Method** · Prototype · **Singleton** |
| **Estructurales** (7) | Cómo se **componen** clases y objetos. | **Adapter** · Bridge · **Composite** · **Decorator** · Facade · Flyweight · Proxy |
| **De comportamiento** (11) | Cómo **colaboran** y se reparten responsabilidades. | Chain of Responsibility · Command · Interpreter · **Iterator** · Mediator · Memento · **Observer** · State · **Strategy** · **Template Method** · Visitor |

### Strategy

**Problema:** hay varias formas (algoritmos) de hacer lo mismo y se quiere **elegir o cambiar** cuál usar sin llenar el código de `if`/`switch`.
**Solución:** cada algoritmo es una clase que implementa una interfaz común; el contexto **delega** en ella.

![Patrón Strategy]({{ '/assets/diagramas/poo-strategy.svg' | relative_url }})

```java
public interface Notificacion {
    void enviar(String mensaje);
}

public class NotificacionEmail implements Notificacion {
    @Override
    public void enviar(String mensaje) {
        System.out.println("Correo: " + mensaje);
    }
}

public class NotificacionSms implements Notificacion {
    @Override
    public void enviar(String mensaje) {
        System.out.println("SMS: " + mensaje);
    }
}

public class Notificador {
    private Notificacion canal;

    public Notificador(Notificacion canal) {
        this.canal = canal;
    }

    public void cambiarCanal(Notificacion canal) {
        this.canal = canal;
    }

    public void avisar(String mensaje) {
        canal.enviar(mensaje);                  // delega en la estrategia actual
    }
}
```

### Observer

**Problema:** cuando un objeto cambia, **varios objetos** deben enterarse, pero el objeto que cambia no debe conocer sus clases concretas.
**Solución:** los interesados se **suscriben**; al cambiar, el sujeto **notifica** a todos a través de una interfaz. Es la base de los *listeners* de las interfaces gráficas (`ActionListener` en Swing).

![Patrón Observer]({{ '/assets/diagramas/poo-observer.svg' | relative_url }})

```java
public interface Suscriptor {
    void actualizar(String noticia);
}

public class CanalNoticias {
    private final List<Suscriptor> suscriptores = new ArrayList<>();

    public void suscribir(Suscriptor s)    { suscriptores.add(s); }
    public void desuscribir(Suscriptor s)  { suscriptores.remove(s); }

    public void publicar(String noticia) {
        for (Suscriptor s : suscriptores) {
            s.actualizar(noticia);
        }
    }
}
```

### Otros patrones esenciales

| Patrón | Intención | Ejemplo real en Java |
| :--- | :--- | :--- |
| **Singleton** | Garantizar **una única instancia** con un punto de acceso global. Úsalo con moderación: es estado global y dificulta las pruebas. | `Runtime.getRuntime()` |
| **Factory Method** | Delegar en un método la **decisión de qué clase concreta crear**. | `Collection.iterator()`: cada colección crea su propio iterador. |
| **Builder** | Construir **paso a paso** objetos con muchos parámetros opcionales. | `HttpRequest.newBuilder().uri(...).build()` |
| **Adapter** | Hacer que una clase con una interfaz incompatible funcione con otra. | `InputStreamReader` adapta un `InputStream` (bytes) a un `Reader` (caracteres). |
| **Decorator** | Agregar responsabilidades a un objeto **envolviéndolo**, sin herencia. | `new BufferedReader(new FileReader("datos.txt"))` |
| **Composite** | Tratar **igual** a un objeto individual y a un grupo de objetos (estructuras de árbol). | En Swing, un `Container` es un `Component` que contiene otros `Component`. |
| **Iterator** | Recorrer una colección **sin exponer su estructura interna**. | `java.util.Iterator` y el `for` mejorado. |
| **Template Method** | La superclase define el **esqueleto de un algoritmo** y las subclases completan pasos. | `AbstractList`: implementas `get()` y `size()` y heredas el resto. |

```java
// Singleton: la forma más segura en Java es un enum de un solo valor
public enum Configuracion {
    INSTANCIA;

    private String idioma = "es";

    public String getIdioma()             { return idioma; }
    public void setIdioma(String idioma)  { this.idioma = idioma; }
}

// Decorator: cada envoltura agrega una responsabilidad
interface Texto { String contenido(); }

class TextoPlano implements Texto {
    private final String valor;
    TextoPlano(String valor) { this.valor = valor; }
    public String contenido() { return valor; }
}

class Mayusculas implements Texto {
    private final Texto envuelto;
    Mayusculas(Texto envuelto) { this.envuelto = envuelto; }
    public String contenido() { return envuelto.contenido().toUpperCase(); }
}

class ConSignos implements Texto {
    private final Texto envuelto;
    ConSignos(Texto envuelto) { this.envuelto = envuelto; }
    public String contenido() { return "¡" + envuelto.contenido() + "!"; }
}

// new ConSignos(new Mayusculas(new TextoPlano("hola"))).contenido()  →  "¡HOLA!"
```

### Arquitectura: del objeto al sistema

Los mismos principios escalan a la arquitectura. En el **diseño por capas**, cada capa solo usa a la de abajo y el dominio no conoce la interfaz gráfica, igual que los paquetes `presentation` y `domain` de la [Unidad 5](../Unidad-Diseno-DOPO/). El patrón **MVC** (Modelo–Vista–Controlador, creado en Smalltalk) aplica la misma separación: el **modelo** es el dominio, la **vista** muestra y el **controlador** traduce las acciones del usuario.

![Arquitectura por capas]({{ '/assets/diagramas/poo-capas.svg' | relative_url }})

---

## ✅ S6: Buenas Prácticas y POO en Cualquier Lenguaje

### Buenas prácticas

* **Nombres que revelan intención:** clases con **sustantivos** (`Factura`), métodos con **verbos** (`calcularTotal()`), sin abreviaturas crípticas.
* **Métodos cortos que hacen una sola cosa.**
* **Objetos siempre válidos:** el constructor valida; no hay estados a medio construir.
* **Encapsula las colecciones:** no devuelvas tu lista interna; devuelve una copia o una vista inmodificable (`List.copyOf(lineas)`).
* **Prefiere la inmutabilidad** cuando el objeto representa un valor (`final`, sin *setters*; los `record`, estables desde Java 16 e incluidos en el JDK 21 del curso).
* **Implementa `equals`, `hashCode` y `toString`** cuando los objetos se comparan o se guardan en colecciones (siempre `equals` y `hashCode` juntos).
* **Excepciones propias del dominio** para los errores del negocio, como `BatallaNavalException` en la [Unidad 5](../Unidad-Diseno-DOPO/).
* **Pruebas unitarias** de cada comportamiento ([Unidad 2](../Unidad-Pruebas/)) y **análisis estático** del diseño ([Unidad 4](../Unidad-Analisis/)).

### 👃 *Code smells* y su refactorización

Un ***code smell*** (Kent Beck y Martin Fowler, *Refactoring*, 1999) es una señal de que el diseño puede mejorar:

| *Code smell* | Síntoma | Refactorización |
| :--- | :--- | :--- |
| **Clase Dios** (*God Class*) | Una clase gigante que sabe y hace de todo. | Dividir por responsabilidades (SRP). |
| **Método largo** | Decenas de líneas con varios niveles de `if` y `for`. | Extraer métodos con nombres claros. |
| **`switch` sobre el tipo** | `if (tipo == "CIRCULO") ... else if (tipo == "RECTANGULO") ...` | Reemplazar el condicional por **polimorfismo**. |
| **Envidia de características** | Un método usa más los datos de otra clase que los propios. | Mover el método a la clase que tiene los datos (Experto). |
| **Obsesión por los primitivos** | `String` para correos, `double` para dinero con moneda. | Crear clases pequeñas: `Correo`, `Dinero`. |
| **Código duplicado** | El mismo bloque en varios lugares. | Extraer método o superclase (DRY). |

```java
// ❌ Antes: cada figura nueva obliga a modificar este método (viola OCP)
public double area(String tipo, double a, double b) {
    switch (tipo) {
        case "CIRCULO":    return Math.PI * a * a;
        case "RECTANGULO": return a * b;
        default: throw new IllegalArgumentException("Tipo desconocido: " + tipo);
    }
}

// ✅ Después: cada figura sabe calcular su área (polimorfismo)
double total = 0;
for (Figura f : figuras) {
    total += f.area();
}
```

### 🌐 La POO es independiente del lenguaje

La misma clase `CuentaBancaria` en cuatro lenguajes: cambia la sintaxis, **no cambian las ideas**. Todo el código Java de esta unidad compila con el **JDK 21**.

**Java**
```java
public class CuentaBancaria {
    private double saldo;

    public CuentaBancaria(double saldoInicial) { this.saldo = saldoInicial; }

    public void consignar(double monto) {
        if (monto <= 0) throw new IllegalArgumentException("Monto inválido");
        saldo += monto;
    }

    public double getSaldo() { return saldo; }
}
```

**Python**
```python
class CuentaBancaria:
    def __init__(self, saldo_inicial: float):
        self._saldo = saldo_inicial        # "_": privado por convención

    def consignar(self, monto: float) -> None:
        if monto <= 0:
            raise ValueError("Monto inválido")
        self._saldo += monto

    @property
    def saldo(self) -> float:
        return self._saldo
```

**C#**
```csharp
public class CuentaBancaria
{
    public decimal Saldo { get; private set; }

    public CuentaBancaria(decimal saldoInicial) => Saldo = saldoInicial;

    public void Consignar(decimal monto)
    {
        if (monto <= 0) throw new ArgumentException("Monto inválido");
        Saldo += monto;
    }
}
```

**TypeScript**
```typescript
class CuentaBancaria {
  private saldo: number;

  constructor(saldoInicial: number) {
    this.saldo = saldoInicial;
  }

  consignar(monto: number): void {
    if (monto <= 0) throw new Error("Monto inválido");
    this.saldo += monto;
  }

  getSaldo(): number {
    return this.saldo;
  }
}
```

| Concepto | Java | Python | C# | TypeScript |
| :--- | :--- | :--- | :--- | :--- |
| Constructor | Mismo nombre de la clase | `__init__` | Mismo nombre de la clase | `constructor` |
| Referencia al objeto | `this` | `self` (explícito) | `this` | `this` |
| Privado | `private` | Convención `_` (o `__`) | `private` | `private` (o `#campo`) |
| Herencia | `extends` | `class B(A):` | `class B : A` | `extends` |
| Interfaz | `interface` + `implements` | `ABC` o `Protocol` | `interface` + `:` | `interface` + `implements` |
| Sobrescritura | `@Override` | Redefinir el método | `virtual` / `override` | `override` (opcional) |

---

## 🖼️ Material de Apoyo Visual

{: .highlight }
> 🚀 **Diapositivas de la Unidad:** [Presentación Interactiva - Paradigma Orientado a Objetos](https://fis-eci.github.io/software-foundations-eci-slides/POO-presentation.html#1)

---

## 🛠️ Práctica Guiada: Refactoriza hacia Objetos

Aplica toda la unidad sobre un mismo ejercicio. Escribe el código en tu IDE (BlueJ, Eclipse o VS Code) con el **JDK 21** y verifica cada paso con pruebas unitarias.

1. **Punto de partida:** escribe el método `area(String tipo, double a, double b)` con el `switch` del ejemplo de *code smells*.
2. **Abstracción y herencia:** crea la clase abstracta `Figura` con `area()` abstracto y las subclases `Circulo` y `Rectangulo`.
3. **Polimorfismo:** reemplaza el `switch` por un recorrido sobre `List<Figura>` y agrega `Triangulo` **sin modificar** el código existente (OCP).
4. **Encapsulamiento:** haz los atributos `private final` y valida en el constructor que las medidas sean positivas.
5. **Strategy:** crea la interfaz `FormatoReporte` con dos implementaciones (`FormatoTexto` y `FormatoTabla`) para imprimir el listado de figuras de dos formas.
6. **Pruebas:** escribe una prueba `shouldXWhenY` por cada figura y por cada formato.

{: .important }
> **Entregable esperado:** el diagrama de clases final en Astah, el código y sus pruebas. En el diagrama deben verse la **generalización** (`Figura`), la **realización** (`FormatoReporte`) y la **asociación** del reporte con su formato.

---

## 📚 Verificación y Recursos Adicionales

{: .warning }
> **Pregunta de Verificación:** Tu equipo debe agregar pagos con PSE a una tienda que hoy solo acepta tarjeta, y el método `pagar()` tiene un `if (tipo.equals("TARJETA"))`. ¿Qué **principio SOLID** se está violando, qué **patrón de diseño** propondrías, cómo se vería su **diagrama de clases** y por qué tu solución funcionaría igual en Java, Python o C#?

**Ejercicio práctico:** Escribe la interfaz y las dos clases que reemplazan el `if (tipo.equals("TARJETA"))` y muestra cómo se agrega PSE sin modificar `Tienda`.

<details markdown="1">
<summary>Ver la respuesta esperada (intenta primero)</summary>

Se viola el principio **abierto/cerrado** (y el de inversión de dependencias): cada medio de pago nuevo obliga a modificar `pagar()`. La solución es el patrón **Strategy**:

```java
public interface MetodoPago {
    void pagar(double monto);
}
public class PagoTarjeta implements MetodoPago {
    @Override public void pagar(double monto) { /* cobra con la tarjeta */ }
}
public class PagoPse implements MetodoPago {
    @Override public void pagar(double monto) { /* redirige a PSE */ }
}
public class Tienda {
    private final MetodoPago metodo;
    public Tienda(MetodoPago metodo) { this.metodo = metodo; }
    public void cobrar(double monto) { metodo.pagar(monto); }
}
```

En el diagrama de clases, `Tienda` tiene una asociación con la interfaz `MetodoPago`, y `PagoTarjeta` y `PagoPse` la **realizan**. Funciona igual en Python (clase abstracta o `Protocol`) o en C# (`interface`), porque la idea es la colaboración entre objetos, no la sintaxis.

</details>


**Recursos de referencia:**
* 📘 [Oracle — Object-Oriented Programming Concepts (The Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/concepts/)
* ☕ [Dev.java — aprende Java (sitio oficial)](https://dev.java/learn/)
* 🧰 [Refactoring.Guru — patrones de diseño (en español)](https://refactoring.guru/es/design-patterns)
* 👃 [Refactoring.Guru — code smells y refactorización](https://refactoring.guru/es/refactoring)
* 📖 Gamma, Helm, Johnson y Vlissides. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
* 📖 Robert C. Martin. *Clean Code*. Prentice Hall, 2008.
* 📖 Martin Fowler. *Refactoring: Improving the Design of Existing Code*, 2.ª ed. Addison-Wesley, 2018.
* 📖 Craig Larman. *Applying UML and Patterns*, 3.ª ed. Prentice Hall, 2004.
