# 📘 Clean Code - Guía Completa con Ejemplos en Java

> Una guía detallada del libro "Clean Code" de Robert C. Martin con ejemplos prácticos en Java para cada capítulo y sección.

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com)
[![Clean Code](https://img.shields.io/badge/Clean%20Code-Best%20Practices-blue?style=for-the-badge)](https://github.com)

---

## 📑 Tabla de Contenidos

- [Capítulo 1: Código Limpio](#capítulo-1-código-limpio)
- [Capítulo 2: Nombres Significativos](#capítulo-2-nombres-significativos)
- [Capítulo 3: Funciones](#capítulo-3-funciones)
- [Capítulo 4: Comentarios](#capítulo-4-comentarios)
- [Capítulo 5: Formato](#capítulo-5-formato)
- [Capítulo 6: Objetos y Estructuras de Datos](#capítulo-6-objetos-y-estructuras-de-datos)
- [Capítulo 7: Manejo de Errores](#capítulo-7-manejo-de-errores)
- [Capítulo 8: Límites](#capítulo-8-límites)
- [Capítulo 9: Tests Unitarios](#capítulo-9-tests-unitarios)
- [Capítulo 10: Clases](#capítulo-10-clases)
- [Capítulo 11: Sistemas](#capítulo-11-sistemas)
- [Capítulo 12: Emergencia](#capítulo-12-emergencia)

---

## Capítulo 1: Código Limpio

### 🎯 Resumen

Define qué es código limpio y por qué importa. El código limpio es elegante, eficiente, legible y mantenible. Debe ser escrito pensando en los demás desarrolladores que lo leerán.

### 💡 Conceptos Clave

- El código limpio hace una cosa bien
- Es legible y expresivo
- Tiene tests unitarios
- Es mínimo y no tiene duplicación

### 📝 Ejemplo en Java

```java
// ❌ Código sucio
public List<int[]> getThem() {
    List<int[]> list1 = new ArrayList<int[]>();
    for (int[] x : theList)
        if (x[0] == 4)
            list1.add(x);
    return list1;
}

// ✅ Código limpio
public List<Cell> getFlaggedCells() {
    List<Cell> flaggedCells = new ArrayList<Cell>();
    for (Cell cell : gameBoard)
        if (cell.isFlagged())
            flaggedCells.add(cell);
    return flaggedCells;
}
```

---

## Capítulo 2: Nombres Significativos

### 🎯 Resumen

Los nombres son fundamentales en programación. Un buen nombre revela la intención, evita desinformación y facilita la comprensión del código.

### 💡 Conceptos Clave

#### 1. Usar nombres que revelen intenciones

Los nombres deben decir **por qué existe**, **qué hace** y **cómo se usa**.

```java
// ❌ Malo
int d; // tiempo transcurrido en días

// ✅ Bueno
int elapsedTimeInDays;
int daysSinceCreation;
int daysSinceModification;
```

#### 2. Evitar desinformación

No usar nombres que oculten el significado real o den pistas falsas.

```java
// ❌ Malo - no usar "List" si no es realmente una List
List<Account> accountList;

// ✅ Bueno
List<Account> accounts;
List<Account> accountGroup;
Collection<Account> accounts;
```

#### 3. Hacer distinciones significativas

No usar números o ruido verbal sin significado.

```java
// ❌ Malo
public void copyChars(char a1[], char a2[]) {
    for (int i = 0; i < a1.length; i++) {
        a2[i] = a1[i];
    }
}

// ✅ Bueno
public void copyChars(char source[], char destination[]) {
    for (int i = 0; i < source.length; i++) {
        destination[i] = source[i];
    }
}
```

#### 4. Usar nombres pronunciables

```java
// ❌ Malo
class DtaRcrd102 {
    private Date genymdhms;
    private Date modymdhms;
    private final String pszqint = "102";
}

// ✅ Bueno
class Customer {
    private Date generationTimestamp;
    private Date modificationTimestamp;
    private final String recordId = "102";
}
```

#### 5. Usar nombres buscables

Evitar variables de una letra excepto para índices locales.

```java
// ❌ Malo
for (int j = 0; j < 34; j++) {
    s += (t[j] * 4) / 5;
}

// ✅ Bueno
int realDaysPerIdealDay = 4;
const int WORK_DAYS_PER_WEEK = 5;
int sum = 0;
for (int j = 0; j < NUMBER_OF_TASKS; j++) {
    int realTaskDays = taskEstimate[j] * realDaysPerIdealDay;
    int realTaskWeeks = (realTaskDays / WORK_DAYS_PER_WEEK);
    sum += realTaskWeeks;
}
```

#### 6. Nombres de clases y métodos

- **Clases**: deben ser sustantivos (Customer, Account, AddressParser)
- **Métodos**: deben ser verbos (deletePage, save, getName)

```java
// ✅ Clases (sustantivos)
class Customer { }
class Account { }
class AddressParser { }
class WikiPage { }

// ✅ Métodos (verbos)
public void deletePage() { }
public String getName() { }
public void save() { }
public boolean isActive() { }
```

---

## Capítulo 3: Funciones

### 🎯 Resumen

Las funciones son los primeros bloques organizacionales del código. Deben ser pequeñas, hacer una sola cosa y hacerla bien.

### 💡 Conceptos Clave

#### 1. Las funciones deben ser pequeñas

Idealmente 2-4 líneas. Máximo 20 líneas.

```java
// ❌ Malo - función demasiado larga
public void payEmployees() {
    for (Employee e : employees) {
        if (e.isPayday()) {
            Money pay = e.calculatePay();
            e.deliverPay(pay);
        }
    }
    // 50 líneas más de código...
}

// ✅ Bueno - dividida en funciones pequeñas
public void payEmployees() {
    for (Employee e : employees)
        payIfNecessary(e);
}

private void payIfNecessary(Employee e) {
    if (e.isPayday())
        calculateAndDeliverPay(e);
}

private void calculateAndDeliverPay(Employee e) {
    Money pay = e.calculatePay();
    e.deliverPay(pay);
}
```

#### 2. Hacer una sola cosa

Cada función debe tener una sola responsabilidad.

```java
// ❌ Malo - hace múltiples cosas
public void processUser(User user) {
    validateUser(user);
    saveToDatabase(user);
    sendEmail(user);
    logActivity(user);
    updateCache(user);
}

// ✅ Bueno - separar responsabilidades
public void registerUser(User user) {
    if (isValid(user)) {
        userRepository.save(user);
        notificationService.sendWelcomeEmail(user);
        auditService.log(user);
    }
}
```

#### 3. Un nivel de abstracción por función

Todos los pasos en una función deben estar al mismo nivel conceptual.

```java
// ❌ Malo - mezcla niveles de abstracción
public void render() {
    StringBuffer html = new StringBuffer("<hr>");
    html.append(userName);
    html.append("</hr>");
    response.setContentType("text/html");
    // bajo nivel mezclado con alto nivel
}

// ✅ Bueno - mismo nivel de abstracción
public void render() {
    appendHeader();
    appendBody();
    appendFooter();
}

private void appendHeader() {
    html.append("<hr>");
}
```

#### 4. Argumentos de función

- **Ideal**: cero argumentos (niládica)
- **Bueno**: uno o dos argumentos (monádica, diádica)
- **Cuestionable**: tres argumentos (triádica)
- **Evitar**: más de tres (poliádica)

```java
// ❌ Malo - muchos argumentos
public void createUser(String name, String email, int age, 
                      String address, String phone, String city,
                      String country, String zipCode) {
}

// ✅ Bueno - usar objeto
public class UserData {
    private String name;
    private String email;
    private int age;
    private Address address;
    private ContactInfo contactInfo;
}

public void createUser(UserData userData) {
    // procesar usuario
}
```

#### 5. Sin efectos secundarios

Las funciones no deben tener efectos ocultos.

```java
// ❌ Malo - efecto secundario oculto
public boolean checkPassword(String userName, String password) {
    User user = UserGateway.findByName(userName);
    if (user != null) {
        if (user.getPassword().equals(password)) {
            Session.initialize(); // ⚠️ efecto secundario!
            return true;
        }
    }
    return false;
}

// ✅ Bueno - separar responsabilidades
public boolean isValidPassword(String userName, String password) {
    User user = UserGateway.findByName(userName);
    return user != null && user.getPassword().equals(password);
}

public void initializeSession(String userName) {
    Session.initialize();
}
```

#### 6. Separación comando-consulta

Las funciones deben **hacer algo** o **responder algo**, no ambas.

```java
// ❌ Malo - hace y pregunta
public boolean set(String attribute, String value) {
    // establece el valor Y retorna si tuvo éxito
}

// Uso confuso:
if (set("username", "bob")) { } // ¿está preguntando o configurando?

// ✅ Bueno - separar
public void setAttribute(String attribute, String value) {
    // solo establece
}

public boolean attributeExists(String attribute) {
    // solo consulta
}

// Uso claro:
setAttribute("username", "bob");
if (attributeExists("username")) { }
```

#### 7. Preferir excepciones a códigos de error

```java
// ❌ Malo
if (deletePage(page) == E_OK) {
    if (registry.deleteReference(page.name) == E_OK) {
        if (configKeys.deleteKey(page.name.makeKey()) == E_OK) {
            logger.log("page deleted");
        } else {
            logger.log("configKey not deleted");
        }
    } else {
        logger.log("deleteReference from registry failed");
    }
} else {
    logger.log("delete failed");
    return E_ERROR;
}

// ✅ Bueno
try {
    deletePage(page);
    registry.deleteReference(page.name);
    configKeys.deleteKey(page.name.makeKey());
    logger.log("page deleted");
} catch (Exception e) {
    logger.log(e.getMessage());
}
```

---

## Capítulo 4: Comentarios

### 🎯 Resumen

Los comentarios son, en el mejor de los casos, un mal necesario. El código debe ser autoexplicativo. Los comentarios mienten porque el código cambia pero los comentarios no siempre se actualizan.

### 💡 Buenos Comentarios

#### 1. Comentarios legales

```java
// Copyright (C) 2023 by Company Name. All rights reserved.
// Released under the terms of the GNU General Public License version 2 or later.
```

#### 2. Comentarios informativos

```java
// Retorna una instancia del Responder siendo testeado
protected abstract Responder responderInstance();

// formato esperado: hh:mm:ss
Pattern timeMatcher = Pattern.compile("\\d{2}:\\d{2}:\\d{2}");
```

#### 3. Explicación de la intención

```java
// Este es el mejor que pudimos hacer con los datos disponibles
public int compareTo(Object o) {
    if (o instanceof WikiPagePath) {
        WikiPagePath p = (WikiPagePath) o;
        String compressedName = StringUtil.join(names, "");
        String compressedArgumentName = StringUtil.join(p.names, "");
        return compressedName.compareTo(compressedArgumentName);
    }
    return 1; // estamos mayores porque somos del tipo correcto
}
```

#### 4. Aclaración

```java
assertTrue(a.compareTo(a) == 0);    // a == a
assertTrue(a.compareTo(b) != 0);    // a != b
assertTrue(ab.compareTo(ab) == 0);  // ab == ab
assertTrue(a.compareTo(b) == -1);   // a < b
assertTrue(aa.compareTo(ab) == -1); // aa < ab
```

#### 5. Advertencia de consecuencias

```java
// No ejecutar a menos que tengas mucho tiempo disponible
// Este test toma aproximadamente 10 minutos en completarse
@Test
public void testWithReallyBigFile() {
    writeLinesToFile(10000000);
    response.setBody(testFile);
    response.readyToSend(this);
    // ...
}
```

#### 6. Comentarios TODO

```java
// TODO: Estos métodos deben ser eliminados cuando implementemos la nueva API
// TODO: Refactorizar usando la nueva librería de logging
// TODO-MdM: Esto no es necesario cuando el sistema de archivos se implemente
protected VersionInfo makeVersion() throws Exception {
    return null;
}
```

### ⚠️ Malos Comentarios

#### 1. Comentarios redundantes

```java
// ❌ Malo
// Este método retorna el día del mes
public int getDayOfMonth() {
    return dayOfMonth;
}

// La variable i
int i;
```

#### 2. Comentarios engañosos

```java
// ❌ Malo - el comentario miente
// Cierra el InputStream cuando termine
// (pero en realidad no lo cierra si hay un error)
public void loadProperties() {
    try {
        // código...
    } catch (IOException e) {
        // no cierra el stream
    }
}
```

#### 3. Comentarios de journal

```java
// ❌ Malo - usar control de versiones para esto
/**
 * Changes (from 11-Oct-2001)
 * --------------------------
 * 11-Oct-2001 : Re-organised the class and moved it to new package (DG);
 * 05-Nov-2001 : Added a getDescription() method, and eliminated NotableDate class (DG);
 * 12-Nov-2001 : IBD requires setDescription() method, now that NotableDate class is gone (DG);
 * 23-Jan-2002 : Changed the signature of the method to return a int (DG);
 */
```

#### 4. Código comentado

```java
// ❌ Malo - eliminar código muerto
public class Example {
    // private String oldName;
    // private int oldValue;
    
    // public void oldMethod() {
    //     // código antiguo...
    // }
    
    public void newMethod() {
        // código actual
    }
}
```

#### 5. Comentarios de cierre de llave

```java
// ❌ Malo
public class Example {
    public void doSomething() {
        if (condition) {
            while (anotherCondition) {
                // código...
            } // while
        } // if
    } // doSomething
} // Example

// ✅ Bueno - funciones pequeñas no necesitan esto
public class Example {
    public void doSomething() {
        if (condition) {
            processCondition();
        }
    }
}
```

---

## Capítulo 5: Formato

### 🎯 Resumen

El formato del código es importante. Es sobre comunicación, y la comunicación es la primera obligación de un desarrollador profesional.

### 💡 Conceptos Clave

#### 1. Formato vertical

Los archivos deben ser pequeños. Idealmente 200-500 líneas.

```java
// ✅ Archivo bien organizado
public class WikiPageResponder implements SecureResponder {
    protected WikiPage page;
    protected PageData pageData;
    protected String pageTitle;
    protected Request request;
    protected PageCrawler crawler;
    
    public Response makeResponse(FitNesseContext context, Request request)
        throws Exception {
        String pageName = getPageNameOrDefault(request, "FrontPage");
        loadPage(pageName, context);
        if (page == null)
            return notFoundResponse(context, request);
        else
            return makePageResponse(context);
    }
    
    private String getPageNameOrDefault(Request request, String defaultPageName) {
        String pageName = request.getResource();
        if (StringUtil.isBlank(pageName))
            pageName = defaultPageName;
        return pageName;
    }
    
    protected void loadPage(String resource, FitNesseContext context)
        throws Exception {
        WikiPagePath path = PathParser.parse(resource);
        crawler = context.root.getPageCrawler();
        crawler.setDeadEndStrategy(new VirtualEnabledPageCrawler());
        page = crawler.getPage(context.root, path);
        if (page != null)
            pageData = page.getData();
    }
}
```

#### 2. Distancia vertical

**Conceptos relacionados deben estar cerca verticalmente.**

```java
// ✅ Bueno - variables declaradas cerca de su uso
public class Example {
    public void doSomething() {
        int count = 0;
        for (Item item : items) {
            count += item.getValue();
        }
        return count;
    }
    
    public void doSomethingElse() {
        List<String> names = new ArrayList<>();
        // usar names inmediatamente
        names.add("John");
    }
}
```

#### 3. Ordenamiento vertical

- Variables de instancia: al inicio de la clase
- Funciones públicas: después del constructor
- Funciones privadas: inmediatamente después de su llamada

```java
public class Example {
    // Variables de instancia primero
    private String name;
    private int value;
    
    // Constructor
    public Example(String name, int value) {
        this.name = name;
        this.value = value;
    }
    
    // Funciones públicas
    public void publicMethod() {
        privateHelper();
    }
    
    // Funciones privadas después de su uso
    private void privateHelper() {
        // implementación
    }
}
```

#### 4. Formato horizontal

Las líneas deben ser cortas. **Límite recomendado: 80-120 caracteres.**

```java
// ✅ Bueno - líneas cortas y legibles
public class CodeAnalyzer {
    private int lineCount;
    private int maxLineWidth;
    private int widestLineNumber;
    
    public void analyzeFile(File file) {
        List<String> lines = readLines(file);
        calculateMetrics(lines);
    }
    
    private void calculateMetrics(List<String> lines) {
        lineCount = lines.size();
        findWidestLine(lines);
    }
}
```

#### 5. Indentación

Mantener jerarquía visual clara.

```java
// ✅ Bueno - indentación clara
public class FitNesseServer {
    public static void main(String[] args) {
        try {
            ServerSocket serverSocket = new ServerSocket(PORT);
            while (true) {
                Socket socket = serverSocket.accept();
                new Thread(new ClientHandler(socket)).start();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

#### 6. Espacios en blanco

Usar espacios para asociar cosas relacionadas y separar las no relacionadas.

```java
// ✅ Bueno - uso apropiado de espacios
public class Quadratic {
    public static double root1(double a, double b, double c) {
        double determinant = determinant(a, b, c);
        return (-b + Math.sqrt(determinant)) / (2*a);
    }
    
    public static double root2(int a, int b, int c) {
        double determinant = determinant(a, b, c);
        return (-b - Math.sqrt(determinant)) / (2*a);
    }
    
    private static double determinant(double a, double b, double c) {
        return b*b - 4*a*c;
    }
}
```

---

## Capítulo 6: Objetos y Estructuras de Datos

### 🎯 Resumen

Existe una diferencia fundamental entre objetos y estructuras de datos. Los objetos ocultan sus datos detrás de abstracciones y exponen funciones que operan sobre esos datos. Las estructuras de datos exponen sus datos y no tienen funciones significativas.

### 💡 Conceptos Clave

#### 1. Abstracción de datos

Ocultar la implementación no es solo poner getters/setters.

```java
// ❌ Malo - expone implementación
public class Point {
    public double x;
    public double y;
}

// ✅ Bueno - abstracción real
public interface Point {
    double getX();
    double getY();
    void setCartesian(double x, double y);
    double getR();
    double getTheta();
    void setPolar(double r, double theta);
}

public class CartesianPoint implements Point {
    private double x;
    private double y;
    
    public double getX() { return x; }
    public double getY() { return y; }
    public void setCartesian(double x, double y) {
        this.x = x;
        this.y = y;
    }
    public double getR() {
        return Math.sqrt(x*x + y*y);
    }
    public double getTheta() {
        return Math.atan2(y, x);
    }
    public void setPolar(double r, double theta) {
        this.x = r * Math.cos(theta);
        this.y = r * Math.sin(theta);
    }
}
```

#### 2. Asimetría Datos/Objetos

**Código procedural (estructuras de datos)** facilita agregar nuevas funciones sin cambiar estructuras existentes. **Código OO** facilita agregar nuevas clases sin cambiar funciones existentes.

```java
// Estilo procedural
public class Square {
    public Point topLeft;
    public double side;
}

public class Rectangle {
    public Point topLeft;
    public double height;
    public double width;
}

public class Circle {
    public Point center;
    public double radius;
}

public class Geometry {
    public final double PI = 3.141592653589793;
    
    public double area(Object shape) throws NoSuchShapeException {
        if (shape instanceof Square) {
            Square s = (Square)shape;
            return s.side * s.side;
        } else if (shape instanceof Rectangle) {
            Rectangle r = (Rectangle)shape;
            return r.height * r.width;
        } else if (shape instanceof Circle) {
            Circle c = (Circle)shape;
            return PI * c.radius * c.radius;
        }
        throw new NoSuchShapeException();
    }
}

// Estilo Orientado a Objetos
public interface Shape {
    double area();
}

public class Square implements Shape {
    private Point topLeft;
    private double side;
    
    public double area() {
        return side * side;
    }
}

public class Rectangle implements Shape {
    private Point topLeft;
    private double height;
    private double width;
    
    public double area() {
        return height * width;
    }
}

public class Circle implements Shape {
    private Point center;
    private double radius;
    private final double PI = 3.141592653589793;
    
    public double area() {
        return PI * radius * radius;
    }
}
```

#### 3. Ley de Demeter

**Un módulo no debe conocer el interior de los objetos que manipula.**

Más específicamente, un método `f` de una clase `C` solo debe llamar métodos de:
- C
- Un objeto creado por f
- Un objeto pasado como argumento a f
- Un objeto sostenido en una variable de instancia de C

```java
// ❌ Malo - viola Ley de Demeter (train wreck)
final String outputDir = ctxt.getOptions()
                             .getScratchDir()
                             .getAbsolutePath();

// ✅ Bueno - decir, no preguntar
final String outputDir = ctxt.getScratchDirectoryPath();

// O mejor aún - delegar la acción completa
BufferedOutputStream bos = ctxt.createScratchFileStream(classFileName);
```

#### 4. Objetos de transferencia de datos (DTO)

Estructuras de datos sin comportamiento.

```java
// DTO simple
public class Address {
    private String street;
    private String streetExtra;
    private String city;
    private String state;
    private String zip;
    
    public Address(String street, String streetExtra, 
                   String city, String state, String zip) {
        this.street = street;
        this.streetExtra = streetExtra;
        this.city = city;
        this.state = state;
        this.zip = zip;
    }
    
    public String getStreet() { return street; }
    public String getStreetExtra() { return streetExtra; }
    public String getCity() { return city; }
    public String getState() { return state; }
    public String getZip() { return zip; }
}
```

#### 5. Active Record

DTOs con métodos de navegación (save, find).

```java
// Active Record - estructura de datos con métodos de navegación
public class Employee {
    private String name;
    private String address;
    
    public Employee(String name, String address) {
        this.name = name;
        this.address = address;
    }
    
    public String getName() { return name; }
    public String getAddress() { return address; }
    
    // Métodos de navegación
    public void save() {
        // guardar en BD
    }
    
    public static Employee findById(int id) {
        // buscar en BD
        return null;
    }
}

// ✅ Mejor - separar lógica de negocio
public class EmployeeBusinessLogic {
    private Employee employee;
    private EmployeeRepository repository;
    
    public EmployeeBusinessLogic(Employee employee, EmployeeRepository repository) {
        this.employee = employee;
        this.repository = repository;
    }
    
    public void processPayroll() {
        // lógica de negocio aquí
    }
}
```

---

## Capítulo 7: Manejo de Errores

### 🎯 Resumen

El manejo de errores es importante, pero si oscurece la lógica, está mal. El manejo de errores es una cosa, no debe estar mezclado con la lógica normal.

### 💡 Conceptos Clave

#### 1. Usar excepciones en lugar de códigos de retorno

```java
// ❌ Malo - códigos de error
public class DeviceController {
    public void sendShutDown() {
        DeviceHandle handle = getHandle(DEV1);
        // Verificar estado del dispositivo
        if (handle != DeviceHandle.INVALID) {
            // Guardar el estado del dispositivo
            retrieveDeviceRecord(handle);
            // Si no está suspendido, apagar
            if (record.getStatus() != DEVICE_SUSPENDED) {
                pauseDevice(handle);
                clearDeviceWorkQueue(handle);
                closeDevice(handle);
            } else {
                logger.log("Device suspended. Unable to shut down");
            }
        } else {
            logger.log("Invalid handle for: " + DEV1.toString());
        }
    }
}

// ✅ Bueno - usar excepciones
public class DeviceController {
    public void sendShutDown() {
        try {
            tryToShutDown();
        } catch (DeviceShutDownError e) {
            logger.log(e);
        }
    }
    
    private void tryToShutDown() throws DeviceShutDownError {
        DeviceHandle handle = getHandle(DEV1);
        DeviceRecord record = retrieveDeviceRecord(handle);
        pauseDevice(handle);
        clearDeviceWorkQueue(handle);
        closeDevice(handle);
    }
    
    private DeviceHandle getHandle(DeviceID id) {
        // ...
        throw new DeviceShutDownError("Invalid handle for: " + id.toString());
    }
}
```

#### 2. Escribir primero try-catch-finally

Los bloques try-catch-finally definen un scope. El código en el bloque try puede fallar en cualquier punto.

```java
public List<RecordedGrip> retrieveSection(String sectionName) {
    try {
        FileInputStream stream = new FileInputStream(sectionName);
        try {
            return parseRecords(stream);
        } finally {
            stream.close();
        }
    } catch (FileNotFoundException e) {
        throw new StorageException("retrieval error", e);
    } catch (IOException e) {
        throw new StorageException("retrieval error", e);
    }
}

// Java 7+ - try-with-resources
public List<RecordedGrip> retrieveSection(String sectionName) {
    try (FileInputStream stream = new FileInputStream(sectionName)) {
        return parseRecords(stream);
    } catch (IOException e) {
        throw new StorageException("retrieval error", e);
    }
}
```

#### 3. Usar excepciones no verificadas (unchecked)

Las excepciones verificadas (checked) violan el principio Open/Closed. Cambios de bajo nivel se propagan a través de firmas.

```java
// ❌ Malo - excepción verificada que se propaga
public void method1() throws SpecificException {
    method2();
}

public void method2() throws SpecificException {
    method3();
}

public void method3() throws SpecificException {
    // Si esto cambia, todas las firmas superiores deben cambiar
}

// ✅ Bueno - usar excepciones no verificadas
public void method1() {
    try {
        method2();
    } catch (RuntimeException e) {
        handleError(e);
    }
}

public void method2() {
    method3();
}

public void method3() {
    if (error) {
        throw new IllegalStateException("Error en operación");
    }
}
```

#### 4. Proveer contexto con excepciones

Crear mensajes informativos con suficiente información para determinar el origen y ubicación del error.

```java
// ❌ Malo - sin contexto
throw new Exception();

// ❌ Malo - contexto insuficiente
throw new Exception("Error");

// ✅ Bueno - contexto completo
public class InsufficientFundsException extends RuntimeException {
    private final double requiredAmount;
    private final double availableBalance;
    
    public InsufficientFundsException(String message, 
                                     double requiredAmount, 
                                     double availableBalance) {
        super(String.format("%s. Required: %.2f, Available: %.2f", 
                           message, requiredAmount, availableBalance));
        this.requiredAmount = requiredAmount;
        this.availableBalance = availableBalance;
    }
    
    public double getRequiredAmount() { return requiredAmount; }
    public double getAvailableBalance() { return availableBalance; }
}

// Uso
if (balance < amount) {
    throw new InsufficientFundsException(
        "Insufficient funds for transaction",
        amount,
        balance
    );
}
```

#### 5. Definir clases de excepción según las necesidades del llamador

```java
// ❌ Malo - demasiada duplicación en manejo de errores
ACMEPort port = new ACMEPort(12);

try {
    port.open();
} catch (DeviceResponseException e) {
    reportPortError(e);
    logger.log("Device response exception", e);
} catch (ATM1212UnlockedException e) {
    reportPortError(e);
    logger.log("Unlock exception", e);
} catch (GMXError e) {
    reportPortError(e);
    logger.log("Device response exception");
} finally {
    // ...
}

// ✅ Bueno - wrapper que simplifica
public class LocalPort {
    private ACMEPort innerPort;
    
    public LocalPort(int portNumber) {
        innerPort = new ACMEPort(portNumber);
    }
    
    public void open() {
        try {
            innerPort.open();
        } catch (DeviceResponseException e) {
            throw new PortDeviceFailure(e);
        } catch (ATM1212UnlockedException e) {
            throw new PortDeviceFailure(e);
        } catch (GMXError e) {
            throw new PortDeviceFailure(e);
        }
    }
}

// Uso simplificado
LocalPort port = new LocalPort(12);
try {
    port.open();
} catch (PortDeviceFailure e) {
    reportError(e);
    logger.log(e.getMessage(), e);
} finally {
    // ...
}
```

#### 6. Definir flujo normal

Usar el patrón SPECIAL CASE para evitar manejo de excepciones en el flujo normal.

```java
// ❌ Malo - excepción en flujo normal
try {
    MealExpenses expenses = expenseReportDAO.getMeals(employee.getID());
    total += expenses.getTotal();
} catch (MealExpensesNotFound e) {
    total += getMealPerDiem();
}

// ✅ Bueno - patrón Special Case
public class PerDiemMealExpenses implements MealExpenses {
    public int getTotal() {
        // retorna el per diem predeterminado
        return DEFAULT_MEAL_PER_DIEM;
    }
}

// En el DAO
public MealExpenses getMeals(int employeeId) {
    MealExpenses expenses = findMealExpenses(employeeId);
    if (expenses == null) {
        return new PerDiemMealExpenses();
    }
    return expenses;
}

// Uso simplificado - sin try-catch
MealExpenses expenses = expenseReportDAO.getMeals(employee.getID());
total += expenses.getTotal();
```

#### 7. No retornar null

Retornar null invita a errores de NullPointerException.

```java
// ❌ Malo - retornar null
public Employee getEmployee(int id) {
    Employee employee = database.find(id);
    if (employee != null) {
        return employee;
    }
    return null;
}

// Cliente debe verificar
Employee e = getEmployee(id);
if (e != null) {
    System.out.println(e.getName());
}

// ✅ Bueno opción 1 - usar Optional (Java 8+)
public Optional<Employee> getEmployee(int id) {
    Employee employee = database.find(id);
    return Optional.ofNullable(employee);
}

// Uso con Optional
getEmployee(id).ifPresent(e -> System.out.println(e.getName()));

// ✅ Bueno opción 2 - retornar objeto especial (Null Object Pattern)
public class NullEmployee extends Employee {
    public NullEmployee() {
        super("No Employee", "No Department");
    }
    
    @Override
    public String getName() {
        return "No Employee";
    }
    
    @Override
    public boolean isNull() {
        return true;
    }
}

public Employee getEmployee(int id) {
    Employee employee = database.find(id);
    if (employee != null) {
        return employee;
    }
    return new NullEmployee();
}

// ✅ Bueno opción 3 - retornar colección vacía
public List<Employee> getEmployees() {
    List<Employee> employees = database.findAll();
    if (employees != null) {
        return employees;
    }
    return Collections.emptyList(); // nunca retornar null
}
```

#### 8. No pasar null

Pasar null como argumento es peor que retornar null.

```java
// ❌ Malo - aceptar null
public double xProjection(Point p1, Point p2) {
    return (p2.x - p1.x) * 1.5; // ¿qué pasa si p1 o p2 es null?
}

// ✅ Bueno opción 1 - validar y lanzar excepción
public double xProjection(Point p1, Point p2) {
    if (p1 == null || p2 == null) {
        throw new InvalidArgumentException("Points cannot be null");
    }
    return (p2.x - p1.x) * 1.5;
}

// ✅ Bueno opción 2 - usar Objects.requireNonNull
public double xProjection(Point p1, Point p2) {
    Objects.requireNonNull(p1, "p1 cannot be null");
    Objects.requireNonNull(p2, "p2 cannot be null");
    return (p2.x - p1.x) * 1.5;
}

// ✅ Mejor - usar tipos no nullables (con anotaciones)
public double xProjection(@NonNull Point p1, @NonNull Point p2) {
    return (p2.x - p1.x) * 1.5;
}
```

---

## Capítulo 8: Límites

### 🎯 Resumen

Es importante manejar apropiadamente el código de terceros y las interfaces entre nuestro código y código externo. Los límites deben ser claros y controlados.

### 💡 Conceptos Clave

#### 1. Usar código de terceros

Encapsular APIs de terceros para minimizar dependencias.

```java
// ❌ Malo - exponer Map directamente en toda la aplicación
public class Example {
    private Map<String, Sensor> sensors = new HashMap<>();
    
    public Map<String, Sensor> getSensors() {
        return sensors; // expone implementación interna
    }
}

// Cliente
Map<String, Sensor> sensors = example.getSensors();
Sensor s = sensors.get(sensorId);

// ✅ Bueno - encapsular y controlar acceso
public class Sensors {
    private Map<String, Sensor> sensors = new HashMap<>();
    
    public Sensor getById(String id) {
        return sensors.get(id);
    }
    
    public void add(String id, Sensor sensor) {
        sensors.put(id, sensor);
    }
    
    public void remove(String id) {
        sensors.remove(id);
    }
    
    public List<Sensor> getAll() {
        return new ArrayList<>(sensors.values());
    }
}

// Cliente
Sensor s = sensors.getById(sensorId);
```

#### 2. Explorar y aprender límites

Escribir tests de aprendizaje para entender APIs de terceros.

```java
/**
 * Tests de aprendizaje para Log4J
 * Nos ayudan a entender cómo funciona la API
 */
public class Log4JTest {
    private Logger logger;
    
    @Before
    public void initialize() {
        logger = Logger.getLogger("logger");
        logger.removeAllAppenders();
        Logger.getRootLogger().removeAllAppenders();
    }
    
    @Test
    public void basicLogger() {
        BasicConfigurator.configure();
        logger.info("basic logger");
    }
    
    @Test
    public void addAppenderWithStream() {
        logger.addAppender(new ConsoleAppender(
            new PatternLayout("%p %t %m%n"),
            ConsoleAppender.SYSTEM_OUT));
        logger.info("appender with stream");
    }
    
    @Test
    public void addAppenderWithoutStream() {
        logger.addAppender(new ConsoleAppender(
            new PatternLayout("%p %t %m%n")));
        logger.info("appender without stream");
    }
}
```

**Beneficios de los tests de aprendizaje:**
- Documentan nuestra comprensión de la API
- Detectan cambios en versiones nuevas
- Son inversión, no costo
- Facilitan actualizar a nuevas versiones

#### 3. Usar código que no existe todavía

Definir interfaces para código que aún no está disponible.

```java
// Definir interfaz para código futuro
public interface Transmitter {
    void transmit(Frequency frequency, DataStream stream);
}

// Nuestra implementación usa la interfaz
public class CommunicationController {
    private Transmitter transmitter;
    
    public CommunicationController(Transmitter transmitter) {
        this.transmitter = transmitter;
    }
    
    public void send(Frequency frequency, DataStream stream) {
        transmitter.transmit(frequency, stream);
    }
}

// Implementación temporal para testing
public class FakeTransmitter implements Transmitter {
    @Override
    public void transmit(Frequency frequency, DataStream stream) {
        // implementación simulada
        System.out.println("Transmitting on frequency: " + frequency);
    }
}

// Cuando el código real esté disponible, usar adapter
public class TransmitterAdapter implements Transmitter {
    private RealTransmitterAPI realTransmitter;
    
    public TransmitterAdapter(RealTransmitterAPI realTransmitter) {
        this.realTransmitter = realTransmitter;
    }
    
    @Override
    public void transmit(Frequency frequency, DataStream stream) {
        // adaptar nuestra interfaz a la API real
        realTransmitter.send(
            frequency.getMegahertz(),
            stream.getData(),
            stream.getLength()
        );
    }
}
```

#### 4. Límites limpios

Los límites bien definidos facilitan el mantenimiento y testing.

```java
// ✅ Patrón Adapter para aislar API externa
public interface WeatherService {
    Temperature getCurrentTemperature(Location location);
    Forecast getForecast(Location location, int days);
}

// Implementación que adapta API externa
public class OpenWeatherAdapter implements WeatherService {
    private OpenWeatherAPI externalAPI;
    
    public OpenWeatherAdapter(OpenWeatherAPI externalAPI) {
        this.externalAPI = externalAPI;
    }
    
    @Override
    public Temperature getCurrentTemperature(Location location) {
        OpenWeatherResponse response = externalAPI.getCurrentWeather(
            location.getLatitude(),
            location.getLongitude()
        );
        return convertToTemperature(response);
    }
    
    @Override
    public Forecast getForecast(Location location, int days) {
        OpenWeatherForecast forecast = externalAPI.getForecast(
            location.getLatitude(),
            location.getLongitude(),
            days
        );
        return convertToForecast(forecast);
    }
    
    private Temperature convertToTemperature(OpenWeatherResponse response) {
        // convertir de formato externo a nuestro modelo
        return new Temperature(response.getTemp(), TemperatureUnit.CELSIUS);
    }
    
    private Forecast convertToForecast(OpenWeatherForecast forecast) {
        // convertir de formato externo a nuestro modelo
        return new Forecast(forecast.getDays());
    }
}

// Uso en nuestra aplicación
public class WeatherApp {
    private WeatherService weatherService;
    
    public WeatherApp(WeatherService weatherService) {
        this.weatherService = weatherService;
    }
    
    public void displayWeather(Location location) {
        Temperature temp = weatherService.getCurrentTemperature(location);
        System.out.println("Current temperature: " + temp);
    }
}
```

---

## Capítulo 9: Tests Unitarios

### 🎯 Resumen

Los tests unitarios mantienen el código flexible, mantenible y reutilizable. Sin tests, cada cambio es un posible bug. Con tests, el miedo a hacer cambios desaparece.

### 💡 Conceptos Clave

#### 1. Las tres leyes de TDD

1. **No escribir código de producción** hasta tener un test unitario que falle
2. **No escribir más test** del necesario para fallar (fallar al compilar es fallar)
3. **No escribir más código de producción** del necesario para pasar el test que falla

```java
// Ejemplo de ciclo TDD

// 1. Test que falla (Rojo)
@Test
public void shouldCalculateTotalPrice() {
    ShoppingCart cart = new ShoppingCart();
    cart.addItem(new Item("Book", 10.00));
    cart.addItem(new Item("Pen", 2.50));
    
    assertEquals(12.50, cart.getTotal(), 0.001);
}

// 2. Código mínimo para pasar (Verde)
public class ShoppingCart {
    private List<Item> items = new ArrayList<>();
    
    public void addItem(Item item) {
        items.add(item);
    }
    
    public double getTotal() {
        double total = 0;
        for (Item item : items) {
            total += item.getPrice();
        }
        return total;
    }
}

// 3. Refactorizar (Refactor)
public class ShoppingCart {
    private List<Item> items = new ArrayList<>();
    
    public void addItem(Item item) {
        items.add(item);
    }
    
    public double getTotal() {
        return items.stream()
                   .mapToDouble(Item::getPrice)
                   .sum();
    }
}
```

#### 2. Mantener tests limpios

Los tests deben ser tan limpios como el código de producción.

```java
// ❌ Malo - test difícil de leer
@Test
public void testGetPageHierarchyAsXml() throws Exception {
    crawler.addPage(root, PathParser.parse("PageOne"));
    crawler.addPage(root, PathParser.parse("PageOne.ChildOne"));
    crawler.addPage(root, PathParser.parse("PageTwo"));
    request.setResource("root");
    request.addInput("type", "pages");
    Responder responder = new SerializedPageResponder();
    SimpleResponse response =
        (SimpleResponse) responder.makeResponse(new FitNesseContext(root), request);
    String xml = response.getContent();
    assertEquals("text/xml", response.getContentType());
    assertSubString("<name>PageOne</name>", xml);
    assertSubString("<name>PageTwo</name>", xml);
    assertSubString("<name>ChildOne</name>", xml);
}

// ✅ Bueno - patrón Build-Operate-Check
@Test
public void testGetPageHierarchyAsXml() throws Exception {
    // Build - construir datos de test
    makePages("PageOne", "PageOne.ChildOne", "PageTwo");
    
    // Operate - ejecutar operación
    submitRequest("root", "type:pages");
    
    // Check - verificar resultado
    assertResponseIsXML();
    assertResponseContains(
        "<name>PageOne</name>",
        "<name>PageTwo</name>",
        "<name>ChildOne</name>"
    );
}

// Métodos helper que mejoran legibilidad
private void makePages(String... pageNames) {
    for (String pageName : pageNames) {
        crawler.addPage(root, PathParser.parse(pageName));
    }
}

private void submitRequest(String resource, String argument) {
    request.setResource(resource);
    request.addInput("type", "pages");
    response = responder.makeResponse(new FitNesseContext(root), request);
}

private void assertResponseIsXML() {
    assertEquals("text/xml", response.getContentType());
}

private void assertResponseContains(String... strings) {
    String xml = response.getContent();
    for (String s : strings) {
        assertSubString(s, xml);
    }
}
```

#### 3. Una aserción por test

Minimizar el número de asserts por test.

```java
// ❌ Aceptable pero no ideal - múltiples asserts
@Test
public void testGetPageHierarchy() throws Exception {
    makePages("PageOne", "PageOne.ChildOne");
    submitRequest("root", "type:pages");
    
    assertResponseIsXML();
    assertResponseContains("<name>PageOne</name>", "<name>ChildOne</name>");
}

// ✅ Mejor - un concepto por test
@Test
public void testGetPageHierarchyReturnsXML() throws Exception {
    makePages("PageOne", "PageOne.ChildOne");
    submitRequest("root", "type:pages");
    
    assertResponseIsXML();
}

@Test
public void testGetPageHierarchyContainsRightPages() throws Exception {
    makePages("PageOne", "PageOne.ChildOne");
    submitRequest("root", "type:pages");
    
    assertResponseContains("<name>PageOne</name>", "<name>ChildOne</name>");
}
```

#### 4. F.I.R.S.T - Principios de tests limpios

**F - Fast (Rápidos)**
```java
// ✅ Test rápido - no accede a BD o red
@Test
public void shouldCalculateDiscount() {
    PriceCalculator calculator = new PriceCalculator();
    double result = calculator.applyDiscount(100.0, 0.1);
    assertEquals(90.0, result, 0.001);
}
```

**I - Independent (Independientes)**
```java
// ✅ Tests independientes - cada uno con su propio setup
public class StackTest {
    private Stack<Integer> stack;
    
    @Before
    public void setUp() {
        stack = new Stack<>(); // nuevo stack para cada test
    }
    
    @Test
    public void pushMakesStackNotEmpty() {
        stack.push(1);
        assertFalse(stack.isEmpty());
    }
    
    @Test
    public void popReturnsLastElement() {
        stack.push(1);
        stack.push(2);
        assertEquals(2, (int)stack.pop());
    }
}
```

**R - Repeatable (Repetibles)**
```java
// ✅ Test repetible - no depende del ambiente
@Test
public void shouldFormatDate() {
    DateFormatter formatter = new DateFormatter("yyyy-MM-dd");
    Date date = new Date(2024, 1, 15);
    
    String result = formatter.format(date);
    
    assertEquals("2024-01-15", result);
}

// ❌ Malo - depende del tiempo actual
@Test
public void shouldReturnTodaysDate() {
    Date today = DateUtils.getToday(); // ¡depende de cuándo se ejecute!
    assertEquals("2024-01-15", today.toString());
}
```

**S - Self-Validating (Auto-validantes)**
```java
// ✅ Test auto-validante - pasa o falla claramente
@Test
public void shouldValidateEmail() {
    EmailValidator validator = new EmailValidator();
    assertTrue(validator.isValid("user@example.com"));
    assertFalse(validator.isValid("invalid-email"));
}

// ❌ Malo - requiere inspección manual
@Test
public void testEmailValidation() {
    EmailValidator validator = new EmailValidator();
    System.out.println(validator.isValid("user@example.com")); // manual!
}
```

**T - Timely (Oportunos)**
```java
// ✅ Test escrito ANTES del código de producción (TDD)

// Primero el test
@Test
public void shouldReturnEmptyListForNewUser() {
    User user = new User("John");
    List<Order> orders = user.getOrders();
    assertTrue(orders.isEmpty());
}

// Luego el código
public class User {
    private String name;
    private List<Order> orders = new ArrayList<>();
    
    public User(String name) {
        this.name = name;
    }
    
    public List<Order> getOrders() {
        return orders;
    }
}
```

#### 5. Tests como documentación

Los tests documentan cómo usar el código.

```java
public class StringCalculatorTest {
    
    @Test
    public void emptyStringShouldReturnZero() {
        StringCalculator calculator = new StringCalculator();
        assertEquals(0, calculator.add(""));
    }
    
    @Test
    public void singleNumberShouldReturnThatNumber() {
        StringCalculator calculator = new StringCalculator();
        assertEquals(5, calculator.add("5"));
    }
    
    @Test
    public void twoNumbersSeparatedByCommaShouldReturnSum() {
        StringCalculator calculator = new StringCalculator();
        assertEquals(8, calculator.add("3,5"));
    }
    
    @Test
    public void multipleNumbersShouldReturnSum() {
        StringCalculator calculator = new StringCalculator();
        assertEquals(15, calculator.add("1,2,3,4,5"));
    }
    
    @Test(expected = IllegalArgumentException.class)
    public void negativeNumberShouldThrowException() {
        StringCalculator calculator = new StringCalculator();
        calculator.add("-1,2,3");
    }
}
```

---

## Capítulo 10: Clases

### 🎯 Resumen

Las clases deben ser pequeñas. La primera regla de las clases es que deben ser pequeñas. La segunda regla es que deben ser más pequeñas que eso.

### 💡 Conceptos Clave

#### 1. Organización de clases

Orden estándar de Java:
1. Variables públicas estáticas constantes
2. Variables privadas estáticas
3. Variables de instancia privadas
4. Constructores públicos
5. Funciones públicas
6. Funciones privadas (después de la pública que las llama)

```java
public class Employee {
    // 1. Constantes públicas estáticas
    public static final int MAX_AGE = 65;
    public static final String DEFAULT_DEPARTMENT = "Unassigned";
    
    // 2. Variables privadas estáticas
    private static int employeeCount = 0;
    
    // 3. Variables de instancia privadas
    private String name;
    private int age;
    private String department;
    private double salary;
    
    // 4. Constructor
    public Employee(String name, int age, String department) {
        this.name = name;
        this.age = age;
        this.department = department;
        employeeCount++;
    }
    
    // 5. Funciones públicas
    public String getName() {
        return name;
    }
    
    public boolean isRetirementAge() {
        return age >= calculateRetirementAge();
    }
    
    public void giveRaise(double percentage) {
        salary = calculateNewSalary(percentage);
    }
    
    // 6. Funciones privadas (después de su llamada)
    private int calculateRetirementAge() {
        return MAX_AGE;
    }
    
    private double calculateNewSalary(double percentage) {
        return salary * (1 + percentage / 100);
    }
}
```

#### 2. Encapsulación

Mantener variables y funciones privadas cuando sea posible.

```java
// ❌ Malo - expone demasiado
public class Employee {
    public String name;
    public double salary;
    public int age;
}

// ✅ Bueno - encapsulación apropiada
public class Employee {
    private String name;
    private double salary;
    private int age;
    
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        if (name == null || name.trim().isEmpty()) {
            throw new IllegalArgumentException("Name cannot be empty");
        }
        this.name = name;
    }
    
    public double getSalary() {
        return salary;
    }
    
    public void giveRaise(double percentage) {
        if (percentage < 0 || percentage > 100) {
            throw new IllegalArgumentException("Invalid percentage");
        }
        salary *= (1 + percentage / 100);
    }
}
```

#### 3. Las clases deben ser pequeñas

Medidas por **responsabilidades**, no por líneas de código.

```java
// ❌ Malo - clase con múltiples responsabilidades
public class SuperDashboard extends JFrame implements MetaDataUser {
    public Component getLastFocusedComponent()
    public void setLastFocused(Component lastFocused)
    public int getMajorVersionNumber()
    public int getMinorVersionNumber()
    public int getBuildNumber()
    public void connectToDatabase()
    public void executeQuery(String sql)
    public void sendEmail(String to, String subject)
    public void generateReport()
    public void printDocument()
}

// ✅ Bueno - clases pequeñas con responsabilidades únicas
public class Dashboard extends JFrame {
    private Version version;
    private FocusManager focusManager;
    
    public Component getLastFocusedComponent() {
        return focusManager.getLastFocused();
    }
    
    public Version getVersion() {
        return version;
    }
}

public class Version {
    private int major;
    private int minor;
    private int build;
    
    public int getMajorVersionNumber() { return major; }
    public int getMinorVersionNumber() { return minor; }
    public int getBuildNumber() { return build; }
}

public class FocusManager {
    private Component lastFocused;
    
    public Component getLastFocused() {
        return lastFocused;
    }
    
    public void setLastFocused(Component component) {
        this.lastFocused = component;
    }
}
```

#### 4. Principio de Responsabilidad Única (SRP)

**Una clase debe tener una sola razón para cambiar.**

```java
// ❌ Malo - múltiples razones para cambiar
public class Employee {
    private String name;
    private double salary;
    
    // Razón 1: cambios en lógica de negocio
    public double calculatePay() {
        return salary * 1.1;
    }
    
    // Razón 2: cambios en cómo se guarda
    public void save() {
        Database.save(this);
    }
    
    // Razón 3: cambios en formato de reporte
    public String reportHours() {
        return "Hours: " + calculateHours();
    }
}

// ✅ Bueno - una responsabilidad por clase
public class Employee {
    private String name;
    private double salary;
    
    public String getName() { return name; }
    public double getSalary() { return salary; }
}

public class PayCalculator {
    public double calculatePay(Employee employee) {
        return employee.getSalary() * 1.1;
    }
}

public class EmployeeRepository {
    public void save(Employee employee) {
        Database.save(employee);
    }
}

public class HourReporter {
    public String reportHours(Employee employee) {
        return "Hours: " + calculateHours(employee);
    }
    
    private int calculateHours(Employee employee) {
        // cálculo de horas
        return 40;
    }
}
```

#### 5. Cohesión

**Las clases deben tener alta cohesión.** Las variables de instancia deben ser usadas por muchos métodos.

```java
// ✅ Alta cohesión - todos los métodos usan las variables
public class Stack {
    private int topOfStack = 0;
    private List<Integer> elements = new LinkedList<>();
    
    public int size() {
        return topOfStack;  // usa topOfStack
    }
    
    public void push(int element) {
        topOfStack++;  // usa topOfStack
        elements.add(element);  // usa elements
    }
    
    public int pop() throws PoppedWhenEmpty {
        if (topOfStack == 0)
            throw new PoppedWhenEmpty();
        int element = elements.get(--topOfStack);  // usa ambas
        elements.remove(topOfStack);  // usa ambas
        return element;
    }
}

// ❌ Baja cohesión - métodos usan diferentes conjuntos de variables
public class LowCohesion {
    private String name;
    private int age;
    private String address;
    private double salary;
    
    public String getPersonInfo() {
        return name + ", " + age;  // usa name, age
    }
    
    public String getAddressInfo() {
        return address;  // solo usa address
    }
    
    public double getSalaryInfo() {
        return salary;  // solo usa salary
    }
}

#### 6. Organizar para el cambio

Las clases deben estar abiertas a extensión pero cerradas a modificación (Principio Open/Closed).

```java
// ❌ Malo - modificar clase para agregar nuevos tipos
public class Sql {
    public Sql(String table, Column[] columns)
    public String create()
    public String insert(Object[] fields)
    public String selectAll()
    public String findByKey(String keyColumn, String keyValue)
    public String select(Column column, String pattern)
    public String select(Criteria criteria)
    public String preparedInsert()
    // más métodos cuando necesitemos nuevas funcionalidades
}

// ✅ Bueno - usar polimorfismo (Open/Closed)
public abstract class Sql {
    public Sql(String table, Column[] columns)
    abstract public String generate();
}

public class CreateSql extends Sql {
    public CreateSql(String table, Column[] columns)
    @Override 
    public String generate()
}

public class SelectSql extends Sql {
    public SelectSql(String table, Column[] columns)
    @Override 
    public String generate()
}

public class InsertSql extends Sql {
    public InsertSql(String table, Column[] columns, Object[] fields)
    @Override 
    public String generate()
    private String valuesList(Object[] fields, final Column[] columns)
}

public class SelectWithCriteriaSql extends Sql {
    public SelectWithCriteriaSql(String table, Column[] columns, Criteria criteria)
    @Override 
    public String generate()
}

public class SelectWithMatchSql extends Sql {
    public SelectWithMatchSql(String table, Column[] columns, Column column, String pattern)
    @Override 
    public String generate()
}

public class FindByKeySql extends Sql {
    public FindByKeySql(String table, Column[] columns, String keyColumn, String keyValue)
    @Override 
    public String generate()
}

public class PreparedInsertSql extends Sql {
    public PreparedInsertSql(String table, Column[] columns)
    @Override 
    public String generate()
    private String placeholderList(Column[] columns)
}

// Agregar nuevas funcionalidades sin modificar clases existentes
public class WhereClause {
    public WhereClause(String criteria)
    public String generate()
}
```

#### 7. Aislar del cambio

Las clases que dependen de detalles concretos están en riesgo cuando esos detalles cambian. Usar interfaces y clases abstractas.

```java
// ❌ Malo - acoplamiento fuerte a implementación concreta
public class Portfolio {
    private TokyoStockExchange exchange;
    
    public Portfolio() {
        this.exchange = new TokyoStockExchange();
    }
    
    public double value() {
        double value = 0.0;
        for (Stock stock : stocks) {
            value += stock.getShares() * exchange.currentPrice(stock.getSymbol());
        }
        return value;
    }
}

// ✅ Bueno - desacoplamiento mediante interfaz
public interface StockExchange {
    Money currentPrice(String symbol);
}

public class Portfolio {
    private StockExchange exchange;
    
    public Portfolio(StockExchange exchange) {
        this.exchange = exchange;
    }
    
    public Money value() {
        Money value = Money.zero();
        for (Stock stock : stocks) {
            value = value.add(
                exchange.currentPrice(stock.getSymbol())
                       .times(stock.getShares())
            );
        }
        return value;
    }
}

// Implementación real
public class TokyoStockExchange implements StockExchange {
    public Money currentPrice(String symbol) {
        // acceso real a la bolsa de Tokio
    }
}

// Test fácil con mock
public class PortfolioTest {
    private Portfolio portfolio;
    private StockExchange exchange;
    
    @Before
    public void setUp() {
        exchange = new FixedStockExchangeStub();
        portfolio = new Portfolio(exchange);
        portfolio.add(100, "MSFT");
        portfolio.add(150, "AAPL");
    }
    
    @Test
    public void shouldCalculatePortfolioValue() {
        assertEquals(Money.dollars(31250), portfolio.value());
    }
}

class FixedStockExchangeStub implements StockExchange {
    public Money currentPrice(String symbol) {
        if (symbol.equals("MSFT"))
            return Money.dollars(100);
        else if (symbol.equals("AAPL"))
            return Money.dollars(150);
        return Money.zero();
    }
}
```

---

## Capítulo 11: Sistemas

### 🎯 Resumen

La complejidad mata. Mata la productividad del desarrollador. Los sistemas limpios separan las preocupaciones de inicio de la lógica de runtime.

### 💡 Conceptos Clave

#### 1. Separar construcción de uso

La construcción de un sistema es un proceso diferente al uso. Separar el inicio del sistema de la lógica de runtime.

```java
// ❌ Malo - construcción mezclada con uso (Lazy Initialization)
public Service getService() {
    if (service == null)
        service = new MyServiceImpl(...); // construcción mezclada!
    return service;
}

// Problemas:
// - Dependencia dura de MyServiceImpl
// - No testeable
// - Se debe ejecutar este path al menos una vez

// ✅ Bueno - Separation of Concerns
// Main separado
public class Main {
    public static void main(String[] args) {
        ApplicationContext context = buildApplicationContext();
        Application app = context.getApplication();
        app.run();
    }
    
    private static ApplicationContext buildApplicationContext() {
        // Toda la construcción aquí
        Service service = new MyServiceImpl(...);
        Repository repository = new DatabaseRepository(...);
        return new ApplicationContext(service, repository);
    }
}

// Aplicación solo usa
public class Application {
    private Service service;
    private Repository repository;
    
    public Application(Service service, Repository repository) {
        this.service = service;
        this.repository = repository;
    }
    
    public void run() {
        service.doSomething();
    }
}
```

#### 2. Factories

Cuando la aplicación necesita controlar cuándo se crean objetos.

```java
// ✅ Abstract Factory Pattern
public interface LineItemFactory {
    LineItem makeLineItem(String name, double price);
}

public class LineItemFactoryImpl implements LineItemFactory {
    public LineItem makeLineItem(String name, double price) {
        return new LineItemImpl(name, price);
    }
}

public class OrderProcessor {
    private LineItemFactory lineItemFactory;
    
    public OrderProcessor(LineItemFactory lineItemFactory) {
        this.lineItemFactory = lineItemFactory;
    }
    
    public Order createOrder() {
        Order order = new Order();
        // La aplicación decide cuándo crear
        order.addItem(lineItemFactory.makeLineItem("Widget", 99.99));
        return order;
    }
}
```

#### 3. Dependency Injection

Inversión de Control (IoC) para separar construcción de uso.

```java
// ❌ Malo - creación manual de dependencias
public class MyApp {
    private EmailService emailService;
    private UserRepository userRepository;
    
    public MyApp() {
        this.emailService = new GmailService(); // acoplamiento!
        this.userRepository = new DatabaseUserRepository(); // acoplamiento!
    }
    
    public void registerUser(User user) {
        userRepository.save(user);
        emailService.sendWelcomeEmail(user);
    }
}

// ✅ Bueno - Dependency Injection
public class MyApp {
    private EmailService emailService;
    private UserRepository userRepository;
    
    // Constructor Injection
    public MyApp(EmailService emailService, UserRepository userRepository) {
        this.emailService = emailService;
        this.userRepository = userRepository;
    }
    
    public void registerUser(User user) {
        userRepository.save(user);
        emailService.sendWelcomeEmail(user);
    }
}

// Configuración (puede ser manual o framework)
public class AppConfig {
    public EmailService emailService() {
        return new GmailService();
    }
    
    public UserRepository userRepository() {
        return new DatabaseUserRepository(dataSource());
    }
    
    public MyApp myApp() {
        return new MyApp(emailService(), userRepository());
    }
    
    public DataSource dataSource() {
        // configuración de datasource
        return new DataSource();
    }
}

// Main
public class Main {
    public static void main(String[] args) {
        AppConfig config = new AppConfig();
        MyApp app = config.myApp();
        app.registerUser(new User("John"));
    }
}
```

#### 4. Escalamiento

Los sistemas deben crecer incrementalmente. No construir todo desde el principio.

```java
// ✅ Principio: "An optimal system architecture consists of 
// modularized domains of concern, each of which is implemented 
// with Plain Old Java Objects"

// Comenzar simple
public class BankService {
    private AccountRepository accountRepository;
    
    public BankService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }
    
    public void transfer(String fromId, String toId, Money amount) {
        Account from = accountRepository.findById(fromId);
        Account to = accountRepository.findById(toId);
        
        from.debit(amount);
        to.credit(amount);
        
        accountRepository.save(from);
        accountRepository.save(to);
    }
}

// Agregar transacciones con aspectos (cuando sea necesario)
@Transactional
public class BankService {
    private AccountRepository accountRepository;
    
    public BankService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }
    
    @Transactional(rollbackFor = Exception.class)
    public void transfer(String fromId, String toId, Money amount) {
        Account from = accountRepository.findById(fromId);
        Account to = accountRepository.findById(toId);
        
        from.debit(amount);
        to.credit(amount);
        
        accountRepository.save(from);
        accountRepository.save(to);
    }
}

// La anotación @Transactional maneja el aspecto transaccional
// sin contaminar la lógica de negocio
```

#### 5. Optimizar la toma de decisiones

Postponer decisiones hasta el último momento responsable. Dar poder a quienes tienen más información.

```java
// ❌ Malo - decisión prematura en el diseño
public class ReportGenerator {
    private PDFFormatter formatter = new PDFFormatter(); // decisión temprana
    
    public void generate(Report report) {
        String formatted = formatter.format(report);
        save(formatted);
    }
}

// ✅ Bueno - decisión retrasada
public interface ReportFormatter {
    String format(Report report);
}

public class ReportGenerator {
    private ReportFormatter formatter;
    
    public ReportGenerator(ReportFormatter formatter) {
        this.formatter = formatter;
    }
    
    public void generate(Report report) {
        String formatted = formatter.format(report);
        save(formatted);
    }
}

// Decisión tomada en configuración, no en código
public class ReportConfig {
    public ReportGenerator reportGenerator() {
        String format = System.getProperty("report.format", "pdf");
        ReportFormatter formatter;
        
        switch(format) {
            case "pdf":
                formatter = new PDFFormatter();
                break;
            case "html":
                formatter = new HTMLFormatter();
                break;
            case "excel":
                formatter = new ExcelFormatter();
                break;
            default:
                formatter = new PDFFormatter();
        }
        
        return new ReportGenerator(formatter);
    }
}
```

#### 6. Usar estándares cuando agreguen valor

```java
// ✅ Usar estándares apropiados
// Ejemplo con JPA (estándar Java)
@Entity
@Table(name = "employees")
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(nullable = false)
    private String email;
    
    @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;
    
    // getters, setters
}

// Repository estándar
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    List<Employee> findByDepartment(Department department);
    Optional<Employee> findByEmail(String email);
}
```

#### 7. Los sistemas necesitan lenguajes específicos de dominio (DSL)

```java
// Ejemplo de DSL interno en Java para construcción de objetos
// Builder pattern como DSL

// ✅ DSL para construcción fluida
public class Employee {
    private String name;
    private String email;
    private int age;
    private Department department;
    private double salary;
    
    private Employee() {}
    
    public static class Builder {
        private Employee employee = new Employee();
        
        public Builder name(String name) {
            employee.name = name;
            return this;
        }
        
        public Builder email(String email) {
            employee.email = email;
            return this;
        }
        
        public Builder age(int age) {
            employee.age = age;
            return this;
        }
        
        public Builder inDepartment(Department department) {
            employee.department = department;
            return this;
        }
        
        public Builder withSalary(double salary) {
            employee.salary = salary;
            return this;
        }
        
        public Employee build() {
            validate();
            return employee;
        }
        
        private void validate() {
            if (employee.name == null || employee.email == null) {
                throw new IllegalStateException("Name and email are required");
            }
        }
    }
    
    public static Builder builder() {
        return new Builder();
    }
}

// Uso del DSL - lectura natural
Employee employee = Employee.builder()
    .name("John Doe")
    .email("john@example.com")
    .age(30)
    .inDepartment(engineering)
    .withSalary(75000.00)
    .build();
```

---

## Capítulo 12: Emergencia

### 🎯 Resumen

El diseño simple emerge siguiendo cuatro reglas. Un diseño es "simple" si sigue estas reglas en orden de importancia.

### 💡 Las Cuatro Reglas del Diseño Simple

#### 1. Ejecuta todos los tests

El sistema debe ser verificable. Un sistema que no se puede verificar no se debe desplegar.

```java
// ✅ Diseño testeable facilita buenos principios
public class TemperatureController {
    private final TemperatureSensor sensor;
    private final Alarm alarm;
    
    // Inyección de dependencias hace el código testeable
    public TemperatureController(TemperatureSensor sensor, Alarm alarm) {
        this.sensor = sensor;
        this.alarm = alarm;
    }
    
    public void checkTemperature() {
        double temperature = sensor.read();
        if (temperature > 100) {
            alarm.trigger("Temperature too high: " + temperature);
        }
    }
}

// Test fácil con mocks
@Test
public void shouldTriggerAlarmWhenTemperatureTooHigh() {
    // Arrange
    TemperatureSensor mockSensor = mock(TemperatureSensor.class);
    Alarm mockAlarm = mock(Alarm.class);
    when(mockSensor.read()).thenReturn(105.0);
    
    TemperatureController controller = 
        new TemperatureController(mockSensor, mockAlarm);
    
    // Act
    controller.checkTemperature();
    
    // Assert
    verify(mockAlarm).trigger("Temperature too high: 105.0");
}

@Test
public void shouldNotTriggerAlarmWhenTemperatureNormal() {
    TemperatureSensor mockSensor = mock(TemperatureSensor.class);
    Alarm mockAlarm = mock(Alarm.class);
    when(mockSensor.read()).thenReturn(75.0);
    
    TemperatureController controller = 
        new TemperatureController(mockSensor, mockAlarm);
    
    controller.checkTemperature();
    
    verify(mockAlarm, never()).trigger(anyString());
}
```

#### 2. Sin duplicación

La duplicación es el enemigo de un sistema bien diseñado. Representa trabajo adicional, riesgo adicional y complejidad innecesaria.

```java
// ❌ Malo - código duplicado
public class Employee {
    public Money calculatePay() {
        Money regularPay = calculateRegularHours() * getRegularRate();
        Money overtimePay = calculateOvertimeHours() * getOvertimeRate();
        Money bonus = calculateBonus();
        return regularPay.add(overtimePay).add(bonus);
    }
    
    public Money calculateTax() {
        Money regularPay = calculateRegularHours() * getRegularRate();
        Money overtimePay = calculateOvertimeHours() * getOvertimeRate();
        Money bonus = calculateBonus();
        Money totalPay = regularPay.add(overtimePay).add(bonus);
        return totalPay.multiply(TAX_RATE);
    }
    
    public Money calculateDeductions() {
        Money regularPay = calculateRegularHours() * getRegularRate();
        Money overtimePay = calculateOvertimeHours() * getOvertimeRate();
        Money bonus = calculateBonus();
        Money totalPay = regularPay.add(overtimePay).add(bonus);
        return totalPay.multiply(DEDUCTION_RATE);
    }
}

// ✅ Bueno - eliminar duplicación con Template Method
public class Employee {
    public Money calculatePay() {
        return calculateTotalPay();
    }
    
    public Money calculateTax() {
        return calculateTotalPay().multiply(TAX_RATE);
    }
    
    public Money calculateDeductions() {
        return calculateTotalPay().multiply(DEDUCTION_RATE);
    }
    
    // Método extraído - elimina duplicación
    private Money calculateTotalPay() {
        Money regularPay = calculateRegularHours().multiply(getRegularRate());
        Money overtimePay = calculateOvertimeHours().multiply(getOvertimeRate());
        Money bonus = calculateBonus();
        return regularPay.add(overtimePay).add(bonus);
    }
    
    private Money calculateRegularHours() { /* ... */ }
    private Money calculateOvertimeHours() { /* ... */ }
    private Money getRegularRate() { /* ... */ }
    private Money getOvertimeRate() { /* ... */ }
    private Money calculateBonus() { /* ... */ }
}
```

**Otro ejemplo de eliminación de duplicación:**

```java
// ❌ Malo - duplicación en Collection
public class SomeClass {
    public void doSomething() {
        List<String> names = new ArrayList<>();
        for (String name : nameList) {
            if (name.startsWith("A")) {
                names.add(name);
            }
        }
        // usar names
    }
    
    public void doSomethingElse() {
        List<String> names = new ArrayList<>();
        for (String name : nameList) {
            if (name.startsWith("B")) {
                names.add(name);
            }
        }
        // usar names
    }
}

// ✅ Bueno - extraer duplicación
public class SomeClass {
    public void doSomething() {
        List<String> names = filterByPrefix(nameList, "A");
        // usar names
    }
    
    public void doSomethingElse() {
        List<String> names = filterByPrefix(nameList, "B");
        // usar names
    }
    
    private List<String> filterByPrefix(List<String> list, String prefix) {
        List<String> result = new ArrayList<>();
        for (String item : list) {
            if (item.startsWith(prefix)) {
                result.add(item);
            }
        }
        return result;
    }
}

// ✅ Mejor aún - usar streams (Java 8+)
public class SomeClass {
    public void doSomething() {
        List<String> names = filterByPrefix(nameList, "A");
    }
    
    public void doSomethingElse() {
        List<String> names = filterByPrefix(nameList, "B");
    }
    
    private List<String> filterByPrefix(List<String> list, String prefix) {
        return list.stream()
                   .filter(name -> name.startsWith(prefix))
                   .collect(Collectors.toList());
    }
}
```

#### 3. Expresividad

El código debe expresar claramente la intención del programador.

```java
// ❌ Malo - no expresivo
public class X {
    private int d;
    
    public void z(int y) {
        if (y > 0 && y < 100 && y % 2 == 0) {
            d = y * 2;
        }
    }
    
    public int q() {
        return d / 2;
    }
}

// ✅ Bueno - expresivo y claro
public class DiscountCalculator {
    private int totalDiscount;
    
    public void applyDiscount(int customerAge) {
        if (isEligibleForSeniorDiscount(customerAge)) {
            totalDiscount = calculateSeniorDiscount(customerAge);
        }
    }
    
    private boolean isEligibleForSeniorDiscount(int age) {
        return isSenior(age) && 
               isValidAge(age) && 
               isEvenAge(age);
    }
    
    private boolean isSenior(int age) {
        return age > 0 && age < 100;
    }
    
    private boolean isValidAge(int age) {
        return age > 0;
    }
    
    private boolean isEvenAge(int age) {
        return age % 2 == 0;
    }
    
    private int calculateSeniorDiscount(int age) {
        return age * 2;
    }
    
    public int getDiscountPercentage() {
        return totalDiscount / 2;
    }
}
```

**Mejorar expresividad con buenos nombres y funciones pequeñas:**

```java
// ❌ Malo
public void processData(int[] data) {
    int sum = 0;
    for (int i = 0; i < data.length; i++) {
        if (data[i] > 0) {
            sum += data[i];
        }
    }
    double avg = sum / data.length;
    if (avg > 50) {
        System.out.println("High");
    } else {
        System.out.println("Low");
    }
}

// ✅ Bueno - expresivo
public void analyzeAndReportSalesData(int[] dailySales) {
    int totalPositiveSales = sumPositiveSales(dailySales);
    double averageSales = calculateAverage(totalPositiveSales, dailySales.length);
    reportSalesLevel(averageSales);
}

private int sumPositiveSales(int[] sales) {
    int sum = 0;
    for (int sale : sales) {
        if (isPositiveSale(sale)) {
            sum += sale;
        }
    }
    return sum;
}

private boolean isPositiveSale(int sale) {
    return sale > 0;
}

private double calculateAverage(int total, int count) {
    return (double) total / count;
}

private void reportSalesLevel(double average) {
    if (isHighSales(average)) {
        reportHighSales();
    } else {
        reportLowSales();
    }
}

private boolean isHighSales(double average) {
    return average > 50;
}

private void reportHighSales() {
    System.out.println("High sales performance");
}

private void reportLowSales() {
    System.out.println("Low sales performance");
}
```

**Usar patrones de diseño estándar:**

```java
// ✅ Expresivo - usa patrón conocido (Strategy)
public interface PaymentStrategy {
    void pay(double amount);
}

public class CreditCardStrategy implements PaymentStrategy {
    private String cardNumber;
    
    public CreditCardStrategy(String cardNumber) {
        this.cardNumber = cardNumber;
    }
    
    @Override
    public void pay(double amount) {
        System.out.println("Paid " + amount + " using Credit Card");
    }
}

public class PayPalStrategy implements PaymentStrategy {
    private String email;
    
    public PayPalStrategy(String email) {
        this.email = email;
    }
    
    @Override
    public void pay(double amount) {
        System.out.println("Paid " + amount + " using PayPal");
    }
}

public class ShoppingCart {
    private PaymentStrategy paymentStrategy;
    
    public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }
    
    public void checkout(double amount) {
        paymentStrategy.pay(amount);
    }
}

// Uso claro y expresivo
ShoppingCart cart = new ShoppingCart();
cart.setPaymentStrategy(new CreditCardStrategy("1234-5678-9012-3456"));
cart.checkout(100.00);
```

#### 4. Minimizar clases y métodos

Mientras mantienes tests, eliminas duplicación y mejoras expresividad, **no crees demasiadas clases pequeñas**.

```java
// ❌ Malo - sobre-ingeniería
public interface EmployeeFactory { }
public interface EmployeeFactoryProvider { }
public class EmployeeFactoryProviderImpl implements EmployeeFactoryProvider { }
public class EmployeeFactoryImpl implements EmployeeFactory { }
public interface EmployeeValidator { }
public class EmployeeValidatorImpl implements EmployeeValidator { }
public interface EmployeeBuilder { }
public class EmployeeBuilderImpl implements EmployeeBuilder { }

// ✅ Bueno - simplicidad pragmática
public class EmployeeFactory {
    public Employee createEmployee(String name, String email) {
        validateEmployee(name, email);
        return buildEmployee(name, email);
    }
    
    private void validateEmployee(String name, String email) {
        if (name == null || email == null) {
            throw new IllegalArgumentException("Name and email required");
        }
    }
    
    private Employee buildEmployee(String name, String email) {
        return new Employee(name, email);
    }
}
```

**Balance entre principios:**

```java
// Encontrar el balance correcto

// ❌ Muy simple - viola SRP
public class UserService {
    public void createUser(User user) {
        validate(user);
        saveToDatabase(user);
        sendEmail(user);
        logActivity(user);
        updateCache(user);
    }
}

// ❌ Muy complejo - demasiadas clases
public interface UserValidator { }
public class UserValidatorImpl implements UserValidator { }
public interface UserPersister { }
public class UserPersisterImpl implements UserPersister { }
public interface UserNotifier { }
public class UserNotifierImpl implements UserNotifier { }
public interface UserLogger { }
public class UserLoggerImpl implements UserLogger { }
public interface CacheUpdater { }
public class CacheUpdaterImpl implements CacheUpdater { }

// ✅ Balance correcto - suficientes abstracciones
public class UserService {
    private UserRepository repository;
    private EmailService emailService;
    private AuditService auditService;
    
    public UserService(UserRepository repository, 
                      EmailService emailService,
                      AuditService auditService) {
        this.repository = repository;
        this.emailService = emailService;
        this.auditService = auditService;
    }
    
    public void createUser(User user) {
        validateUser(user);
        repository.save(user);
        emailService.sendWelcomeEmail(user);
        auditService.logUserCreation(user);
    }
    
    private void validateUser(User user) {
        if (user == null || user.getEmail() == null) {
            throw new IllegalArgumentException("Invalid user");
        }
    }
}
```

---

## 📚 Conclusión

Clean Code es sobre **cuidar tu código** y tener **orgullo de artesano** en tu trabajo. Los principios en este libro son:

### 🎯 Principios Clave para Recordar

1. **Nombres significativos** - El código debe leerse como prosa
2. **Funciones pequeñas** - Haz una cosa y hazla bien
3. **Comentarios mínimos** - El código debe ser autoexplicativo
4. **Formato consistente** - Facilita la lectura
5. **Objetos y estructuras** - Conoce la diferencia
6. **Manejo de errores** - No oscurezcas la lógica
7. **Tests** - Son tan importantes como el código de producción
8. **Clases cohesivas** - Una responsabilidad por clase
9. **Sistemas desacoplados** - Separa construcción de uso
10. **Diseño simple** - Sigue las cuatro reglas

### 💪 Regla del Boy Scout

> "Deja el código más limpio de lo que lo encontraste"

El código limpio no se escribe de una sola vez. Es el resultado de **refactorización constante** y **cuidado continuo**.

### 📖 Recursos Adicionales

- **Libro**: Clean Code - Robert C. Martin
- **Libro**: The Clean Coder - Robert C. Martin  
- **Libro**: Refactoring - Martin Fowler
- **Principios SOLID**: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion

---

## 🤝 Contribuir

Si encuentras errores o quieres agregar más ejemplos, ¡las contribuciones son bienvenidas!

## 📄 Licencia

Este documento es un resumen educativo del libro "Clean Code" de Robert C. Martin. 
Se recomienda comprar y leer el libro original para una comprensión completa.

---

**Hecho con ❤️ para desarrolladores que se preocupan por su código**