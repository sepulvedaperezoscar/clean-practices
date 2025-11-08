# CLEAN ARCHITECTURE

## Principios y Prácticas del libro de Robert C. Martin (Uncle Bob)

---

## 📑 Tabla de Contenidos

- [Introducción](#introducción)
- [Principios Fundamentales](#principios-fundamentales)
- [La Regla de Dependencia](#la-regla-de-dependencia)
- [Capas de Clean Architecture](#capas-de-clean-architecture)
- [Principios SOLID](#principios-solid)
- [Componentes](#componentes)
- [Boundaries (Límites)](#boundaries-límites)
- [Casos de Uso](#casos-de-uso)
- [Testing](#testing)
- [Antipatrones](#antipatrones)
- [Mejores Prácticas](#mejores-prácticas)

---

## Introducción

### ¿Qué es Clean Architecture?

Clean Architecture es un conjunto de principios organizacionales para el diseño de software que busca crear sistemas que sean:

- ✅ **Independientes de frameworks**: No estás casado con una biblioteca o framework específico
- ✅ **Testeables**: Las reglas de negocio pueden probarse sin UI, base de datos, servidor web o cualquier elemento externo
- ✅ **Independientes de la UI**: La interfaz de usuario puede cambiar fácilmente sin afectar el resto del sistema
- ✅ **Independientes de la base de datos**: Puedes cambiar de Oracle a SQL Server, de Mongo a Neo4j, sin afectar las reglas de negocio
- ✅ **Independientes de cualquier agente externo**: Las reglas de negocio simplemente no saben nada del mundo exterior

### El Objetivo Principal

> "El objetivo de la arquitectura de software es minimizar los recursos humanos necesarios para construir y mantener el sistema requerido"

Una buena arquitectura hace que el sistema sea:
- Fácil de entender
- Fácil de desarrollar
- Fácil de mantener
- Fácil de desplegar

---

## Principios Fundamentales

### 1. Separación de Responsabilidades

Cada módulo o clase debe tener una única razón para cambiar.

**❌ Malo:**
```java
public class UserManager {
    public void createUser(UserData data) {
        // Valida datos
        if (!isValidEmail(data.getEmail())) {
            throw new IllegalArgumentException("Email inválido");
        }
        
        // Guarda en base de datos
        Connection conn = DriverManager.getConnection("jdbc:mysql://localhost/db");
        PreparedStatement stmt = conn.prepareStatement(
            "INSERT INTO users (name, email) VALUES (?, ?)"
        );
        stmt.setString(1, data.getName());
        stmt.setString(2, data.getEmail());
        stmt.executeUpdate();
        
        // Envía email
        Session session = Session.getInstance(props);
        MimeMessage message = new MimeMessage(session);
        message.setFrom(new InternetAddress("noreply@app.com"));
        message.addRecipient(Message.RecipientType.TO, 
            new InternetAddress(data.getEmail()));
        message.setSubject("Bienvenido!");
        Transport.send(message);
    }
}
```

**✅ Bueno:**
```java
// Entidad de dominio
public class User {
    private final String name;
    private final String email;
    
    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }
    
    public String getName() { return name; }
    public String getEmail() { return email; }
}

// Validación
public class UserValidator {
    public void validate(User user) {
        if (!isValidEmail(user.getEmail())) {
            throw new ValidationException("Email inválido");
        }
    }
    
    private boolean isValidEmail(String email) {
        return email != null && email.contains("@");
    }
}

// Persistencia
public interface UserRepository {
    void save(User user);
}

// Notificaciones
public interface EmailService {
    void sendWelcomeEmail(User user);
}

// Caso de uso
public class CreateUserUseCase {
    private final UserValidator validator;
    private final UserRepository repository;
    private final EmailService emailService;
    
    public CreateUserUseCase(
        UserValidator validator,
        UserRepository repository,
        EmailService emailService
    ) {
        this.validator = validator;
        this.repository = repository;
        this.emailService = emailService;
    }
    
    public void execute(String name, String email) {
        User user = new User(name, email);
        validator.validate(user);
        repository.save(user);
        emailService.sendWelcomeEmail(user);
    }
}
```

---

## La Regla de Dependencia

> **Las dependencias del código fuente deben apuntar solo hacia adentro, hacia políticas de más alto nivel**

```
┌──────────────────────────────────────────────┐
│     Frameworks & Drivers (UI, DB, Web)      │ ← Capa más externa
├──────────────────────────────────────────────┤
│     Interface Adapters (Controllers,        │
│     Presenters, Gateways)                    │
├──────────────────────────────────────────────┤
│     Application Business Rules               │
│     (Use Cases)                              │
├──────────────────────────────────────────────┤
│     Enterprise Business Rules                │
│     (Entities)                               │ ← Capa más interna
└──────────────────────────────────────────────┘
```

**Regla de oro**: El código en un círculo interno NO debe saber nada sobre el código en los círculos externos.

**Ejemplo de violación:**
```java
// ❌ Entidad que depende de framework
public class Order {
    @Entity
    @Table(name = "orders")
    private String id;
    // La entidad de dominio conoce sobre JPA
}
```

**Ejemplo correcto:**
```java
// ✅ Entidad pura de dominio
public class Order {
    private String id;
    private List<OrderItem> items;
    // Sin dependencias externas
}

// En la capa de infraestructura
@Entity
@Table(name = "orders")
public class OrderEntity {
    // JPA solo en la capa externa
}
```

---

## Capas de Clean Architecture

### 1. Entities (Entidades)

Contienen las reglas de negocio más generales y de más alto nivel. Son objetos que encapsulan las reglas de negocio críticas de toda la empresa.

```java
public class Order {
    private final String id;
    private final List<OrderItem> items;
    private final LocalDateTime createdAt;
    private OrderStatus status;
    private BigDecimal discount;
    
    public Order(String id, List<OrderItem> items) {
        this.id = id;
        this.items = new ArrayList<>(items);
        this.createdAt = LocalDateTime.now();
        this.status = OrderStatus.PENDING;
        this.discount = BigDecimal.ZERO;
    }
    
    // Regla de negocio: Cálculo del total
    public BigDecimal calculateTotal() {
        BigDecimal subtotal = items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        
        return subtotal.subtract(discount);
    }
    
    // Regla de negocio: Transición de estados
    public void confirm() {
        if (status != OrderStatus.PENDING) {
            throw new IllegalStateException(
                "Solo se pueden confirmar órdenes pendientes"
            );
        }
        this.status = OrderStatus.CONFIRMED;
    }
    
    // Regla de negocio: Validación de cancelación
    public boolean canBeCancelled() {
        return status == OrderStatus.PENDING || 
               status == OrderStatus.CONFIRMED;
    }
    
    // Regla de negocio: Aplicar descuento
    public void applyDiscount(BigDecimal discountAmount) {
        if (discountAmount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException(
                "El descuento no puede ser negativo"
            );
        }
        
        BigDecimal maxDiscount = calculateSubtotal()
            .multiply(new BigDecimal("0.5")); // Max 50%
        
        if (discountAmount.compareTo(maxDiscount) > 0) {
            throw new IllegalArgumentException(
                "El descuento excede el máximo permitido"
            );
        }
        
        this.discount = discountAmount;
    }
    
    private BigDecimal calculateSubtotal() {
        return items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    
    // Getters
    public String getId() { return id; }
    public List<OrderItem> getItems() { return new ArrayList<>(items); }
    public OrderStatus getStatus() { return status; }
    public LocalDateTime getCreatedAt() { return createdAt; }
}

public class OrderItem {
    private final String productId;
    private final String productName;
    private final BigDecimal price;
    private final int quantity;
    
    public OrderItem(String productId, String productName, 
                     BigDecimal price, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException(
                "La cantidad debe ser positiva"
            );
        }
        this.productId = productId;
        this.productName = productName;
        this.price = price;
        this.quantity = quantity;
    }
    
    public BigDecimal getSubtotal() {
        return price.multiply(new BigDecimal(quantity));
    }
    
    // Getters
    public String getProductId() { return productId; }
    public String getProductName() { return productName; }
    public BigDecimal getPrice() { return price; }
    public int getQuantity() { return quantity; }
}

public enum OrderStatus {
    PENDING,
    CONFIRMED,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

### 2. Use Cases (Casos de Uso)

Contienen las reglas de negocio específicas de la aplicación. Orquestan el flujo de datos hacia y desde las entidades.

```java
// Input Port (Puerto de entrada)
public interface PlaceOrderUseCase {
    OrderResponse execute(PlaceOrderRequest request);
}

// Output Ports (Puertos de salida)
public interface OrderRepository {
    void save(Order order);
    Optional<Order> findById(String id);
}

public interface PaymentGateway {
    PaymentResult processPayment(Order order, PaymentMethod method);
}

public interface NotificationService {
    void notifyOrderPlaced(Order order);
}

public interface InventoryService {
    boolean reserveStock(List<OrderItem> items);
    void releaseStock(List<OrderItem> items);
}

// Request Model
public class PlaceOrderRequest {
    private final String customerId;
    private final List<OrderItemRequest> items;
    private final PaymentMethod paymentMethod;
    
    public PlaceOrderRequest(String customerId, 
                            List<OrderItemRequest> items,
                            PaymentMethod paymentMethod) {
        this.customerId = customerId;
        this.items = items;
        this.paymentMethod = paymentMethod;
    }
    
    public String getCustomerId() { return customerId; }
    public List<OrderItemRequest> getItems() { return items; }
    public PaymentMethod getPaymentMethod() { return paymentMethod; }
}

public class OrderItemRequest {
    private final String productId;
    private final int quantity;
    
    public OrderItemRequest(String productId, int quantity) {
        this.productId = productId;
        this.quantity = quantity;
    }
    
    public String getProductId() { return productId; }
    public int getQuantity() { return quantity; }
}

// Response Model
public class OrderResponse {
    private final String orderId;
    private final BigDecimal total;
    private final LocalDateTime createdAt;
    private final OrderStatus status;
    
    public OrderResponse(Order order) {
        this.orderId = order.getId();
        this.total = order.calculateTotal();
        this.createdAt = order.getCreatedAt();
        this.status = order.getStatus();
    }
    
    // Getters
    public String getOrderId() { return orderId; }
    public BigDecimal getTotal() { return total; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public OrderStatus getStatus() { return status; }
}

// Implementación del caso de uso
public class PlaceOrderUseCaseImpl implements PlaceOrderUseCase {
    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final NotificationService notificationService;
    private final InventoryService inventoryService;
    private final ProductCatalog productCatalog;
    
    public PlaceOrderUseCaseImpl(
        OrderRepository orderRepository,
        PaymentGateway paymentGateway,
        NotificationService notificationService,
        InventoryService inventoryService,
        ProductCatalog productCatalog
    ) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
        this.notificationService = notificationService;
        this.inventoryService = inventoryService;
        this.productCatalog = productCatalog;
    }
    
    @Override
    public OrderResponse execute(PlaceOrderRequest request) {
        // 1. Construir items de la orden con información del catálogo
        List<OrderItem> orderItems = buildOrderItems(request.getItems());
        
        // 2. Crear la orden
        String orderId = generateOrderId();
        Order order = new Order(orderId, orderItems);
        
        // 3. Reservar inventario
        boolean stockReserved = inventoryService.reserveStock(orderItems);
        if (!stockReserved) {
            throw new InsufficientStockException(
                "No hay suficiente stock para completar la orden"
            );
        }
        
        try {
            // 4. Procesar pago
            PaymentResult paymentResult = paymentGateway.processPayment(
                order, 
                request.getPaymentMethod()
            );
            
            if (!paymentResult.isSuccessful()) {
                inventoryService.releaseStock(orderItems);
                throw new PaymentFailedException(
                    "No se pudo procesar el pago: " + 
                    paymentResult.getErrorMessage()
                );
            }
            
            // 5. Confirmar orden
            order.confirm();
            
            // 6. Guardar orden
            orderRepository.save(order);
            
            // 7. Notificar al cliente
            notificationService.notifyOrderPlaced(order);
            
            // 8. Retornar respuesta
            return new OrderResponse(order);
            
        } catch (Exception e) {
            // En caso de error, liberar el inventario
            inventoryService.releaseStock(orderItems);
            throw e;
        }
    }
    
    private List<OrderItem> buildOrderItems(List<OrderItemRequest> itemRequests) {
        return itemRequests.stream()
            .map(this::buildOrderItem)
            .collect(Collectors.toList());
    }
    
    private OrderItem buildOrderItem(OrderItemRequest request) {
        Product product = productCatalog.findById(request.getProductId())
            .orElseThrow(() -> new ProductNotFoundException(
                "Producto no encontrado: " + request.getProductId()
            ));
        
        return new OrderItem(
            product.getId(),
            product.getName(),
            product.getPrice(),
            request.getQuantity()
        );
    }
    
    private String generateOrderId() {
        return UUID.randomUUID().toString();
    }
}
```

### 3. Interface Adapters (Adaptadores de Interfaz)

Convierten datos del formato más conveniente para los casos de uso y entidades, al formato más conveniente para agentes externos como bases de datos y web.

```java
// ========== WEB ADAPTER (Controller) ==========

@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final PlaceOrderUseCase placeOrderUseCase;
    private final GetOrderUseCase getOrderUseCase;
    
    public OrderController(
        PlaceOrderUseCase placeOrderUseCase,
        GetOrderUseCase getOrderUseCase
    ) {
        this.placeOrderUseCase = placeOrderUseCase;
        this.getOrderUseCase = getOrderUseCase;
    }
    
    @PostMapping
    public ResponseEntity<OrderDTO> placeOrder(
        @RequestBody @Valid PlaceOrderRequestDTO dto
    ) {
        PlaceOrderRequest request = OrderDTOMapper.toDomain(dto);
        OrderResponse response = placeOrderUseCase.execute(request);
        OrderDTO responseDto = OrderDTOMapper.toDTO(response);
        
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(responseDto);
    }
    
    @GetMapping("/{orderId}")
    public ResponseEntity<OrderDTO> getOrder(@PathVariable String orderId) {
        OrderResponse response = getOrderUseCase.execute(orderId);
        OrderDTO dto = OrderDTOMapper.toDTO(response);
        return ResponseEntity.ok(dto);
    }
    
    @ExceptionHandler(PaymentFailedException.class)
    public ResponseEntity<ErrorDTO> handlePaymentFailed(
        PaymentFailedException ex
    ) {
        ErrorDTO error = new ErrorDTO("PAYMENT_FAILED", ex.getMessage());
        return ResponseEntity
            .status(HttpStatus.PAYMENT_REQUIRED)
            .body(error);
    }
    
    @ExceptionHandler(InsufficientStockException.class)
    public ResponseEntity<ErrorDTO> handleInsufficientStock(
        InsufficientStockException ex
    ) {
        ErrorDTO error = new ErrorDTO("INSUFFICIENT_STOCK", ex.getMessage());
        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(error);
    }
}

// DTOs
public class PlaceOrderRequestDTO {
    @NotBlank
    private String customerId;
    
    @NotEmpty
    private List<OrderItemDTO> items;
    
    @NotNull
    private String paymentMethod;
    
    // Getters y Setters
}

public class OrderItemDTO {
    @NotBlank
    private String productId;
    
    @Min(1)
    private int quantity;
    
    // Getters y Setters
}

public class OrderDTO {
    private String orderId;
    private BigDecimal total;
    private String status;
    private LocalDateTime createdAt;
    
    // Getters y Setters
}

// Mapper
public class OrderDTOMapper {
    public static PlaceOrderRequest toDomain(PlaceOrderRequestDTO dto) {
        List<OrderItemRequest> items = dto.getItems().stream()
            .map(itemDto -> new OrderItemRequest(
                itemDto.getProductId(),
                itemDto.getQuantity()
            ))
            .collect(Collectors.toList());
        
        PaymentMethod paymentMethod = PaymentMethod.valueOf(
            dto.getPaymentMethod()
        );
        
        return new PlaceOrderRequest(
            dto.getCustomerId(),
            items,
            paymentMethod
        );
    }
    
    public static OrderDTO toDTO(OrderResponse response) {
        OrderDTO dto = new OrderDTO();
        dto.setOrderId(response.getOrderId());
        dto.setTotal(response.getTotal());
        dto.setStatus(response.getStatus().name());
        dto.setCreatedAt(response.getCreatedAt());
        return dto;
    }
}

// ========== PERSISTENCE ADAPTER (Repository Implementation) ==========

@Component
public class JpaOrderRepository implements OrderRepository {
    private final SpringDataOrderRepository springDataRepository;
    
    public JpaOrderRepository(SpringDataOrderRepository springDataRepository) {
        this.springDataRepository = springDataRepository;
    }
    
    @Override
    public void save(Order order) {
        OrderEntity entity = OrderEntityMapper.toEntity(order);
        springDataRepository.save(entity);
    }
    
    @Override
    public Optional<Order> findById(String id) {
        return springDataRepository.findById(id)
            .map(OrderEntityMapper::toDomain);
    }
}

// JPA Entity
@Entity
@Table(name = "orders")
public class OrderEntity {
    @Id
    private String id;
    
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "order_id")
    private List<OrderItemEntity> items;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Enumerated(EnumType.STRING)
    private OrderStatus status;
    
    private BigDecimal discount;
    
    // Getters y Setters
}

@Entity
@Table(name = "order_items")
public class OrderItemEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "product_id")
    private String productId;
    
    @Column(name = "product_name")
    private String productName;
    
    private BigDecimal price;
    private int quantity;
    
    // Getters y Setters
}

// Entity Mapper
public class OrderEntityMapper {
    public static OrderEntity toEntity(Order order) {
        OrderEntity entity = new OrderEntity();
        entity.setId(order.getId());
        entity.setCreatedAt(order.getCreatedAt());
        entity.setStatus(order.getStatus());
        
        List<OrderItemEntity> itemEntities = order.getItems().stream()
            .map(OrderEntityMapper::toItemEntity)
            .collect(Collectors.toList());
        entity.setItems(itemEntities);
        
        return entity;
    }
    
    public static Order toDomain(OrderEntity entity) {
        List<OrderItem> items = entity.getItems().stream()
            .map(OrderEntityMapper::toItemDomain)
            .collect(Collectors.toList());
        
        return new Order(entity.getId(), items);
    }
    
    private static OrderItemEntity toItemEntity(OrderItem item) {
        OrderItemEntity entity = new OrderItemEntity();
        entity.setProductId(item.getProductId());
        entity.setProductName(item.getProductName());
        entity.setPrice(item.getPrice());
        entity.setQuantity(item.getQuantity());
        return entity;
    }
    
    private static OrderItem toItemDomain(OrderItemEntity entity) {
        return new OrderItem(
            entity.getProductId(),
            entity.getProductName(),
            entity.getPrice(),
            entity.getQuantity()
        );
    }
}

// Spring Data Repository
public interface SpringDataOrderRepository 
    extends JpaRepository<OrderEntity, String> {
}

// ========== EXTERNAL SERVICE ADAPTER ==========

@Component
public class StripePaymentGateway implements PaymentGateway {
    private final StripeClient stripeClient;
    
    public StripePaymentGateway(StripeClient stripeClient) {
        this.stripeClient = stripeClient;
    }
    
    @Override
    public PaymentResult processPayment(Order order, PaymentMethod method) {
        try {
            StripePaymentRequest stripeRequest = new StripePaymentRequest();
            stripeRequest.setAmount(order.calculateTotal());
            stripeRequest.setCurrency("USD");
            stripeRequest.setPaymentMethod(mapPaymentMethod(method));
            
            StripePaymentResponse stripeResponse = 
                stripeClient.charge(stripeRequest);
            
            if (stripeResponse.isSuccess()) {
                return PaymentResult.success(
                    stripeResponse.getTransactionId()
                );
            } else {
                return PaymentResult.failure(
                    stripeResponse.getErrorMessage()
                );
            }
        } catch (StripeException e) {
            return PaymentResult.failure(e.getMessage());
        }
    }
    
    private String mapPaymentMethod(PaymentMethod method) {
        switch (method) {
            case CREDIT_CARD:
                return "card";
            case PAYPAL:
                return "paypal";
            default:
                throw new IllegalArgumentException(
                    "Método de pago no soportado: " + method
                );
        }
    }
}
```

### 4. Frameworks & Drivers

La capa más externa que contiene frameworks y herramientas como bases de datos, frameworks web, etc.

```java
// ========== SPRING BOOT CONFIGURATION ==========

@Configuration
public class UseCaseConfiguration {
    
    @Bean
    public PlaceOrderUseCase placeOrderUseCase(
        OrderRepository orderRepository,
        PaymentGateway paymentGateway,
        NotificationService notificationService,
        InventoryService inventoryService,
        ProductCatalog productCatalog
    ) {
        return new PlaceOrderUseCaseImpl(
            orderRepository,
            paymentGateway,
            notificationService,
            inventoryService,
            productCatalog
        );
    }
    
    @Bean
    public GetOrderUseCase getOrderUseCase(OrderRepository orderRepository) {
        return new GetOrderUseCaseImpl(orderRepository);
    }
}

@Configuration
public class PersistenceConfiguration {
    
    @Bean
    public OrderRepository orderRepository(
        SpringDataOrderRepository springDataRepository
    ) {
        return new JpaOrderRepository(springDataRepository);
    }
}

@Configuration
public class ExternalServicesConfiguration {
    
    @Bean
    public PaymentGateway paymentGateway() {
        return new StripePaymentGateway(stripeClient());
    }
    
    @Bean
    public StripeClient stripeClient() {
        return new StripeClient(stripeApiKey());
    }
    
    @Value("${stripe.api.key}")
    private String stripeApiKey;
    
    private String stripeApiKey() {
        return stripeApiKey;
    }
}

// ========== MAIN APPLICATION ==========

@SpringBootApplication
public class ECommerceApplication {
    public static void main(String[] args) {
        SpringApplication.run(ECommerceApplication.class, args);
    }
}
```

---

## Principios SOLID

### S - Single Responsibility Principle (SRP)

> "Una clase debe tener solo una razón para cambiar"

**❌ Malo:**
```java
public class Employee {
    private String name;
    private BigDecimal salary;
    
    // Razón de cambio #1: Cálculo de pago
    public Money calculatePay() {
        // Lógica de cálculo de nómina
        return new Money(salary);
    }
    
    // Razón de cambio #2: Persistencia
    public void save() {
        // Lógica de base de datos
        Connection conn = DriverManager.getConnection("...");
        // ...
    }
    
    // Razón de cambio #3: Reportes
    public String generateReport() {
        // Lógica de generación de reportes
        return "Employee Report: " + name;
    }
}
```

**✅ Bueno:**
```java
// Solo datos del dominio
public class Employee {
    private final String id;
    private final String name;
    private final BigDecimal salary;
    
    public Employee(String id, String name, BigDecimal salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }
    
    public String getId() { return id; }
    public String getName() { return name; }
    public BigDecimal getSalary() { return salary; }
}

// Responsabilidad: Cálculo de nómina
public class PayrollCalculator {
    public Money calculatePay(Employee employee) {
        BigDecimal base = employee.getSalary();
        BigDecimal taxes = calculateTaxes(base);
        return new Money(base.subtract(taxes));
    }
    
    private BigDecimal calculateTaxes(BigDecimal salary) {
        return salary.multiply(new BigDecimal("0.15"));
    }
}

// Responsabilidad: Persistencia
public class EmployeeRepository {
    private final DataSource dataSource;
    
    public EmployeeRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }
    
    public void save(Employee employee) {
        // Lógica de persistencia
    }
    
    public Optional<Employee> findById(String id) {
        // Lógica de recuperación
        return Optional.empty();
    }
}

// Responsabilidad: Generación de reportes
public class EmployeeReportGenerator {
    public String generateReport(Employee employee) {
        return String.format(
            "Employee Report\n" +
            "Name: %s\n" +
            "Salary: %s\n",
            employee.getName(),
            employee.getSalary()
        );
    }
}
```

### O - Open/Closed Principle (OCP)

> "Las entidades de software deben estar abiertas para extensión pero cerradas para modificación"

**❌ Malo:**
```java
public class DiscountCalculator {
    public BigDecimal calculateDiscount(Customer customer, BigDecimal amount) {
        if (customer.getType().equals("REGULAR")) {
            return amount.multiply(new BigDecimal("0.05"));
        } else if (customer.getType().equals("PREMIUM")) {
            return amount.multiply(new BigDecimal("0.10"));
        } else if (customer.getType().equals("VIP")) {
            return amount.multiply(new BigDecimal("0.20"));
        }
        // Agregar un nuevo tipo requiere modificar este método
        return BigDecimal.ZERO;
    }
}
```

**✅ Bueno:**
```java
// Abstracción
public interface DiscountStrategy {
    BigDecimal calculateDiscount(BigDecimal amount);
}

// Implementaciones concretas
public class RegularCustomerDiscount implements DiscountStrategy {
    @Override
    public BigDecimal calculateDiscount(BigDecimal amount) {
        return amount.multiply(new BigDecimal("0.05"));
    }
}

public class PremiumCustomerDiscount implements DiscountStrategy {
    @Override
    public BigDecimal calculateDiscount(BigDecimal amount) {
        return amount.multiply(new BigDecimal("0.10"));
    }
}

public class VIPCustomerDiscount implements DiscountStrategy {
    @Override
    public BigDecimal calculateDiscount(BigDecimal amount) {
        return amount.multiply(new BigDecimal("0.20"));
    }
}

// Nuevo tipo sin modificar código existente
public class CorporateCustomerDiscount implements DiscountStrategy {
    @Override
    public BigDecimal calculateDiscount(BigDecimal amount) {
        return amount.multiply(new BigDecimal("0.15"));
    }
}

// Calculadora cerrada para modificación
public class DiscountCalculator {
    public BigDecimal calculateDiscount(
        DiscountStrategy strategy, 
        BigDecimal amount
    ) {
        return strategy.calculateDiscount(amount);
    }
}

// Cliente
public class Customer {
    private final String id;
    private final DiscountStrategy discountStrategy;
    
    public Customer(String id, DiscountStrategy discountStrategy) {
        this.id = id;
        this.discountStrategy = discountStrategy;
    }
    
    public BigDecimal applyDiscount(BigDecimal amount) {
        DiscountCalculator calculator = new DiscountCalculator();
        return calculator.calculateDiscount(discountStrategy, amount);
    }
}
```

### L - Liskov Substitution Principle (LSP)

> "Los objetos de una clase derivada deben poder reemplazar objetos de la clase base sin alterar el correcto funcionamiento del programa"

**❌ Malo:**
```java
public class Rectangle {
    protected int width;
    protected int height;
    
    public void setWidth(int width) {
        this.width = width;
    }
    
    public void setHeight(int height) {
        this.height = height;
    }
    
    public int getArea() {
        return width * height;
    }
}

public class Square extends Rectangle {
    @Override
    public void setWidth(int width) {
        this.width = width;
        this.height = width; // Viola LSP
    }
    
    @Override
    public void setHeight(int height) {
        this.width = height;
        this.height = height; // Viola LSP
    }
}

// Problema: Este código falla con Square
public void testRectangle(Rectangle rect) {
    rect.setWidth(5);
    rect.setHeight(4);
    assert rect.getArea() == 20; // Falla si rect es Square
}
```

**✅ Bueno:**
```java
public interface Shape {
    int getArea();
}

public class Rectangle implements Shape {
    private final int width;
    private final int height;
    
    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public int getArea() {
        return width * height;
    }
    
    public int getWidth() { return width; }
    public int getHeight() { return height; }
}

public class Square implements Shape {
    private final int side;
    
    public Square(int side) {
        this.side = side;
    }
    
    @Override
    public int getArea() {
        return side * side;
    }
    
    public int getSide() { return side; }
}

// Ahora funciona correctamente con cualquier Shape
public int calculateTotalArea(List<Shape> shapes) {
    return shapes.stream()
        .mapToInt(Shape::getArea)
        .sum();
}
```

**Otro ejemplo con comportamiento:**

**❌ Malo:**
```java
public class Bird {
    public void fly() {
        System.out.println("Flying");
    }
}

public class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("Penguins can't fly");
    }
}
```

**✅ Bueno:**
```java
public interface Bird {
    void eat();
    void sleep();
}

public interface FlyingBird extends Bird {
    void fly();
}

public class Sparrow implements FlyingBird {
    @Override
    public void eat() { System.out.println("Eating"); }
    
    @Override
    public void sleep() { System.out.println("Sleeping"); }
    
    @Override
    public void fly() { System.out.println("Flying"); }
}

public class Penguin implements Bird {
    @Override
    public void eat() { System.out.println("Eating"); }
    
    @Override
    public void sleep() { System.out.println("Sleeping"); }
    
    // No implementa fly() porque no puede volar
}
```

### I - Interface Segregation Principle (ISP)

> "Los clientes no deberían estar obligados a depender de interfaces que no usan"

**❌ Malo:**
```java
public interface Worker {
    void work();
    void eat();
    void sleep();
    void attendMeeting();
    void submitReport();
}

public class HumanWorker implements Worker {
    @Override
    public void work() { /* Implementación */ }
    
    @Override
    public void eat() { /* Implementación */ }
    
    @Override
    public void sleep() { /* Implementación */ }
    
    @Override
    public void attendMeeting() { /* Implementación */ }
    
    @Override
    public void submitReport() { /* Implementación */ }
}

public class RobotWorker implements Worker {
    @Override
    public void work() { /* Implementación */ }
    
    @Override
    public void eat() { /* No necesario, pero forzado a implementar */ }
    
    @Override
    public void sleep() { /* No necesario, pero forzado a implementar */ }
    
    @Override
    public void attendMeeting() { /* No tiene sentido para un robot */ }
    
    @Override
    public void submitReport() { /* Implementación */ }
}
```

**✅ Bueno:**
```java
public interface Workable {
    void work();
}

public interface Eatable {
    void eat();
}

public interface Sleepable {
    void sleep();
}

public interface Attendable {
    void attendMeeting();
}

public interface Reportable {
    void submitReport();
}

public class HumanWorker implements Workable, Eatable, Sleepable, 
                                    Attendable, Reportable {
    @Override
    public void work() { /* Implementación */ }
    
    @Override
    public void eat() { /* Implementación */ }
    
    @Override
    public void sleep() { /* Implementación */ }
    
    @Override
    public void attendMeeting() { /* Implementación */ }
    
    @Override
    public void submitReport() { /* Implementación */ }
}

public class RobotWorker implements Workable, Reportable {
    @Override
    public void work() { /* Implementación */ }
    
    @Override
    public void submitReport() { /* Implementación */ }
    // Solo implementa lo que necesita
}
```

### D - Dependency Inversion Principle (DIP)

> "Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones. Las abstracciones no deben depender de detalles. Los detalles deben depender de abstracciones."

**❌ Malo:**
```java
// Módulo de bajo nivel
public class MySQLDatabase {
    public void connect() {
        System.out.println("Connecting to MySQL");
    }
    
    public void save(String data) {
        System.out.println("Saving to MySQL: " + data);
    }
}

// Módulo de alto nivel depende directamente del bajo nivel
public class UserService {
    private MySQLDatabase database = new MySQLDatabase();
    
    public void saveUser(String userData) {
        database.connect();
        database.save(userData);
    }
}
```

**✅ Bueno:**
```java
// Abstracción
public interface Database {
    void connect();
    void save(String data);
}

// Módulos de bajo nivel dependen de la abstracción
public class MySQLDatabase implements Database {
    @Override
    public void connect() {
        System.out.println("Connecting to MySQL");
    }
    
    @Override
    public void save(String data) {
        System.out.println("Saving to MySQL: " + data);
    }
}

public class MongoDatabase implements Database {
    @Override
    public void connect() {
        System.out.println("Connecting to MongoDB");
    }
    
    @Override
    public void save(String data) {
        System.out.println("Saving to MongoDB: " + data);
    }
}

// Módulo de alto nivel depende de la abstracción
public class UserService {
    private final Database database;
    
    public UserService(Database database) {
        this.database = database;
    }
    
    public void saveUser(String userData) {
        database.connect();
        database.save(userData);
    }
}

// Uso (inyección de dependencia)
public class Application {
    public static void main(String[] args) {
        Database database = new MySQLDatabase();
        // O: Database database = new MongoDatabase();
        
        UserService userService = new UserService(database);
        userService.saveUser("John Doe");
    }
}
```

---

## Componentes

### Principios de Cohesión de Componentes

#### REP - Reuse/Release Equivalence Principle

> "Las clases y módulos que se agrupan en un componente deben ser liberables juntos"

```java
// ✅ Buen componente: payment-processing
package com.ecommerce.payment;

public interface PaymentProcessor {
    PaymentResult process(Payment payment);
}

public class PaymentResult {
    private final boolean success;
    private final String transactionId;
    // Relacionado con procesamiento de pagos
}

public class PaymentException extends RuntimeException {
    // Relacionado con procesamiento de pagos
}

public class PaymentValidator {
    // Relacionado con procesamiento de pagos
}

// Todos estos elementos están relacionados y se liberan juntos
```

#### CCP - Common Closure Principle

> "Las clases que cambian juntas, se empaquetan juntas"

**❌ Malo:**
```java
// Componente con responsabilidades mezcladas
package com.ecommerce.user;

public class User { /* Cambia por reglas de negocio */ }
public class UserController { /* Cambia por cambios en API */ }
public class UserEntity { /* Cambia por cambios en esquema DB */ }
public class UserEmailSender { /* Cambia por cambios en email */ }
```

**✅ Bueno:**
```java
// Separado por razón de cambio
package com.ecommerce.user.domain;
public class User { /* Solo reglas de negocio */ }

package com.ecommerce.user.api;
public class UserController { /* Solo API */ }

package com.ecommerce.user.infrastructure.persistence;
public class UserEntity { /* Solo persistencia */ }

package com.ecommerce.notification;
public class UserEmailSender { /* Solo notificaciones */ }
```

#### CRP - Common Reuse Principle

> "No fuerces a los usuarios de un componente a depender de cosas que no necesitan"

**❌ Malo:**
```java
// Un componente gigante con todo
package com.ecommerce.user;

public class User { }
public class UserValidator { }
public class UserRepository { }
public class UserController { }
public class UserDTO { }
public class UserEntity { }
public class UserReportGenerator { }
public class UserExporter { }
// Si solo necesitas User, debes importar todo el componente
```

**✅ Bueno:**
```java
// Componente core (usado por todos)
package com.ecommerce.user.domain;
public class User { }

// Componente de aplicación (usado por servicios)
package com.ecommerce.user.application;
public class UserValidator { }
public interface UserRepository { }

// Componente de API (usado solo por web)
package com.ecommerce.user.api;
public class UserController { }
public class UserDTO { }

// Componente de reportes (usado solo por sistema de reportes)
package com.ecommerce.user.reports;
public class UserReportGenerator { }
public class UserExporter { }
```

### Principios de Acoplamiento de Componentes

#### ADP - Acyclic Dependencies Principle

> "No debe haber ciclos en el grafo de dependencias de componentes"

**❌ Malo:**
```java
// Ciclo de dependencias
package com.ecommerce.order;
import com.ecommerce.customer.Customer;

public class Order {
    private Customer customer;
}

package com.ecommerce.customer;
import com.ecommerce.order.Order;

public class Customer {
    private List<Order> orders; // ¡Ciclo!
}
```

**✅ Bueno - Solución 1: Inversión de dependencia:**
```java
package com.ecommerce.order;

public interface CustomerInfo {
    String getId();
    String getName();
}

public class Order {
    private CustomerInfo customer;
}

package com.ecommerce.customer;

public class Customer implements CustomerInfo {
    // No depende de Order
}
```

**✅ Bueno - Solución 2: Crear nuevo componente:**
```java
package com.ecommerce.domain;

public class Customer {
    private String id;
    private String name;
}

public class Order {
    private String customerId;
}

package com.ecommerce.aggregation;
import com.ecommerce.domain.*;

public class CustomerOrders {
    private Customer customer;
    private List<Order> orders;
}
```

#### SDP - Stable Dependencies Principle

> "Depende en la dirección de la estabilidad"

```java
// Componente estable (no cambia frecuentemente)
package com.ecommerce.core.domain;

public class Money {
    private final BigDecimal amount;
    private final Currency currency;
    // Clase fundamental, raramente cambia
}

public interface Repository<T> {
    void save(T entity);
    Optional<T> findById(String id);
    // Interfaz fundamental, raramente cambia
}

// Componente inestable (cambia frecuentemente)
package com.ecommerce.reporting;
import com.ecommerce.core.domain.Money; // ✅ Depende de estable

public class SalesReport {
    public Money calculateTotalSales() {
        // Implementación que cambia frecuentemente
    }
}

// ❌ Malo: Componente estable dependiendo de inestable
package com.ecommerce.core.domain;
import com.ecommerce.reporting.SalesReport; // ¡Mal!

public class Money {
    // No debe depender de algo que cambia frecuentemente
}
```

#### SAP - Stable Abstractions Principle

> "Un componente debe ser tan abstracto como sea estable"

```java
// Componente muy estable = Muy abstracto
package com.ecommerce.core;

public interface PaymentGateway { // Interfaz (abstracto)
    PaymentResult process(Payment payment);
}

public interface NotificationService { // Interfaz (abstracto)
    void send(Notification notification);
}

// Componente poco estable = Concreto
package com.ecommerce.infrastructure;

public class StripePaymentGateway implements PaymentGateway { // Concreto
    @Override
    public PaymentResult process(Payment payment) {
        // Implementación específica que puede cambiar
    }
}

public class EmailNotificationService implements NotificationService { // Concreto
    @Override
    public void send(Notification notification) {
        // Implementación específica que puede cambiar
    }
}
```

---

## Boundaries (Límites)

Los límites separan el software en componentes y restringen las dependencias entre ellos.

### Anatomía de un Boundary

```java
// ========== CAPA DE DOMINIO (Core) ==========
package com.ecommerce.domain;

public class Product {
    private final String id;
    private final String name;
    private final BigDecimal price;
    private int stockQuantity;
    
    public Product(String id, String name, BigDecimal price, int stockQuantity) {
        this.id = id;
        this.name = name;
        this.price = price;
        this.stockQuantity = stockQuantity;
    }
    
    public boolean isAvailable() {
        return stockQuantity > 0;
    }
    
    public void reduceStock(int quantity) {
        if (quantity > stockQuantity) {
            throw new InsufficientStockException(
                "No hay suficiente stock disponible"
            );
        }
        this.stockQuantity -= quantity;
    }
    
    // Getters
    public String getId() { return id; }
    public String getName() { return name; }
    public BigDecimal getPrice() { return price; }
    public int getStockQuantity() { return stockQuantity; }
}

// ========== CAPA DE APLICACIÓN (Use Cases) ==========
package com.ecommerce.application;

// Puerto de salida (Output Port)
public interface ProductRepository {
    Optional<Product> findById(String id);
    void save(Product product);
    List<Product> findAll();
}

// Puerto de entrada (Input Port)
public interface GetProductUseCase {
    ProductResponse execute(String productId);
}

// Implementación del caso de uso
public class GetProductUseCaseImpl implements GetProductUseCase {
    private final ProductRepository productRepository;
    
    public GetProductUseCaseImpl(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }
    
    @Override
    public ProductResponse execute(String productId) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ProductNotFoundException(
                "Producto no encontrado: " + productId
            ));
        
        return new ProductResponse(product);
    }
}

public class ProductResponse {
    private final String id;
    private final String name;
    private final BigDecimal price;
    private final boolean available;
    
    public ProductResponse(Product product) {
        this.id = product.getId();
        this.name = product.getName();
        this.price = product.getPrice();
        this.available = product.isAvailable();
    }
    
    // Getters
}

// ========== CAPA DE ADAPTADORES (Implementaciones) ==========
package com.ecommerce.infrastructure.persistence;

// Implementación del puerto de salida
public class JpaProductRepository implements ProductRepository {
    private final SpringDataProductRepository springDataRepository;
    
    public JpaProductRepository(SpringDataProductRepository springDataRepository) {
        this.springDataRepository = springDataRepository;
    }
    
    @Override
    public Optional<Product> findById(String id) {
        return springDataRepository.findById(id)
            .map(this::toDomain);
    }
    
    @Override
    public void save(Product product) {
        ProductEntity entity = toEntity(product);
        springDataRepository.save(entity);
    }
    
    @Override
    public List<Product> findAll() {
        return springDataRepository.findAll().stream()
            .map(this::toDomain)
            .collect(Collectors.toList());
    }
    
    private Product toDomain(ProductEntity entity) {
        return new Product(
            entity.getId(),
            entity.getName(),
            entity.getPrice(),
            entity.getStockQuantity()
        );
    }
    
    private ProductEntity toEntity(Product product) {
        ProductEntity entity = new ProductEntity();
        entity.setId(product.getId());
        entity.setName(product.getName());
        entity.setPrice(product.getPrice());
        entity.setStockQuantity(product.getStockQuantity());
        return entity;
    }
}

@Entity
@Table(name = "products")
class ProductEntity {
    @Id
    private String id;
    private String name;
    private BigDecimal price;
    private int stockQuantity;
    
    // Getters y Setters
}

interface SpringDataProductRepository extends JpaRepository<ProductEntity, String> {
}

// ========== CAPA DE PRESENTACIÓN ==========
package com.ecommerce.api;

@RestController
@RequestMapping("/api/products")
public class ProductController {
    private final GetProductUseCase getProductUseCase;
    
    public ProductController(GetProductUseCase getProductUseCase) {
        this.getProductUseCase = getProductUseCase;
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<ProductDTO> getProduct(@PathVariable String id) {
        ProductResponse response = getProductUseCase.execute(id);
        ProductDTO dto = toDTO(response);
        return ResponseEntity.ok(dto);
    }
    
    private ProductDTO toDTO(ProductResponse response) {
        ProductDTO dto = new ProductDTO();
        dto.setId(response.getId());
        dto.setName(response.getName());
        dto.setPrice(response.getPrice());
        dto.setAvailable(response.isAvailable());
        return dto;
    }
}

class ProductDTO {
    private String id;
    private String name;
    private BigDecimal price;
    private boolean available;
    
    // Getters y Setters
}
```

### El Patrón Plugin

```java
// ========== CORE (No depende de nada) ==========
package com.app.core;

public interface NotificationPlugin {
    void send(String recipient, String message);
    boolean supports(String channel);
}

public class NotificationService {
    private final List<NotificationPlugin> plugins;
    
    public NotificationService(List<NotificationPlugin> plugins) {
        this.plugins = plugins;
    }
    
    public void notify(String channel, String recipient, String message) {
        NotificationPlugin plugin = plugins.stream()
            .filter(p -> p.supports(channel))
            .findFirst()
            .orElseThrow(() -> new IllegalArgumentException(
                "No se encontró plugin para el canal: " + channel
            ));
        
        plugin.send(recipient, message);
    }
}

// ========== PLUGINS (Dependen del Core) ==========
package com.app.plugins;

public class EmailNotificationPlugin implements NotificationPlugin {
    private final JavaMailSender mailSender;
    
    public EmailNotificationPlugin(JavaMailSender mailSender) {
        this.mailSender = mailSender;
    }
    
    @Override
    public void send(String recipient, String message) {
        SimpleMailMessage mail = new SimpleMailMessage();
        mail.setTo(recipient);
        mail.setText(message);
        mailSender.send(mail);
    }
    
    @Override
    public boolean supports(String channel) {
        return "EMAIL".equalsIgnoreCase(channel);
    }
}

public class SmsNotificationPlugin implements NotificationPlugin {
    private final TwilioClient twilioClient;
    
    public SmsNotificationPlugin(TwilioClient twilioClient) {
        this.twilioClient = twilioClient;
    }
    
    @Override
    public void send(String recipient, String message) {
        twilioClient.sendSms(recipient, message);
    }
    
    @Override
    public boolean supports(String channel) {
        return "SMS".equalsIgnoreCase(channel);
    }
}

public class PushNotificationPlugin implements NotificationPlugin {
    private final FirebaseClient firebaseClient;
    
    public PushNotificationPlugin(FirebaseClient firebaseClient) {
        this.firebaseClient = firebaseClient;
    }
    
    @Override
    public void send(String recipient, String message) {
        firebaseClient.sendPush(recipient, message);
    }
    
    @Override
    public boolean supports(String channel) {
        return "PUSH".equalsIgnoreCase(channel);
    }
}

// ========== CONFIGURACIÓN ==========
@Configuration
public class PluginConfiguration {
    
    @Bean
    public NotificationService notificationService(
        List<NotificationPlugin> plugins
    ) {
        return new NotificationService(plugins);
    }
    
    @Bean
    public NotificationPlugin emailPlugin(JavaMailSender mailSender) {
        return new EmailNotificationPlugin(mailSender);
    }
    
    @Bean
    public NotificationPlugin smsPlugin(TwilioClient twilioClient) {
        return new SmsNotificationPlugin(twilioClient);
    }
    
    @Bean
    public NotificationPlugin pushPlugin(FirebaseClient firebaseClient) {
        return new PushNotificationPlugin(firebaseClient);
    }
}
```

---

## Casos de Uso

Los casos de uso son el corazón de la aplicación y contienen las reglas de negocio específicas de la aplicación.

### Anatomía Completa de un Caso de Uso

```java
// ========== INPUT ==========
public class RegisterUserRequest {
    private final String email;
    private final String password;
    private final String fullName;
    
    public RegisterUserRequest(String email, String password, String fullName) {
        if (email == null || email.trim().isEmpty()) {
            throw new IllegalArgumentException("Email es requerido");
        }
        if (password == null || password.length() < 8) {
            throw new IllegalArgumentException(
                "Password debe tener al menos 8 caracteres"
            );
        }
        this.email = email;
        this.password = password;
        this.fullName = fullName;
    }
    
    public String getEmail() { return email; }
    public String getPassword() { return password; }
    public String getFullName() { return fullName; }
}

// ========== OUTPUT ==========
public class RegisterUserResponse {
    private final String userId;
    private final String email;
    private final String fullName;
    private final LocalDateTime registeredAt;
    
    public RegisterUserResponse(
        String userId, 
        String email, 
        String fullName,
        LocalDateTime registeredAt
    ) {
        this.userId = userId;
        this.email = email;
        this.fullName = fullName;
        this.registeredAt = registeredAt;
    }
    
    // Getters
    public String getUserId() { return userId; }
    public String getEmail() { return email; }
    public String getFullName() { return fullName; }
    public LocalDateTime getRegisteredAt() { return registeredAt; }
}

// ========== USE CASE INTERFACE (Input Port) ==========
public interface RegisterUserUseCase {
    RegisterUserResponse execute(RegisterUserRequest request);
}

// ========== OUTPUT PORTS ==========
public interface UserRepository {
    boolean existsByEmail(String email);
    void save(User user);
    Optional<User> findById(String id);
}

public interface PasswordEncoder {
    String encode(String rawPassword);
}

public interface EmailService {
    void sendWelcomeEmail(String email, String fullName);
}

public interface EventPublisher {
    void publish(DomainEvent event);
}

// ========== DOMAIN EVENTS ==========
public class UserRegisteredEvent implements DomainEvent {
    private final String userId;
    private final String email;
    private final LocalDateTime occurredAt;
    
    public UserRegisteredEvent(String userId, String email) {
        this.userId = userId;
        this.email = email;
        this.occurredAt = LocalDateTime.now();
    }
    
    // Getters
}

// ========== USE CASE IMPLEMENTATION ==========
public class RegisterUserUseCaseImpl implements RegisterUserUseCase {
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final EmailService emailService;
    private final EventPublisher eventPublisher;
    private final IdGenerator idGenerator;
    
    public RegisterUserUseCaseImpl(
        UserRepository userRepository,
        PasswordEncoder passwordEncoder,
        EmailService emailService,
        EventPublisher eventPublisher,
        IdGenerator idGenerator
    ) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
        this.emailService = emailService;
        this.eventPublisher = eventPublisher;
        this.idGenerator = idGenerator;
    }
    
    @Override
    public RegisterUserResponse execute(RegisterUserRequest request) {
        // 1. Validar que el email no exista
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new UserAlreadyExistsException(
                "Ya existe un usuario con el email: " + request.getEmail()
            );
        }
        
        // 2. Encriptar password
        String encodedPassword = passwordEncoder.encode(request.getPassword());
        
        // 3. Crear usuario
        String userId = idGenerator.generate();
        User user = new User(
            userId,
            request.getEmail(),
            encodedPassword,
            request.getFullName()
        );
        
        // 4. Guardar usuario
        userRepository.save(user);
        
        // 5. Enviar email de bienvenida (asíncrono)
        try {
            emailService.sendWelcomeEmail(
                user.getEmail(), 
                user.getFullName()
            );
        } catch (Exception e) {
            // Log error pero no fallar el registro
            System.err.println("Error enviando email: " + e.getMessage());
        }
        
        // 6. Publicar evento de dominio
        eventPublisher.publish(
            new UserRegisteredEvent(userId, user.getEmail())
        );
        
        // 7. Retornar respuesta
        return new RegisterUserResponse(
            user.getId(),
            user.getEmail(),
            user.getFullName(),
            user.getCreatedAt()
        );
    }
}

// ========== DOMAIN ENTITY ==========
public class User {
    private final String id;
    private final String email;
    private final String passwordHash;
    private final String fullName;
    private final LocalDateTime createdAt;
    private boolean emailVerified;
    private UserStatus status;
    
    public User(String id, String email, String passwordHash, String fullName) {
        this.id = id;
        this.email = email;
        this.passwordHash = passwordHash;
        this.fullName = fullName;
        this.createdAt = LocalDateTime.now();
        this.emailVerified = false;
        this.status = UserStatus.ACTIVE;
    }
    
    public void verifyEmail() {
        this.emailVerified = true;
    }
    
    public void deactivate() {
        if (status == UserStatus.BANNED) {
            throw new IllegalStateException(
                "No se puede desactivar un usuario baneado"
            );
        }
        this.status = UserStatus.INACTIVE;
    }
    
    // Getters
    public String getId() { return id; }
    public String getEmail() { return email; }
    public String getPasswordHash() { return passwordHash; }
    public String getFullName() { return fullName; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public boolean isEmailVerified() { return emailVerified; }
    public UserStatus getStatus() { return status; }
}

public enum UserStatus {
    ACTIVE,
    INACTIVE,
    BANNED
}
```

### Request/Response Models vs Entities

**Reglas importantes:**

1. **Nunca pases entidades a través de los límites**
2. **Request/Response models son DTOs específicos del caso de uso**
3. **Las entidades permanecen en el dominio**

**❌ Malo:**
```java
// Expone la entidad del dominio
public interface CreateUserUseCase {
    User execute(User user);
}

// El controller recibe y retorna la entidad
@PostMapping("/users")
public User createUser(@RequestBody User user) {
    return createUserUseCase.execute(user);
}
```

**✅ Bueno:**
```java
// DTOs específicos del caso de uso
public interface CreateUserUseCase {
    CreateUserResponse execute(CreateUserRequest request);
}

// El controller usa DTOs
@PostMapping("/users")
public UserDTO createUser(@RequestBody CreateUserRequestDTO dto) {
    CreateUserRequest request = mapper.toRequest(dto);
    CreateUserResponse response = createUserUseCase.execute(request);
    return mapper.toDTO(response);
}
```

---

## Testing

### Testing en Clean Architecture

La Clean Architecture facilita enormemente el testing porque:
- Las dependencias apuntan hacia adentro
- Las capas externas pueden ser mockeadas
- La lógica de negocio está aislada

### Testing de Entidades (Capa de Dominio)

```java
public class OrderTest {
    
    @Test
    public void shouldCalculateTotalCorrectly() {
        // Given
        List<OrderItem> items = Arrays.asList(
            new OrderItem("prod1", "Product 1", new BigDecimal("10.00"), 2),
            new OrderItem("prod2", "Product 2", new BigDecimal("5.50"), 3)
        );
        Order order = new Order("order-123", items);
        
        // When
        BigDecimal total = order.calculateTotal();
        
        // Then
        assertEquals(new BigDecimal("36.50"), total);
    }
    
    @Test
    public void shouldApplyDiscountCorrectly() {
        // Given
        List<OrderItem> items = Arrays.asList(
            new OrderItem("prod1", "Product 1", new BigDecimal("100.00"), 1)
        );
        Order order = new Order("order-123", items);
        
        // When
        order.applyDiscount(new BigDecimal("10.00"));
        
        // Then
        assertEquals(new BigDecimal("90.00"), order.calculateTotal());
    }
    
    @Test
    public void shouldNotAllowNegativeDiscount() {
        // Given
        Order order = new Order("order-123", Collections.emptyList());
        
        // When & Then
        assertThrows(IllegalArgumentException.class, () -> {
            order.applyDiscount(new BigDecimal("-5.00"));
        });
    }
    
    @Test
    public void shouldNotAllowExcessiveDiscount() {
        // Given
        List<OrderItem> items = Arrays.asList(
            new OrderItem("prod1", "Product 1", new BigDecimal("100.00"), 1)
        );
        Order order = new Order("order-123", items);
        
        // When & Then (max discount is 50%)
        assertThrows(IllegalArgumentException.class, () -> {
            order.applyDiscount(new BigDecimal("60.00"));
        });
    }
    
    @Test
    public void shouldConfirmPendingOrder() {
        // Given
        Order order = new Order("order-123", Collections.emptyList());
        assertEquals(OrderStatus.PENDING, order.getStatus());
        
        // When
        order.confirm();
        
        // Then
        assertEquals(OrderStatus.CONFIRMED, order.getStatus());
    }
    
    @Test
    public void shouldNotConfirmAlreadyConfirmedOrder() {
        // Given
        Order order = new Order("order-123", Collections.emptyList());
        order.confirm();
        
        // When & Then
        assertThrows(IllegalStateException.class, () -> {
            order.confirm();
        });
    }
}
```

### Testing de Casos de Uso (Capa de Aplicación)

```java
public class PlaceOrderUseCaseTest {
    
    private OrderRepository orderRepository;
    private PaymentGateway paymentGateway;
    private NotificationService notificationService;
    private InventoryService inventoryService;
    private ProductCatalog productCatalog;
    private PlaceOrderUseCase useCase;
    
    @BeforeEach
    public void setup() {
        orderRepository = mock(OrderRepository.class);
        paymentGateway = mock(PaymentGateway.class);
        notificationService = mock(NotificationService.class);
        inventoryService = mock(InventoryService.class);
        productCatalog = mock(ProductCatalog.class);
        
        useCase = new PlaceOrderUseCaseImpl(
            orderRepository,
            paymentGateway,
            notificationService,
            inventoryService,
            productCatalog
        );
    }
    
    @Test
    public void shouldPlaceOrderSuccessfully() {
        // Given
        String productId = "prod-123";
        Product product = new Product(
            productId, 
            "Test Product", 
            new BigDecimal("50.00"),
            10
        );
        
        when(productCatalog.findById(productId))
            .thenReturn(Optional.of(product));
        when(inventoryService.reserveStock(any()))
            .thenReturn(true);
        when(paymentGateway.processPayment(any(), any()))
            .thenReturn(PaymentResult.success("txn-123"));
        
        List<OrderItemRequest> items = Arrays.asList(
            new OrderItemRequest(productId, 2)
        );
        PlaceOrderRequest request = new PlaceOrderRequest(
            "customer-123",
            items,
            PaymentMethod.CREDIT_CARD
        );
        
        // When
        OrderResponse response = useCase.execute(request);
        
        // Then
        assertNotNull(response);
        assertNotNull(response.getOrderId());
        assertEquals(new BigDecimal("100.00"), response.getTotal());
        assertEquals(OrderStatus.CONFIRMED, response.getStatus());
        
        verify(orderRepository).save(any(Order.class));
        verify(notificationService).notifyOrderPlaced(any(Order.class));
    }
    
    @Test
    public void shouldFailWhenProductNotFound() {
        // Given
        when(productCatalog.findById(any()))
            .thenReturn(Optional.empty());
        
        List<OrderItemRequest> items = Arrays.asList(
            new OrderItemRequest("invalid-product", 1)
        );
        PlaceOrderRequest request = new PlaceOrderRequest(
            "customer-123",
            items,
            PaymentMethod.CREDIT_CARD
        );
        
        // When & Then
        assertThrows(ProductNotFoundException.class, () -> {
            useCase.execute(request);
        });
        
        verify(orderRepository, never()).save(any());
        verify(paymentGateway, never()).processPayment(any(), any());
    }
    
    @Test
    public void shouldFailWhenInsufficientStock() {
        // Given
        Product product = new Product("prod-123", "Test", new BigDecimal("50"), 10);
        when(productCatalog.findById(any())).thenReturn(Optional.of(product));
        when(inventoryService.reserveStock(any())).thenReturn(false);
        
        PlaceOrderRequest request = new PlaceOrderRequest(
            "customer-123",
            Arrays.asList(new OrderItemRequest("prod-123", 1)),
            PaymentMethod.CREDIT_CARD
        );
        
        // When & Then
        assertThrows(InsufficientStockException.class, () -> {
            useCase.execute(request);
        });
        
        verify(paymentGateway, never()).processPayment(any(), any());
        verify(orderRepository, never()).save(any());
    }
    
    @Test
    public void shouldReleaseStockWhenPaymentFails() {
        // Given
        Product product = new Product("prod-123", "Test", new BigDecimal("50"), 10);
        List<OrderItem> orderItems = Arrays.asList(
            new OrderItem("prod-123", "Test", new BigDecimal("50"), 1)
        );
        
        when(productCatalog.findById(any())).thenReturn(Optional.of(product));
        when(inventoryService.reserveStock(any())).thenReturn(true);
        when(paymentGateway.processPayment(any(), any()))
            .thenReturn(PaymentResult.failure("Insufficient funds"));
        
        PlaceOrderRequest request = new PlaceOrderRequest(
            "customer-123",
            Arrays.asList(new OrderItemRequest("prod-123", 1)),
            PaymentMethod.CREDIT_CARD
        );
        
        // When & Then
        assertThrows(PaymentFailedException.class, () -> {
            useCase.execute(request);
        });
        
        // Verify stock was released
        verify(inventoryService).releaseStock(any());
        verify(orderRepository, never()).save(any());
    }
    
    @Test
    public void shouldNotifyCustomerAfterOrderPlaced() {
        // Given
        Product product = new Product("prod-123", "Test", new BigDecimal("50"), 10);
        when(productCatalog.findById(any())).thenReturn(Optional.of(product));
        when(inventoryService.reserveStock(any())).thenReturn(true);
        when(paymentGateway.processPayment(any(), any()))
            .thenReturn(PaymentResult.success("txn-123"));
        
        PlaceOrderRequest request = new PlaceOrderRequest(
            "customer-123",
            Arrays.asList(new OrderItemRequest("prod-123", 1)),
            PaymentMethod.CREDIT_CARD
        );
        
        // When
        useCase.execute(request);
        
        // Then
        verify(notificationService).notifyOrderPlaced(any(Order.class));
    }
}
```

### Testing de Adaptadores (Capa de Infraestructura)

```java
@SpringBootTest
@Transactional
public class JpaOrderRepositoryIntegrationTest {
    
    @Autowired
    private JpaOrderRepository orderRepository;
    
    @Autowired
    private SpringDataOrderRepository springDataRepository;
    
    @Test
    public void shouldSaveAndRetrieveOrder() {
        // Given
        List<OrderItem> items = Arrays.asList(
            new OrderItem("prod-1", "Product 1", new BigDecimal("10.00"), 2)
        );
        Order order = new Order("order-123", items);
        
        // When
        orderRepository.save(order);
        Optional<Order> retrieved = orderRepository.findById("order-123");
        
        // Then
        assertTrue(retrieved.isPresent());
        assertEquals("order-123", retrieved.get().getId());
        assertEquals(1, retrieved.get().getItems().size());
        assertEquals(new BigDecimal("20.00"), retrieved.get().calculateTotal());
    }
    
    @Test
    public void shouldReturnEmptyWhenOrderNotFound() {
        // When
        Optional<Order> result = orderRepository.findById("non-existent");
        
        // Then
        assertFalse(result.isPresent());
    }
    
    @Test
    public void shouldUpdateExistingOrder() {
        // Given
        Order order = new Order("order-123", Collections.emptyList());
        orderRepository.save(order);
        
        // When
        order.confirm();
        orderRepository.save(order);
        
        // Then
        Order retrieved = orderRepository.findById("order-123").get();
        assertEquals(OrderStatus.CONFIRMED, retrieved.getStatus());
    }
}
```

### Testing de Controllers (Capa de Presentación)

```java
@WebMvcTest(OrderController.class)
public class OrderControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private PlaceOrderUseCase placeOrderUseCase;
    
    @MockBean
    private GetOrderUseCase getOrderUseCase;
    
    @Test
    public void shouldPlaceOrderSuccessfully() throws Exception {
        // Given
        OrderResponse response = new OrderResponse(
            "order-123",
            new BigDecimal("100.00"),
            LocalDateTime.now(),
            OrderStatus.CONFIRMED
        );
        
        when(placeOrderUseCase.execute(any()))
            .thenReturn(response);
        
        String requestBody = """
            {
                "customerId": "customer-123",
                "items": [
                    {
                        "productId": "prod-123",
                        "quantity": 2
                    }
                ],
                "paymentMethod": "CREDIT_CARD"
            }
            """;
        
        // When & Then
        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(requestBody))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.orderId").value("order-123"))
            .andExpect(jsonPath("$.total").value(100.00))
            .andExpect(jsonPath("$.status").value("CONFIRMED"));
    }
    
    @Test
    public void shouldReturn400WhenRequestIsInvalid() throws Exception {
        // Given
        String invalidRequest = """
            {
                "customerId": "",
                "items": [],
                "paymentMethod": "INVALID"
            }
            """;
        
        // When & Then
        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(invalidRequest))
            .andExpect(status().isBadRequest());
    }
    
    @Test
    public void shouldReturn402WhenPaymentFails() throws Exception {
        // Given
        when(placeOrderUseCase.execute(any()))
            .thenThrow(new PaymentFailedException("Card declined"));
        
        String requestBody = """
            {
                "customerId": "customer-123",
                "items": [{"productId": "prod-123", "quantity": 1}],
                "paymentMethod": "CREDIT_CARD"
            }
            """;
        
        // When & Then
        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(requestBody))
            .andExpect(status().isPaymentRequired())
            .andExpect(jsonPath("$.code").value("PAYMENT_FAILED"));
    }
    
    @Test
    public void shouldGetOrderById() throws Exception {
        // Given
        OrderResponse response = new OrderResponse(
            "order-123",
            new BigDecimal("100.00"),
            LocalDateTime.now(),
            OrderStatus.CONFIRMED
        );
        
        when(getOrderUseCase.execute("order-123"))
            .thenReturn(response);
        
        // When & Then
        mockMvc.perform(get("/api/orders/order-123"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.orderId").value("order-123"))
            .andExpect(jsonPath("$.total").value(100.00));
    }
}
```

---

## Antipatrones

### 1. Acoplamiento a Frameworks

**❌ Malo:**
```java
// Caso de uso acoplado a Spring
@Service
@Transactional
public class CreateUserService {
    
    @Autowired
    private UserRepository repository;
    
    @Value("${app.admin.email}")
    private String adminEmail;
    
    public void execute(@Valid UserDTO dto) {
        // Lógica de negocio mezclada con anotaciones de framework
    }
}
```

**✅ Bueno:**
```java
// Caso de uso puro (sin dependencias de framework)
public class CreateUserUseCase {
    private final UserRepository repository;
    private final String adminEmail;
    
    public CreateUserUseCase(UserRepository repository, String adminEmail) {
        this.repository = repository;
        this.adminEmail = adminEmail;
    }
    
    public UserResponse execute(CreateUserRequest request) {
        // Lógica de negocio pura
        User user = new User(request.getName(), request.getEmail());
        repository.save(user);
        return new UserResponse(user);
    }
}

// Framework solo en la configuración
@Configuration
public class UseCaseConfig {
    
    @Bean
    public CreateUserUseCase createUserUseCase(
        UserRepository repository,
        @Value("${app.admin.email}") String adminEmail
    ) {
        return new CreateUserUseCase(repository, adminEmail);
    }
}
```

### 2. Entidades Anémicas

**❌ Malo:**
```java
// Entidad sin comportamiento (anémica)
public class Order {
    private String id;
    private List<OrderItem> items;
    private BigDecimal total;
    private OrderStatus status;
    
    // Solo getters y setters, sin lógica de negocio
    public String getId() { return id; }
    public void setId(String id) { this.id = id; }
    public List<OrderItem> getItems() { return items; }
    public void setItems(List<OrderItem> items) { this.items = items; }
    public BigDecimal getTotal() { return total; }
    public void setTotal(BigDecimal total) { this.total = total; }
    public OrderStatus getStatus() { return status; }
    public void setStatus(OrderStatus status) { this.status = status; }
}

// La lógica está en servicios
public class OrderService {
    public void confirmOrder(Order order) {
        if (order.getStatus() == OrderStatus.PENDING) {
            order.setStatus(OrderStatus.CONFIRMED);
        }
    }
    
    public BigDecimal calculateTotal(Order order) {
        return order.getItems().stream()
            .map(item -> item.getPrice().multiply(
                new BigDecimal(item.getQuantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

**✅ Bueno:**
```java
// Entidad rica con comportamiento
public class Order {
    private final String id;
    private final List<OrderItem> items;
    private OrderStatus status;
    
    public Order(String id, List<OrderItem> items) {
        this.id = id;
        this.items = new ArrayList<>(items);
        this.status = OrderStatus.PENDING;
    }
    
    // Lógica de negocio en la entidad
    public BigDecimal calculateTotal() {
        return items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    
    public void confirm() {
        if (status != OrderStatus.PENDING) {
            throw new IllegalStateException(
                "Solo se pueden confirmar órdenes pendientes"
            );
        }
        this.status = OrderStatus.CONFIRMED;
    }
    
    public boolean canBeCancelled() {
        return status == OrderStatus.PENDING || 
               status == OrderStatus.CONFIRMED;
    }
    
    // Getters (sin setters que rompan invariantes)
    public String getId() { return id; }
    public List<OrderItem> getItems() { return new ArrayList<>(items); }
    public OrderStatus getStatus() { return status; }
}
```

### 3. Lógica de Negocio en Controllers

**❌ Malo:**
```java
@RestController
public class OrderController {
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private ProductRepository productRepository;
    
    @PostMapping("/orders")
    public ResponseEntity<Order> createOrder(@RequestBody OrderDTO dto) {
        // ¡Lógica de negocio en el controller!
        Order order = new Order();
        order.setCustomerId(dto.getCustomerId());
        
        List<OrderItem> items = new ArrayList<>();
        BigDecimal total = BigDecimal.ZERO;
        
        for (OrderItemDTO itemDto : dto.getItems()) {
            Product product = productRepository.findById(itemDto.getProductId())
                .orElseThrow(() -> new RuntimeException("Product not found"));
            
            if (product.getStock() < itemDto.getQuantity()) {
                throw new RuntimeException("Insufficient stock");
            }
            
            OrderItem item = new OrderItem();
            item.setProductId(product.getId());
            item.setPrice(product.getPrice());
            item.setQuantity(itemDto.getQuantity());
            items.add(item);
            
            BigDecimal itemTotal = product.getPrice()
                .multiply(new BigDecimal(itemDto.getQuantity()));
            total = total.add(itemTotal);
            
            product.setStock(product.getStock() - itemDto.getQuantity());
            productRepository.save(product);
        }
        
        order.setItems(items);
        order.setTotal(total);
        order.setStatus(OrderStatus.PENDING);
        
        orderRepository.save(order);
        return ResponseEntity.ok(order);
    }
}
```

**✅ Bueno:**
```java
@RestController
public class OrderController {
    private final PlaceOrderUseCase placeOrderUseCase;
    
    public OrderController(PlaceOrderUseCase placeOrderUseCase) {
        this.placeOrderUseCase = placeOrderUseCase;
    }
    
    @PostMapping("/orders")
    public ResponseEntity<OrderDTO> createOrder(
        @RequestBody @Valid PlaceOrderRequestDTO dto
    ) {
        // Controller solo se encarga de adaptación
        PlaceOrderRequest request = mapToRequest(dto);
        OrderResponse response = placeOrderUseCase.execute(request);
        OrderDTO responseDto = mapToDTO(response);
        return ResponseEntity.ok(responseDto);
    }
    
    private PlaceOrderRequest mapToRequest(PlaceOrderRequestDTO dto) {
        List<OrderItemRequest> items = dto.getItems().stream()
            .map(item -> new OrderItemRequest(
                item.getProductId(), 
                item.getQuantity()
            ))
            .collect(Collectors.toList());
        
        return new PlaceOrderRequest(
            dto.getCustomerId(),
            items,
            PaymentMethod.valueOf(dto.getPaymentMethod())
        );
    }
    
    private OrderDTO mapToDTO(OrderResponse response) {
        OrderDTO dto = new OrderDTO();
        dto.setOrderId(response.getOrderId());
        dto.setTotal(response.getTotal());
        dto.setStatus(response.getStatus().name());
        return dto;
    }
}
```

### 4. Dependencias Circulares

**❌ Malo:**
```java
package com.app.order;
import com.app.customer.Customer;

public class Order {
    private Customer customer;
    // Order depende de Customer
}

package com.app.customer;
import com.app.order.Order;

public class Customer {
    private List<Order> orders;
    // Customer depende de Order -> ¡CICLO!
}
```

**✅ Bueno - Solución 1: Inversión de Dependencia:**
```java
package com.app.order;

public interface CustomerInfo {
    String getId();
    String getName();
}

public class Order {
    private CustomerInfo customer;
    // Order depende de abstracción
}

package com.app.customer;

public class Customer implements CustomerInfo {
    private String id;
    private String name;
    // Customer no depende de Order
    
    @Override
    public String getId() { return id; }
    
    @Override
    public String getName() { return name; }
}
```

**✅ Bueno - Solución 2: Agregar nueva abstracción:**
```java
package com.app.domain;

public class Customer {
    private String id;
    private String name;
}

public class Order {
    private String customerId; // Solo referencia por ID
    private List<OrderItem> items;
}

package com.app.application;

public class CustomerOrdersView {
    private Customer customer;
    private List<Order> orders;
    
    // Agregación en la capa de aplicación
}
```

### 5. Exponer Detalles de Implementación

**❌ Malo:**
```java
public interface UserRepository {
    // Expone que usa JPA
    EntityManager getEntityManager();
    CriteriaBuilder getCriteriaBuilder();
    
    // Expone tipos específicos de JPA
    User findByIdWithEntityGraph(String id, EntityGraph graph);
}
```

**✅ Bueno:**
```java
public interface UserRepository {
    void save(User user);
    Optional<User> findById(String id);
    Optional<User> findByEmail(String email);
    List<User> findAll();
    void delete(String id);
    boolean existsById(String id);
    
    // Solo operaciones del dominio, sin exponer implementación
}
```

### 6. God Objects / God Classes

**❌ Malo:**
```java
// Clase que hace TODO
public class OrderManager {
    public void createOrder(OrderDTO dto) { }
    public void updateOrder(String id, OrderDTO dto) { }
    public void cancelOrder(String id) { }
    public void shipOrder(String id) { }
    public void deliverOrder(String id) { }
    public List<Order> getOrdersByCustomer(String customerId) { }
    public BigDecimal calculateOrderTotal(Order order) { }
    public void sendOrderConfirmationEmail(Order order) { }
    public void processPayment(Order order) { }
    public void refundOrder(String id) { }
    public void generateInvoice(Order order) { }
    public void trackShipment(String id) { }
    // ... 50 métodos más
}
```

**✅ Bueno:**
```java
// Separado por responsabilidad
public class CreateOrderUseCase {
    public OrderResponse execute(CreateOrderRequest request) { }
}

public class CancelOrderUseCase {
    public void execute(String orderId) { }
}

public class ShipOrderUseCase {
    public void execute(String orderId, ShippingInfo info) { }
}

public class OrderQueryService {
    public List<Order> findByCustomer(String customerId) { }
}

public class OrderPaymentService {
    public PaymentResult processPayment(Order order) { }
}

public class OrderNotificationService {
    public void sendConfirmation(Order order) { }
}
```

---

## Mejores Prácticas

### 1. Screaming Architecture

> "La arquitectura debe gritar sobre qué trata el sistema, no sobre qué frameworks usa"

**❌ Malo:**
```
src/
├── controllers/
├── services/
├── repositories/
├── entities/
├── dtos/
└── config/
```

**✅ Bueno:**
```
src/
├── order/
│   ├── domain/
│   │   ├── Order.java
│   │   └── OrderItem.java
│   ├── application/
│   │   ├── PlaceOrderUseCase.java
│   │   └── CancelOrderUseCase.java
│   ├── infrastructure/
│   │   └── JpaOrderRepository.java
│   └── api/
│       └── OrderController.java
├── product/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── api/
├── customer/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── api/
└── payment/
    ├── domain/
    ├── application/
    ├── infrastructure/
    └── api/
```

### 2. Use Case per Class

Cada caso de uso debe tener su propia clase.

**❌ Malo:**
```java
public class UserService {
    public UserResponse createUser(CreateUserRequest request) { }
    public UserResponse updateUser(UpdateUserRequest request) { }
    public void deleteUser(String id) { }
    public UserResponse getUser(String id) { }
    public List<UserResponse> getAllUsers() { }
}
```

**✅ Bueno:**
```java
public class CreateUserUseCase {
    public UserResponse execute(CreateUserRequest request) { }
}

public class UpdateUserUseCase {
    public UserResponse execute(UpdateUserRequest request) { }
}

public class DeleteUserUseCase {
    public void execute(String id) { }
}

public class GetUserUseCase {
    public UserResponse execute(String id) { }
}

public class ListUsersUseCase {
    public List<UserResponse> execute(ListUsersRequest request) { }
}
```

### 3. Dependency Injection

Siempre inyecta dependencias a través del constructor.

**❌ Malo:**
```java
public class PlaceOrderUseCase {
    private OrderRepository repository = new JpaOrderRepository();
    private PaymentGateway gateway = new StripePaymentGateway();
}
```

**✅ Bueno:**
```java
public class PlaceOrderUseCase {
    private final OrderRepository repository;
    private final PaymentGateway gateway;
    
    public PlaceOrderUseCase(
        OrderRepository repository,
        PaymentGateway gateway
    ) {
        this.repository = repository;
        this.gateway = gateway;
    }
}
```

### 4. Immutable Value Objects

Los Value Objects deben ser inmutables.

**❌ Malo:**
```java
public class Money {
    private BigDecimal amount;
    private String currency;
    
    public void setAmount(BigDecimal amount) {
        this.amount = amount;
    }
    
    public void setCurrency(String currency) {
        this.currency = currency;
    }
}
```

**✅ Bueno:**
```java
public class Money {
    private final BigDecimal amount;
    private final String currency;
    
    public Money(BigDecimal amount, String currency) {
        if (amount == null || amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException(
                "El monto debe ser mayor o igual a cero"
            );
        }
        if (currency == null || currency.trim().isEmpty()) {
            throw new IllegalArgumentException("La moneda es requerida");
        }
        this.amount = amount;
        this.currency = currency;
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException(
                "No se pueden sumar montos de diferentes monedas"
            );
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
    
    public BigDecimal getAmount() { return amount; }
    public String getCurrency() { return currency; }
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Money money = (Money) o;
        return amount.compareTo(money.amount) == 0 && 
               currency.equals(money.currency);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(amount, currency);
    }
}
```

### 5. Domain Events

Usa eventos de dominio para comunicación entre agregados.

```java
// Evento de dominio
public class OrderPlacedEvent implements DomainEvent {
    private final String orderId;
    private final String customerId;
    private final BigDecimal total;
    private final LocalDateTime occurredAt;
    
    public OrderPlacedEvent(String orderId, String customerId, BigDecimal total) {
        this.orderId = orderId;
        this.customerId = customerId;
        this.total = total;
        this.occurredAt = LocalDateTime.now();
    }
    
    @Override
    public LocalDateTime occurredAt() {
        return occurredAt;
    }
    
    // Getters
    public String getOrderId() { return orderId; }
    public String getCustomerId() { return customerId; }
    public BigDecimal getTotal() { return total; }
}

// Publisher de eventos
public interface EventPublisher {
    void publish(DomainEvent event);
}

// Handler de eventos
public class OrderPlacedEventHandler {
    private final LoyaltyPointsService loyaltyService;
    private final AnalyticsService analyticsService;
    
    public OrderPlacedEventHandler(
        LoyaltyPointsService loyaltyService,
        AnalyticsService analyticsService
    ) {
        this.loyaltyService = loyaltyService;
        this.analyticsService = analyticsService;
    }
    
    public void handle(OrderPlacedEvent event) {
        // Otorgar puntos de lealtad
        loyaltyService.awardPoints(
            event.getCustomerId(), 
            calculatePoints(event.getTotal())
        );
        
        // Registrar en analytics
        analyticsService.trackSale(event);
    }
    
    private int calculatePoints(BigDecimal total) {
        return total.intValue() / 10; // 1 punto por cada $10
    }
}

// Uso en el caso de uso
public class PlaceOrderUseCaseImpl implements PlaceOrderUseCase {
    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;
    
    @Override
    public OrderResponse execute(PlaceOrderRequest request) {
        // ... lógica de negocio ...
        
        orderRepository.save(order);
        
        // Publicar evento de dominio
        eventPublisher.publish(new OrderPlacedEvent(
            order.getId(),
            order.getCustomerId(),
            order.calculateTotal()
        ));
        
        return new OrderResponse(order);
    }
}
```

### 6. Validación en Múltiples Capas

```java
// Validación básica en el Value Object
public class Email {
    private final String value;
    
    public Email(String value) {
        if (value == null || !value.contains("@")) {
            throw new IllegalArgumentException("Email inválido");
        }
        this.value = value.toLowerCase();
    }
    
    public String getValue() { return value; }
}

// Validación de negocio en la Entidad
public class User {
    private final String id;
    private final Email email;
    private UserStatus status;
    
    public void deactivate() {
        if (status == UserStatus.BANNED) {
            throw new IllegalStateException(
                "No se puede desactivar un usuario baneado"
            );
        }
        this.status = UserStatus.INACTIVE;
    }
}

// Validación de reglas de aplicación en el Caso de Uso
public class RegisterUserUseCase {
    private final UserRepository userRepository;
    
    public UserResponse execute(RegisterUserRequest request) {
        Email email = new Email(request.getEmail());
        
        // Validación de unicidad
        if (userRepository.existsByEmail(email.getValue())) {
            throw new UserAlreadyExistsException(
                "El email ya está registrado"
            );
        }
        
        User user = new User(generateId(), email, request.getName());
        userRepository.save(user);
        
        return new UserResponse(user);
    }
}

// Validación de entrada en el Controller
@RestController
public class UserController {
    
    @PostMapping("/users")
    public ResponseEntity<UserDTO> register(
        @RequestBody @Valid RegisterUserRequestDTO dto
    ) {
        // @Valid dispara validaciones de Bean Validation
        // ...
    }
}

class RegisterUserRequestDTO {
    @NotBlank(message = "El nombre es requerido")
    private String name;
    
    @NotBlank(message = "El email es requerido")
    @jakarta.validation.constraints.Email
    private String email;
    
    @NotBlank(message = "La contraseña es requerida")
    @Size(min = 8, message = "La contraseña debe tener al menos 8 caracteres")
    private String password;
    
    // Getters y Setters
}
```

### 7. Repository Pattern Correctamente

```java
// ❌ Malo: Repository con consultas SQL
public interface UserRepository {
    List<User> executeQuery(String sql);
    User findByCustomQuery(String jpql);
}

// ✅ Bueno: Repository con operaciones del dominio
public interface UserRepository {
    void save(User user);
    Optional<User> findById(String id);
    Optional<User> findByEmail(String email);
    List<User> findByStatus(UserStatus status);
    List<User> findActiveUsers();
    boolean existsByEmail(String email);
    void delete(String id);
    
    // Specifications para consultas complejas
    List<User> findAll(UserSpecification specification);
}

// Specification Pattern para consultas complejas
public interface UserSpecification {
    boolean isSatisfiedBy(User user);
}

public class ActiveUsersWithEmailDomain implements UserSpecification {
    private final String domain;
    
    public ActiveUsersWithEmailDomain(String domain) {
        this.domain = domain;
    }
    
    @Override
    public boolean isSatisfiedBy(User user) {
        return user.getStatus() == UserStatus.ACTIVE &&
               user.getEmail().endsWith("@" + domain);
    }
}
```

### 8. Mappers Explícitos

```java
// Mapper entre capas
public class OrderMapper {
    
    // De DTO de entrada a Request del caso de uso
    public static PlaceOrderRequest toRequest(PlaceOrderRequestDTO dto) {
        List<OrderItemRequest> items = dto.getItems().stream()
            .map(itemDto -> new OrderItemRequest(
                itemDto.getProductId(),
                itemDto.getQuantity()
            ))
            .collect(Collectors.toList());
        
        return new PlaceOrderRequest(
            dto.getCustomerId(),
            items,
            PaymentMethod.valueOf(dto.getPaymentMethod())
        );
    }
    
    // De Response del caso de uso a DTO de salida
    public static OrderDTO toDTO(OrderResponse response) {
        OrderDTO dto = new OrderDTO();
        dto.setOrderId(response.getOrderId());
        dto.setTotal(response.getTotal());
        dto.setStatus(response.getStatus().name());
        dto.setCreatedAt(response.getCreatedAt());
        return dto;
    }
    
    // De Entidad de dominio a Entidad de persistencia
    public static OrderEntity toEntity(Order order) {
        OrderEntity entity = new OrderEntity();
        entity.setId(order.getId());
        entity.setCreatedAt(order.getCreatedAt());
        entity.setStatus(order.getStatus());
        entity.setDiscount(order.getDiscount());
        
        List<OrderItemEntity> itemEntities = order.getItems().stream()
            .map(OrderMapper::toItemEntity)
            .collect(Collectors.toList());
        entity.setItems(itemEntities);
        
        return entity;
    }
    
    // De Entidad de persistencia a Entidad de dominio
    public static Order toDomain(OrderEntity entity) {
        List<OrderItem> items = entity.getItems().stream()
            .map(OrderMapper::toItemDomain)
            .collect(Collectors.toList());
        
        Order order = new Order(entity.getId(), items);
        
        // Reconstruir estado
        if (entity.getDiscount() != null) {
            order.applyDiscount(entity.getDiscount());
        }
        
        return order;
    }
    
    private static OrderItemEntity toItemEntity(OrderItem item) {
        OrderItemEntity entity = new OrderItemEntity();
        entity.setProductId(item.getProductId());
        entity.setProductName(item.getProductName());
        entity.setPrice(item.getPrice());
        entity.setQuantity(item.getQuantity());
        return entity;
    }
    
    private static OrderItem toItemDomain(OrderItemEntity entity) {
        return new OrderItem(
            entity.getProductId(),
            entity.getProductName(),
            entity.getPrice(),
            entity.getQuantity()
        );
    }
}
```

### 9. Manejo de Excepciones

```java
// Excepciones de dominio
public class DomainException extends RuntimeException {
    public DomainException(String message) {
        super(message);
    }
}

public class OrderNotFoundException extends DomainException {
    public OrderNotFoundException(String orderId) {
        super("Orden no encontrada: " + orderId);
    }
}

public class InsufficientStockException extends DomainException {
    public InsufficientStockException(String productId) {
        super("Stock insuficiente para el producto: " + productId);
    }
}

public class PaymentFailedException extends DomainException {
    public PaymentFailedException(String reason) {
        super("El pago falló: " + reason);
    }
}

// Global Exception Handler
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleOrderNotFound(
        OrderNotFoundException ex
    ) {
        ErrorResponse error = new ErrorResponse(
            "ORDER_NOT_FOUND",
            ex.getMessage(),
            HttpStatus.NOT_FOUND.value()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
    
    @ExceptionHandler(InsufficientStockException.class)
    public ResponseEntity<ErrorResponse> handleInsufficientStock(
        InsufficientStockException ex
    ) {
        ErrorResponse error = new ErrorResponse(
            "INSUFFICIENT_STOCK",
            ex.getMessage(),
            HttpStatus.CONFLICT.value()
        );
        return ResponseEntity.status(HttpStatus.CONFLICT).body(error);
    }
    
    @ExceptionHandler(PaymentFailedException.class)
    public ResponseEntity<ErrorResponse> handlePaymentFailed(
        PaymentFailedException ex
    ) {
        ErrorResponse error = new ErrorResponse(
            "PAYMENT_FAILED",
            ex.getMessage(),
            HttpStatus.PAYMENT_REQUIRED.value()
        );
        return ResponseEntity.status(HttpStatus.PAYMENT_REQUIRED).body(error);
    }
    
    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ErrorResponse> handleIllegalArgument(
        IllegalArgumentException ex
    ) {
        ErrorResponse error = new ErrorResponse(
            "INVALID_INPUT",
            ex.getMessage(),
            HttpStatus.BAD_REQUEST.value()
        );
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(error);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
        ErrorResponse error = new ErrorResponse(
            "INTERNAL_ERROR",
            "Ha ocurrido un error interno",
            HttpStatus.INTERNAL_SERVER_ERROR.value()
        );
        // Log del error completo
        System.err.println("Error no manejado: " + ex.getMessage());
        ex.printStackTrace();
        
        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(error);
    }
}

class ErrorResponse {
    private final String code;
    private final String message;
    private final int status;
    private final LocalDateTime timestamp;
    
    public ErrorResponse(String code, String message, int status) {
        this.code = code;
        this.message = message;
        this.status = status;
        this.timestamp = LocalDateTime.now();
    }
    
    // Getters
    public String getCode() { return code; }
    public String getMessage() { return message; }
    public int getStatus() { return status; }
    public LocalDateTime getTimestamp() { return timestamp; }
}
```

### 10. Ejemplo Completo: Feature Completa

```java
// ========== DOMAIN LAYER ==========
package com.ecommerce.cart.domain;

public class ShoppingCart {
    private final String id;
    private final String customerId;
    private final List<CartItem> items;
    private final LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    
    public ShoppingCart(String id, String customerId) {
        this.id = id;
        this.customerId = customerId;
        this.items = new ArrayList<>();
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
    }
    
    public void addItem(String productId, String productName, 
                        BigDecimal price, int quantity) {
        Optional<CartItem> existingItem = findItemByProductId(productId);
        
        if (existingItem.isPresent()) {
            existingItem.get().increaseQuantity(quantity);
        } else {
            items.add(new CartItem(productId, productName, price, quantity));
        }
        
        this.updatedAt = LocalDateTime.now();
    }
    
    public void removeItem(String productId) {
        items.removeIf(item -> item.getProductId().equals(productId));
        this.updatedAt = LocalDateTime.now();
    }
    
    public void updateItemQuantity(String productId, int newQuantity) {
        CartItem item = findItemByProductId(productId)
            .orElseThrow(() -> new CartItemNotFoundException(
                "Item no encontrado en el carrito: " + productId
            ));
        
        item.setQuantity(newQuantity);
        this.updatedAt = LocalDateTime.now();
    }
    
    public void clear() {
        items.clear();
        this.updatedAt = LocalDateTime.now();
    }
    
    public BigDecimal calculateTotal() {
        return items.stream()
            .map(CartItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    
    public int getTotalItems() {
        return items.stream()
            .mapToInt(CartItem::getQuantity)
            .sum();
    }
    
    public boolean isEmpty() {
        return items.isEmpty();
    }
    
    private Optional<CartItem> findItemByProductId(String productId) {
        return items.stream()
            .filter(item -> item.getProductId().equals(productId))
            .findFirst();
    }
    
    // Getters
    public String getId() { return id; }
    public String getCustomerId() { return customerId; }
    public List<CartItem> getItems() { return new ArrayList<>(items); }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }
}

public class CartItem {
    private final String productId;
    private final String productName;
    private final BigDecimal price;
    private int quantity;
    
    public CartItem(String productId, String productName, 
                    BigDecimal price, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException(
                "La cantidad debe ser mayor a cero"
            );
        }
        this.productId = productId;
        this.productName = productName;
        this.price = price;
        this.quantity = quantity;
    }
    
    public void increaseQuantity(int amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "El incremento debe ser positivo"
            );
        }
        this.quantity += amount;
    }
    
    public void setQuantity(int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException(
                "La cantidad debe ser mayor a cero"
            );
        }
        this.quantity = quantity;
    }
    
    public BigDecimal getSubtotal() {
        return price.multiply(new BigDecimal(quantity));
    }
    
    // Getters
    public String getProductId() { return productId; }
    public String getProductName() { return productName; }
    public BigDecimal getPrice() { return price; }
    public int getQuantity() { return quantity; }
}

// ========== APPLICATION LAYER ==========
package com.ecommerce.cart.application;

// Add Item Use Case
public interface AddItemToCartUseCase {
    CartResponse execute(AddItemToCartRequest request);
}

public class AddItemToCartRequest {
    private final String cartId;
    private final String customerId;
    private final String productId;
    private final int quantity;
    
    public AddItemToCartRequest(String cartId, String customerId, 
                                String productId, int quantity) {
        this.cartId = cartId;
        this.customerId = customerId;
        this.productId = productId;
        this.quantity = quantity;
    }
    
    // Getters
}

public class AddItemToCartUseCaseImpl implements AddItemToCartUseCase {
    private final ShoppingCartRepository cartRepository;
    private final ProductCatalog productCatalog;
    
    public AddItemToCartUseCaseImpl(
        ShoppingCartRepository cartRepository,
        ProductCatalog productCatalog
    ) {
        this.cartRepository = cartRepository;
        this.productCatalog = productCatalog;
    }
    
    @Override
    public CartResponse execute(AddItemToCartRequest request) {
        // 1. Obtener o crear carrito
        ShoppingCart cart = cartRepository
            .findByCustomerId(request.getCustomerId())
            .orElseGet(() -> new ShoppingCart(
                request.getCartId(),
                request.getCustomerId()
            ));
        
        // 2. Obtener información del producto
        Product product = productCatalog
            .findById(request.getProductId())
            .orElseThrow(() -> new ProductNotFoundException(
                "Producto no encontrado: " + request.getProductId()
            ));
        
        // 3. Verificar disponibilidad
        if (!product.isAvailable()) {
            throw new ProductNotAvailableException(
                "El producto no está disponible: " + product.getName()
            );
        }
        
        if (product.getStock() < request.getQuantity()) {
            throw new InsufficientStockException(
                "Stock insuficiente para: " + product.getName()
            );
        }
        
        // 4. Agregar item al carrito
        cart.addItem(
            product.getId(),
            product.getName(),
            product.getPrice(),
            request.getQuantity()
        );
        
        // 5. Guardar carrito
        cartRepository.save(cart);
        
        // 6. Retornar respuesta
        return new CartResponse(cart);
    }
}

// Output Ports
public interface ShoppingCartRepository {
    Optional<ShoppingCart> findByCustomerId(String customerId);
    void save(ShoppingCart cart);
    void delete(String cartId);
}

public interface ProductCatalog {
    Optional<Product> findById(String productId);
}

// Response
public class CartResponse {
    private final String cartId;
    private final String customerId;
    private final List<CartItemResponse> items;
    private final BigDecimal total;
    private final int totalItems;
    
    public CartResponse(ShoppingCart cart) {
        this.cartId = cart.getId();
        this.customerId = cart.getCustomerId();
        this.items = cart.getItems().stream()
            .map(CartItemResponse::new)
            .collect(Collectors.toList());
        this.total = cart.calculateTotal();
        this.totalItems = cart.getTotalItems();
    }
    
    // Getters
}

public class CartItemResponse {
    private final String productId;
    private final String productName;
    private final BigDecimal price;
    private final int quantity;
    private final BigDecimal subtotal;
    
    public CartItemResponse(CartItem item) {
        this.productId = item.getProductId();
        this.productName = item.getProductName();
        this.price = item.getPrice();
        this.quantity = item.getQuantity();
        this.subtotal = item.getSubtotal();
    }
    
    // Getters
}

// ========== INFRASTRUCTURE LAYER ==========
package com.ecommerce.cart.infrastructure;

@Repository
public class JpaShoppingCartRepository implements ShoppingCartRepository {
    private final SpringDataCartRepository springDataRepository;
    
    public JpaShoppingCartRepository(
        SpringDataCartRepository springDataRepository
    ) {
        this.springDataRepository = springDataRepository;
    }
    
    @Override
    public Optional<ShoppingCart> findByCustomerId(String customerId) {
        return springDataRepository.findByCustomerId(customerId)
            .map(this::toDomain);
    }
    
    @Override
    public void save(ShoppingCart cart) {
        CartEntity entity = toEntity(cart);
        springDataRepository.save(entity);
    }
    
    @Override
    public void delete(String cartId) {
        springDataRepository.deleteById(cartId);
    }
    
    private ShoppingCart toDomain(CartEntity entity) {
        ShoppingCart cart = new ShoppingCart(
            entity.getId(),
            entity.getCustomerId()
        );
        
        entity.getItems().forEach(itemEntity -> 
            cart.addItem(
                itemEntity.getProductId(),
                itemEntity.getProductName(),
                itemEntity.getPrice(),
                itemEntity.getQuantity()
            )
        );
        
        return cart;
    }
    
    private CartEntity toEntity(ShoppingCart cart) {
        CartEntity entity = new CartEntity();
        entity.setId(cart.getId());
        entity.setCustomerId(cart.getCustomerId());
        entity.setCreatedAt(cart.getCreatedAt());
        entity.setUpdatedAt(cart.getUpdatedAt());
        
        List<CartItemEntity> itemEntities = cart.getItems().stream()
            .map(this::toItemEntity)
            .collect(Collectors.toList());
        entity.setItems(itemEntities);
        
        return entity;
    }
    
    private CartItemEntity toItemEntity(CartItem item) {
        CartItemEntity entity = new CartItemEntity();
        entity.setProductId(item.getProductId());
        entity.setProductName(item.getProductName());
        entity.setPrice(item.getPrice());
        entity.setQuantity(item.getQuantity());
        return entity;
    }
}

@Entity
@Table(name = "shopping_carts")
class CartEntity {
    @Id
    private String id;
    
    @Column(name = "customer_id")
    private String customerId;
    
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "cart_id")
    private List<CartItemEntity> items;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    // Getters y Setters
}

@Entity
@Table(name = "cart_items")
class CartItemEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "product_id")
    private String productId;
    
    @Column(name = "product_name")
    private String productName;
    
    private BigDecimal price;
    private int quantity;
    
    // Getters y Setters
}

interface SpringDataCartRepository 
    extends JpaRepository<CartEntity, String> {
    Optional<CartEntity> findByCustomerId(String customerId);
}

// ========== API LAYER ==========
package com.ecommerce.cart.api;

@RestController
@RequestMapping("/api/carts")
public class ShoppingCartController {
    private final AddItemToCartUseCase addItemToCartUseCase;
    
    public ShoppingCartController(AddItemToCartUseCase addItemToCartUseCase) {
        this.addItemToCartUseCase = addItemToCartUseCase;
    }
    
    @PostMapping("/{cartId}/items")
    public ResponseEntity<CartDTO> addItem(
        @PathVariable String cartId,
        @RequestBody @Valid AddItemDTO dto,
        @RequestHeader("X-Customer-Id") String customerId
    ) {
        AddItemToCartRequest request = new AddItemToCartRequest(
            cartId,
            customerId,
            dto.getProductId(),
            dto.getQuantity()
        );
        
        CartResponse response = addItemToCartUseCase.execute(request);
        CartDTO responseDto = CartMapper.toDTO(response);
        
        return ResponseEntity.ok(responseDto);
    }
}

class AddItemDTO {
    @NotBlank(message = "El ID del producto es requerido")
    private String productId;
    
    @Min(value = 1, message = "La cantidad debe ser al menos 1")
    private int quantity;
    
    // Getters y Setters
}

class CartDTO {
    private String cartId;
    private String customerId;
    private List<CartItemDTO> items;
    private BigDecimal total;
    private int totalItems;
    
    // Getters y Setters
}

class CartItemDTO {
    private String productId;
    private String productName;
    private BigDecimal price;
    private int quantity;
    private BigDecimal subtotal;
    
    // Getters y Setters
}

// ========== CONFIGURATION ==========
@Configuration
public class CartConfiguration {
    
    @Bean
    public AddItemToCartUseCase addItemToCartUseCase(
        ShoppingCartRepository cartRepository,
        ProductCatalog productCatalog
    ) {
        return new AddItemToCartUseCaseImpl(cartRepository, productCatalog);
    }
}
```

---

## Conclusión

Clean Architecture es un enfoque poderoso para diseñar sistemas de software mantenibles y escalables. Los principios clave a recordar son:

1. **Independencia**: Tu código de negocio no debe depender de frameworks, UI o bases de datos
2. **Testabilidad**: La arquitectura debe facilitar el testing en todos los niveles
3. **Separación de Responsabilidades**: Cada capa tiene un propósito específico y bien definido
4. **Regla de Dependencia**: Las dependencias siempre apuntan hacia adentro
5. **SOLID**: Los principios SOLID son fundamentales para una arquitectura limpia

### Beneficios de Clean Architecture

✅ **Mantenibilidad**: El código es más fácil de entender y modificar  
✅ **Testabilidad**: Puedes probar tu lógica de negocio sin dependencias externas  
✅ **Flexibilidad**: Puedes cambiar frameworks, bases de datos o UI sin afectar el core  
✅ **Escalabilidad**: La arquitectura crece de manera ordenada  
✅ **Colaboración**: Equipos pueden trabajar en paralelo en diferentes capas  

### Cuándo Usar Clean Architecture

- ✅ Proyectos de mediano a largo plazo
- ✅ Sistemas complejos con reglas de negocio importantes
- ✅ Proyectos donde la mantenibilidad es crítica
- ✅ Aplicaciones que evolucionarán significativamente

### Cuándo NO Usar Clean Architecture

- ❌ Prototipos rápidos o MVPs simples
- ❌ Scripts de una sola vez
- ❌ Aplicaciones muy simples con lógica mínima
- ❌ Proyectos con plazos muy ajustados donde la velocidad es más importante que la estructura

---

## Recursos Adicionales

### Libros Recomendados
- **Clean Architecture** - Robert C. Martin
- **Clean Code** - Robert C. Martin
- **Domain-Driven Design** - Eric Evans
- **Implementing Domain-Driven Design** - Vaughn Vernon
- **Patterns of Enterprise Application Architecture** - Martin Fowler

### Links Útiles
- [The Clean Architecture (Blog de Uncle Bob)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)

---

**Recuerda**: La arquitectura perfecta no existe. Clean Architecture es una guía, no una regla rígida. Adapta estos principios a las necesidades específicas de tu proyecto y equipo.