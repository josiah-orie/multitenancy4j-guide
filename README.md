# Multitenancy4j

A Java library that enables developers to build schema-per-tenant multi-tenant applications with automatic tenant provisioning, schema generation, and tenant-aware data routing. Seamlessly integrates with Spring Boot and JPA/Hibernate to provide enterprise-grade multi-tenant capabilities with minimal configuration.

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.0%2B%20%7C%204.0%2B-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Usage](#usage)
- [Tenant Resolution Strategies](#tenant-resolution-strategies)
- [Schema Management](#schema-management)
- [Advanced Topics](#advanced-topics)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## Features

### Core Capabilities

- **Schema-Per-Tenant Isolation**: Each tenant gets a dedicated database schema for complete data isolation
- **Automatic Schema Provisioning**: Creates database schemas and tables automatically when tenants are created
- **Transparent Query Routing**: Routes JPA queries to the correct tenant schema without code changes
- **Spring Boot Auto-Configuration**: Zero-configuration setup with sensible defaults
- **Multiple Tenant Resolution Strategies**: HTTP headers, JWT claims, ThreadLocal, or custom implementations
- **Tenant Lifecycle Management**: APIs for creating, listing, and deleting tenants
- **Connection Pooling & Caching**: Efficient DataSource caching for optimal performance
- **Migration Support**: Flyway integration for version-controlled schema changes
- **Database Support**: MySQL and PostgreSQL (H2 for testing)

### Enterprise-Ready

- **Thread-Safe**: Proper ThreadLocal management prevents tenant context leakage
- **Validation**: Built-in tenant ID validation prevents SQL injection and malicious inputs
- **Error Handling**: Comprehensive exception handling with detailed error messages
- **Logging**: Debug-level logging for troubleshooting multi-tenancy issues
- **Extensible**: Pluggable components for custom tenant resolution, schema naming, and more

## Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│              (Controllers, Services, Repositories)           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  Multi-Tenancy Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Tenant     │  │   Tenant     │  │   Tenant     │     │
│  │   Resolver   │  │   Context    │  │   Service    │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
│         │                  │                  │              │
│  ┌──────▼──────────────────▼──────────────────▼───────┐    │
│  │         Tenant Registry Repository                  │    │
│  └─────────────────────────────────────────────────────┘    │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  Hibernate Layer                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │      CurrentTenantIdentifierResolver                  │  │
│  └────────────────────┬─────────────────────────────────┘  │
│  ┌────────────────────▼─────────────────────────────────┐  │
│  │      MultiTenantConnectionProvider                    │  │
│  └────────────────────┬─────────────────────────────────┘  │
│  ┌────────────────────▼─────────────────────────────────┐  │
│  │      TenantDataSourceCache                            │  │
│  └────────────────────┬─────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  Database Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Master     │  │   Tenant     │  │   Tenant     │     │
│  │   Schema     │  │  Schema A    │  │  Schema B    │     │
│  │  (Registry)  │  │              │  │              │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Request Flow

1. **Request Arrives**: HTTP request enters the application with tenant identifier
2. **Tenant Resolution**: `TenantResolver` extracts tenant ID from request (header/JWT/etc.)
3. **Context Storage**: Tenant ID stored in `TenantContext` (ThreadLocal)
4. **Query Execution**: Application code executes JPA query
5. **Tenant Identification**: Hibernate calls `CurrentTenantIdentifierResolver`
6. **Connection Acquisition**: `MultiTenantConnectionProvider` retrieves tenant-specific DataSource
7. **Query Routing**: Query executes against tenant schema
8. **Context Cleanup**: `TenantContext` cleared after request completes

## Getting Started

### Version Compatibility

| Spring Boot Version | Multitenancy4j Version | Status |
|-------------------|----------------------|---------|
| 3.2.0 - 3.x.x     | 1.1.17 (latest 1.x)  | ✅ Stable |
| 4.0.x             | 2.0.1x               | ✅ Compatible |

**Important**: Projects using Spring Boot 4.0x should use Multitenancy4j version 2.0.1x for full compatibility with the latest Spring Boot features and dependencies.

### Prerequisites

- Java 21 or higher
- Maven 3.6+
- MySQL 8.0+ or PostgreSQL 12+ (H2 for testing)
- Spring Boot 3.2.0+ (for version 1.x)
- Spring Boot 4.0+ (use version 2.0.1x)

### Installation

Add the dependency to your `pom.xml`:

**For Spring Boot 3.x projects:**
```xml
<dependency>
    <groupId>com.jovine360solutions</groupId>
    <artifactId>multitenancy4j</artifactId>
    <version>1.1.17x</version>
</dependency>
```

**For Spring Boot 4.0x projects:**
```xml
<dependency>
    <groupId>com.jovine360solutions</groupId>
    <artifactId>multitenancy4j</artifactId>
    <version>2.0.1x</version>
</dependency>
```

### Quick Start

1. **Enable Multi-Tenancy** in your Spring Boot application:

```java
@SpringBootApplication
@EnableMultiTenancy
@EnableJpaRepositories(basePackages = {
    "com.jovine360.multitenancy4j.repository",
    "com.yourcompany.yourapp.repository"
})
@EntityScan(basePackages = {
    "com.jovine360.multitenancy4j.model",
    "com.yourcompany.yourapp.model"
})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

2. **Configure** your `application.properties`:

```properties
# Master Database Configuration
jovine.multitenancy4j.master.datasource.url=jdbc:mysql://localhost:3306/masterdb
jovine.multitenancy4j.master.datasource.username=root
jovine.multitenancy4j.master.datasource.password=password
jovine.multitenancy4j.master.datasource.characterEncoding=utf8mb4 # Optional: for UTF-8 support
jovine.multitenancy4j.master.schema=public

# Schema Configuration
jovine.multitenancy4j.schema-prefix=tenant_

# Tenant Resolution Strategy
jovine.multitenancy4j.resolver=header
jovine.multitenancy4j.header-name=X-Tenant-ID

# DDL Auto Configuration
jovine.multitenancy4j.ddl-auto=update
```

3. **Create a tenant**:

```java
@RestController
@RequestMapping("/tenants")
public class TenantController {
    
    private final TenantService tenantService;
    
    public TenantController(TenantService tenantService) {
        this.tenantService = tenantService;
    }
    
    @PostMapping
    public Tenant createTenant(@RequestBody CreateTenantRequest request) {
        return tenantService.createTenant(request.getTenantId());
    }
}
```

4. **Use tenant-aware repositories**:

```java
@RestController
@RequestMapping("/customers")
public class CustomerController {
    
    private final CustomerRepository customerRepository;
    
    public CustomerController(CustomerRepository customerRepository) {
        this.customerRepository = customerRepository;
    }
    
    @GetMapping
    public List<Customer> getCustomers() {
        // Automatically queries the correct tenant schema
        return customerRepository.findAll();
    }
    
    @PostMapping
    public Customer createCustomer(@RequestBody Customer customer) {
        // Automatically saves to the correct tenant schema
        return customerRepository.save(customer);
    }
}
```

5. **Make requests** with tenant identifier:

```bash
# Create a tenant
curl -X POST http://localhost:8080/tenants \
  -H "Content-Type: application/json" \
  -d '{"tenantId": "acme"}'

# Create a customer for tenant "acme"
curl -X POST http://localhost:8080/customers \
  -H "Content-Type: application/json" \
  -H "X-Tenant-ID: acme" \
  -d '{"name": "John Doe", "email": "john@acme.com"}'

# Get customers for tenant "acme"
curl -X GET http://localhost:8080/customers \
  -H "X-Tenant-ID: acme"
```

### Non-Spring Boot Usage

If you're not using Spring Boot, you can still use Multitenancy4j by manually configuring the required components:

#### 1. Add Dependencies

```xml
<dependencies>
    <dependency>
        <groupId>com.jovine360solutions</groupId>
        <artifactId>multitenancy4j</artifactId>
        <version>1.0.0</version>
    </dependency>
    
    <!-- JPA/Hibernate -->
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>6.4.0.Final</version>
    </dependency>
    
    <!-- Database Driver (MySQL example) -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>8.2.0</version>
    </dependency>
    
    <!-- Connection Pool -->
    <dependency>
        <groupId>com.zaxxer</groupId>
        <artifactId>HikariCP</artifactId>
        <version>5.1.0</version>
    </dependency>
</dependencies>
```

#### 2. Configure Master DataSource

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import javax.sql.DataSource;

public class DataSourceConfig {
    
    public static DataSource createMasterDataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/masterdb");
        config.setUsername("root");
        config.setPassword("password");
        config.setDriverClassName("com.mysql.cj.jdbc.Driver");
        config.setMaximumPoolSize(10);
        config.setMinimumIdle(2);
        config.setConnectionTimeout(30000);
        
        return new HikariDataSource(config);
    }
}
```

#### 3. Initialize Multi-Tenancy Components

```java
import com.jovine360.multitenancy4j.cache.TenantDataSourceCache;
import com.jovine360.multitenancy4j.cache.TenantDataSourceFactory;
import com.jovine360.multitenancy4j.config.MultiTenancyProperties;
import com.jovine360.multitenancy4j.hibernate.MultiTenancyConnectionProvider;
import com.jovine360.multitenancy4j.hibernate.MultiTenancyCurrentTenantIdentifierResolver;
import com.jovine360.multitenancy4j.repository.TenantRepository;
import com.jovine360.multitenancy4j.service.TenantService;
import com.jovine360.multitenancy4j.service.TenantServiceImpl;
import com.jovine360.multitenancy4j.provisioner.HibernateDdlSchemaProvisioner;
import com.jovine360.multitenancy4j.schema.SchemaNameResolver;
import com.jovine360.multitenancy4j.validation.TenantValidator;

import javax.sql.DataSource;

public class MultiTenancySetup {
    
    private final DataSource masterDataSource;
    private final TenantService tenantService;
    private final MultiTenancyConnectionProvider connectionProvider;
    
    public MultiTenancySetup() {
        // 1. Create master DataSource
        this.masterDataSource = DataSourceConfig.createMasterDataSource();
        
        // 2. Configure properties
        MultiTenancyProperties properties = new MultiTenancyProperties();
        properties.setSchemaPrefix("tenant_");
        properties.setDdlAuto("update");
        
        MultiTenancyProperties.MasterDatasource masterConfig = 
            new MultiTenancyProperties.MasterDatasource();
        masterConfig.setUrl("jdbc:mysql://localhost:3306/masterdb");
        masterConfig.setUsername("root");
        masterConfig.setPassword("password");
        masterConfig.setSchema("masterdb");
        properties.setMaster(masterConfig);
        
        // 3. Initialize components
        SchemaNameResolver schemaNameResolver = new SchemaNameResolver(properties);
        TenantValidator tenantValidator = new TenantValidator();
        
        TenantDataSourceFactory dataSourceFactory = new TenantDataSourceFactory(
            properties, 
            schemaNameResolver
        );
        
        TenantDataSourceCache dataSourceCache = new TenantDataSourceCache(
            dataSourceFactory
        );
        
        // 4. Create Hibernate components
        MultiTenancyCurrentTenantIdentifierResolver tenantResolver = 
            new MultiTenancyCurrentTenantIdentifierResolver();
        
        this.connectionProvider = new MultiTenancyConnectionProvider(
            masterDataSource,
            dataSourceCache,
            properties
        );
        
        // 5. Initialize tenant repository (requires JPA EntityManager)
        // Note: You'll need to set up JPA EntityManagerFactory separately
        // TenantRepository tenantRepository = createTenantRepository();
        
        // 6. Create tenant service
        // HibernateDdlSchemaProvisioner provisioner = new HibernateDdlSchemaProvisioner(
        //     properties, schemaNameResolver, dataSourceCache
        // );
        
        // this.tenantService = new TenantServiceImpl(
        //     tenantRepository,
        //     provisioner,
        //     tenantValidator,
        //     dataSourceCache,
        //     properties
        // );
    }
    
    public TenantService getTenantService() {
        return tenantService;
    }
    
    public MultiTenancyConnectionProvider getConnectionProvider() {
        return connectionProvider;
    }
}
```

#### 4. Configure Hibernate EntityManagerFactory

```java
import org.hibernate.cfg.Configuration;
import org.hibernate.SessionFactory;
import org.hibernate.boot.registry.StandardServiceRegistryBuilder;
import org.hibernate.service.ServiceRegistry;

import java.util.Properties;

public class HibernateConfig {
    
    private final MultiTenancyConnectionProvider connectionProvider;
    private final MultiTenancyCurrentTenantIdentifierResolver tenantResolver;
    
    public HibernateConfig(
            MultiTenancyConnectionProvider connectionProvider,
            MultiTenancyCurrentTenantIdentifierResolver tenantResolver) {
        this.connectionProvider = connectionProvider;
        this.tenantResolver = tenantResolver;
    }
    
    public SessionFactory createSessionFactory() {
        Configuration configuration = new Configuration();
        
        // Hibernate properties
        Properties properties = new Properties();
        properties.put("hibernate.dialect", "org.hibernate.dialect.MySQLDialect");
        properties.put("hibernate.show_sql", "true");
        properties.put("hibernate.format_sql", "true");
        
        // Multi-tenancy configuration
        properties.put("hibernate.multiTenancy", "SCHEMA");
        properties.put("hibernate.multi_tenant_connection_provider", connectionProvider);
        properties.put("hibernate.tenant_identifier_resolver", tenantResolver);
        
        configuration.setProperties(properties);
        
        // Add annotated entity classes
        configuration.addAnnotatedClass(com.jovine360.multitenancy4j.model.Tenant.class);
        // Add your entity classes here
        // configuration.addAnnotatedClass(Customer.class);
        
        ServiceRegistry serviceRegistry = new StandardServiceRegistryBuilder()
            .applySettings(configuration.getProperties())
            .build();
        
        return configuration.buildSessionFactory(serviceRegistry);
    }
}
```

#### 5. Set Tenant Context and Execute Queries

```java
import com.jovine360.multitenancy4j.context.TenantContext;
import org.hibernate.Session;
import org.hibernate.SessionFactory;

public class Application {
    
    public static void main(String[] args) {
        // Initialize multi-tenancy
        MultiTenancySetup setup = new MultiTenancySetup();
        
        // Create Hibernate SessionFactory
        HibernateConfig hibernateConfig = new HibernateConfig(
            setup.getConnectionProvider(),
            new MultiTenancyCurrentTenantIdentifierResolver()
        );
        SessionFactory sessionFactory = hibernateConfig.createSessionFactory();
        
        // Create a tenant
        TenantService tenantService = setup.getTenantService();
        tenantService.createTenant("acme");
        
        // Set tenant context
        TenantContext.setCurrentTenant("acme");
        
        try {
            // Open session and execute queries
            Session session = sessionFactory.openSession();
            session.beginTransaction();
            
            // Your entity operations here
            // Customer customer = new Customer("John Doe", "john@acme.com");
            // session.save(customer);
            
            session.getTransaction().commit();
            session.close();
            
        } finally {
            // Always clear tenant context
            TenantContext.clear();
        }
        
        sessionFactory.close();
    }
}
```

#### 6. Manual Tenant Resolution

For non-web applications, you'll need to manually set the tenant context:

```java
public class BatchProcessor {
    
    private final SessionFactory sessionFactory;
    private final TenantService tenantService;
    
    public void processTenantData(String tenantId) {
        // Verify tenant exists
        if (!tenantService.tenantExists(tenantId)) {
            throw new IllegalArgumentException("Tenant not found: " + tenantId);
        }
        
        // Set tenant context
        TenantContext.setCurrentTenant(tenantId);
        
        try (Session session = sessionFactory.openSession()) {
            session.beginTransaction();
            
            // Execute tenant-specific operations
            // List<Customer> customers = session.createQuery(
            //     "FROM Customer", Customer.class
            // ).list();
            
            session.getTransaction().commit();
            
        } finally {
            // Always clear context
            TenantContext.clear();
        }
    }
    
    public void processAllTenants() {
        List<Tenant> tenants = tenantService.listTenants();
        
        for (Tenant tenant : tenants) {
            processTenantData(tenant.getTenantId());
        }
    }
}
```

#### Key Differences from Spring Boot

When using Multitenancy4j without Spring Boot:

1. **Manual Component Wiring**: You must manually instantiate and wire all components (DataSources, repositories, services)
2. **No Auto-Configuration**: Spring Boot's auto-configuration is not available, so you configure everything programmatically
3. **Session Management**: You're responsible for opening/closing Hibernate sessions
4. **Transaction Management**: Manual transaction demarcation using `session.beginTransaction()` and `commit()`
5. **Tenant Context**: Always manually set and clear `TenantContext` before and after operations
6. **No Web Integration**: HTTP interceptors and tenant resolvers won't work automatically - you must implement your own request handling

#### Minimal Working Example

Here's a complete minimal example:

```java
import com.jovine360.multitenancy4j.context.TenantContext;
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.cfg.Configuration;

import javax.sql.DataSource;
import java.util.Properties;

public class MinimalExample {
    
    public static void main(String[] args) {
        // 1. Create master DataSource
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/masterdb");
        config.setUsername("root");
        config.setPassword("password");
        DataSource masterDataSource = new HikariDataSource(config);
        
        // 2. Configure Hibernate with multi-tenancy
        Properties props = new Properties();
        props.put("hibernate.dialect", "org.hibernate.dialect.MySQLDialect");
        props.put("hibernate.multiTenancy", "SCHEMA"); // or 'DATABASE' for MySQL as schemas == databases. 
        props.put("hibernate.hbm2ddl.auto", "update");
        
        Configuration hibernateConfig = new Configuration();
        hibernateConfig.setProperties(props);
        // Add your entities
        
        SessionFactory sessionFactory = hibernateConfig.buildSessionFactory();
        
        // 3. Set tenant and execute queries
        TenantContext.setCurrentTenant("acme");
        
        try (Session session = sessionFactory.openSession()) {
            session.beginTransaction();
            // Your operations here
            session.getTransaction().commit();
        } finally {
            TenantContext.clear();
        }
        
        sessionFactory.close();
    }
}
```

## Configuration

### Master Database Configuration

Configure the master database where the tenant registry is stored:

```properties
# JDBC URL for master database
jovine.multitenancy4j.master.datasource.url=jdbc:mysql://localhost:${PORT:3306}/${masterdb:masterdb}

# Database credentials
jovine.multitenancy4j.master.datasource.username=root
jovine.multitenancy4j.master.datasource.password=password

# Character Encoding
jovine.multitenancy4j.master.datasource.characterEncoding=utf8mb4

# Master schema name - MUST match the database name in the JDBC URL
jovine.multitenancy4j.master.schema=masterdb
```

**⚠️ Important: Master Schema Configuration**

The `jovine.multitenancy4j.master.schema` property **must be explicitly configured** and should match the database name in your JDBC URL:

- **MySQL**: Set to the database name from the URL
  ```properties
  jovine.multitenancy4j.master.datasource.url=jdbc:mysql://localhost:3306/masterdb
  jovine.multitenancy4j.master.schema=masterdb
  ```

- **PostgreSQL**: Set to the schema name (typically "public" or your custom schema)
  ```properties
  jovine.multitenancy4j.master.datasource.url=jdbc:postgresql://localhost:5432/masterdb
  jovine.multitenancy4j.master.schema=public
  ```

- **H2 (Testing)**: Set to the database name from the URL
  ```properties
  jovine.multitenancy4j.master.datasource.url=jdbc:h2:mem:testdb
  jovine.multitenancy4j.master.schema=testdb
  ```

**Why This Matters**: The master schema configuration is used to:
1. Route administrative operations to the correct schema
2. Enable explicit "master" tenant access for administrative queries
3. Properly initialize the tenant registry table
4. Ensure correct DataSource switching between tenant and master schemas

**Automatic Schema Initialization**: The library automatically creates the `tenant_registry` table in the master database 
on first startup. The appropriate SQL script is selected based on your database type (MySQL, PostgreSQL, or H2). 
No manual schema setup is required.

**Master Tenant Access**: The library automatically seeds a "master" tenant entry in the registry at startup. You can 
explicitly access the master schema by using "master" as the tenant identifier:

```bash
# Access tenant registry using master tenant
curl -H "X-Tenant-ID: master" http://localhost:8080/api/tenants
```

This is useful for administrative operations that need to query the tenant registry or perform cross-tenant operations.

### Schema Configuration

Control how tenant schemas are named:

```properties
# Prefix for tenant schemas (default: "tenant_")
# Tenant "acme" will have schema "tenant_acme"
jovine.multitenancy4j.schema-prefix=tenant_
```

### Tenant Resolution

Choose how tenant identifiers are extracted from requests:

```properties
# Resolution strategy: "header", "jwt", or "threadlocal"
jovine.multitenancy4j.resolver=header

# HTTP header name (when resolver=header)
jovine.multitenancy4j.header-name=X-Tenant-ID

# JWT claim name (when resolver=jwt)
jovine.multitenancy4j.jwt.claim=tenant
```

### DDL Auto Configuration

Control how tenant schemas are initialized:

```properties
# Hibernate DDL auto mode: "update", "create", "validate", "none"
jovine.multitenancy4j.ddl-auto=update
```

### Flyway Migrations

Use Flyway for version-controlled schema changes:

```properties
# Enable Flyway migrations
jovine.multitenancy4j.migrations.enabled=true

# Migration type (default: "flyway")
jovine.multitenancy4j.migrations.type=flyway

# Migration scripts location
jovine.multitenancy4j.migrations.location=classpath:db/tenant
```

Place migration files in `src/main/resources/db/tenant/`:
```
db/tenant/
├── V1__create_tables.sql
├── V2__add_indexes.sql
└── V3__add_columns.sql
```

## Usage

### Tenant Management

#### Creating Tenants

```java
@Service
public class TenantManagementService {
    
    private final TenantService tenantService;
    
    public TenantManagementService(TenantService tenantService) {
        this.tenantService = tenantService;
    }
    
    public Tenant onboardNewCustomer(String customerId) {
        // Creates schema, provisions tables, and registers tenant
        return tenantService.createTenant(customerId);
    }
}
```

When `createTenant()` is called:
1. Validates the tenant ID
2. Creates a new database schema (e.g., `tenant_acme`)
3. Runs Hibernate DDL auto or Flyway migrations
4. Registers the tenant in the master registry
5. Caches the tenant DataSource

#### Listing Tenants

```java
public List<Tenant> getAllTenants() {
    return tenantService.listTenants();
}
```

#### Checking Tenant Existence

```java
public boolean isTenantActive(String tenantId) {
    return tenantService.tenantExists(tenantId);
}
```

#### Deleting Tenants

```java
public void offboardCustomer(String tenantId) {
    // Removes tenant from registry and optionally drops schema
    tenantService.deleteTenant(tenantId);
}
```

#### Provisioning New Schema Entities

When you add new entity classes to your application, you can update all existing tenant schemas with the new tables:

```java
public void updateAllTenantsWithNewEntities() {
    // Provisions new entities across all tenant schemas
    // Uses the configured ddl-auto mode (update/validate/create)
    tenantService.provisionNewSchemaEntities();
}
```

This method:
1. Loops through all active tenants in the registry
2. For each tenant, runs Hibernate DDL auto according to the `jovine.multitenancy4j.ddl-auto` configuration
3. Ensures all tenant schemas are synchronized with your current entity definitions
4. Continues processing other tenants even if one fails
5. Throws `SchemaProvisioningException` if any tenant fails to provision

**Use Cases**:
- After deploying a new version with additional entity classes
- When you need to synchronize schema changes across all tenants
- As part of a migration or upgrade process

**Example**:
```java
@Service
public class SchemaMaintenanceService {
    
    private final TenantService tenantService;
    
    public SchemaMaintenanceService(TenantService tenantService) {
        this.tenantService = tenantService;
    }
    
    @PostMapping("/admin/provision-entities")
    public ResponseEntity<String> provisionNewEntities() {
        try {
            tenantService.provisionNewSchemaEntities();
            return ResponseEntity.ok("Successfully provisioned new entities for all tenants");
        } catch (SchemaProvisioningException e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Failed to provision entities: " + e.getMessage());
        }
    }
}
```

### Working with Tenant Data

#### Standard JPA Repositories

Define repositories as usual - the library handles routing automatically:

```java
@Entity
public class Customer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    private String email;
    
    // Getters and setters
}

public interface CustomerRepository extends JpaRepository<Customer, Long> {
    List<Customer> findByEmail(String email);
}
```

#### Using Repositories in Services

```java
@Service
public class CustomerService {
    
    private final CustomerRepository customerRepository;
    
    public CustomerService(CustomerRepository customerRepository) {
        this.customerRepository = customerRepository;
    }
    
    public Customer createCustomer(Customer customer) {
        // Automatically saves to current tenant's schema
        return customerRepository.save(customer);
    }
    
    public List<Customer> findAllCustomers() {
        // Automatically queries current tenant's schema
        return customerRepository.findAll();
    }
}
```

### Manual Tenant Context Management

For background jobs, async operations, or scheduled tasks:

```java
@Service
public class ReportGenerationService {
    
    public void generateReportForTenant(String tenantId) {
        try {
            // Set tenant context manually
            TenantContext.setCurrentTenant(tenantId);
            
            // Perform tenant-specific operations
            generateReport();
            
        } finally {
            // Always clear context to prevent leakage
            TenantContext.clear();
        }
    }
}
```

## Tenant Resolution Strategies

### HTTP Header Resolution (Default)

Extracts tenant ID from HTTP header:

```properties
jovine.multitenancy4j.resolver=header
jovine.multitenancy4j.header-name=X-Tenant-ID
```

```bash
curl -H "X-Tenant-ID: acme" http://localhost:8080/api/customers
```

### JWT Claim Resolution

Extracts tenant ID from JWT token claim:

```properties
jovine.multitenancy4j.resolver=jwt
jovine.multitenancy4j.jwt.claim=tenant
```

```bash
curl -H "Authorization: Bearer eyJ..." http://localhost:8080/api/customers
```

The JWT payload should contain:
```json
{
  "sub": "user123",
  "tenant": "acme",
  "exp": 1234567890
}
```

### ThreadLocal Resolution

For manual tenant context management:

```properties
jovine.multitenancy4j.resolver=threadlocal
```

```java
TenantContext.setCurrentTenant("acme");
try {
    // Perform operations
} finally {
    TenantContext.clear();
}
```

### Custom Tenant Resolver

Implement your own resolution strategy:

```java
@Component
public class CustomTenantResolver implements TenantResolver {
    
    @Override
    public String resolveTenantId() {
        // Extract tenant from security context, session, etc.
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null && auth.getPrincipal() instanceof UserDetails) {
            UserDetails user = (UserDetails) auth.getPrincipal();
            return extractTenantFromUser(user);
        }
        return null;
    }
    
    private String extractTenantFromUser(UserDetails user) {
        // Custom logic to extract tenant ID
        return "acme";
    }
}
```

## Schema Management

### Automatic Schema Creation

When a tenant is created, the library automatically:

1. **Creates the database schema**:
   ```sql
   CREATE SCHEMA IF NOT EXISTS tenant_acme;
   ```

2. **Generates tables** using Hibernate DDL auto or Flyway migrations

3. **Registers the tenant** in the master registry

### DDL Auto Modes

- **`update`**: Updates schema to match entity definitions (recommended for development)
- **`create`**: Drops and recreates schema on startup (use with caution)
- **`validate`**: Validates schema matches entities without changes
- **`none`**: No automatic schema operations (use with Flyway)

### Flyway Migrations

For production environments, use Flyway for version-controlled schema changes:

1. **Enable Flyway**:
```properties
jovine.multitenancy4j.migrations.enabled=true
jovine.multitenancy4j.migrations.location=classpath:db/tenant
```

2. **Create migration files**:
```sql
-- V1__create_customers_table.sql
CREATE TABLE customers (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

3. **Migrations run automatically** when tenants are created

### Schema Deletion

When deleting a tenant:

```java
tenantService.deleteTenant("acme");
```

The library:
1. Removes the tenant from the registry
2. Drops the database schema and all tables
3. Evicts the DataSource from cache

**⚠️ Warning**: Schema deletion is permanent and cannot be undone. Implement appropriate safeguards and backup strategies.

## Advanced Topics

### Connection Pooling

The library uses HikariCP for connection pooling. DataSources are cached per tenant for optimal performance:

```java
// DataSource is created once and cached
DataSource tenantDataSource = cache.getDataSource("acme");

// Subsequent requests reuse the cached DataSource
Connection conn = tenantDataSource.getConnection();
```

### Tenant Validation

Built-in validation prevents SQL injection and malicious tenant IDs:

```java
// Valid tenant IDs
"acme"           // ✓
"acme-corp"      // ✓
"acme_123"       // ✓

// Invalid tenant IDs
"acme; DROP TABLE users;" // ✗ SQL injection attempt
"acme--"                  // ✗ SQL comment pattern
"a".repeat(100)           // ✗ Exceeds max length
""                        // ✗ Empty string
null                      // ✗ Null value
```

### Error Handling

The library provides specific exceptions for different failure scenarios:

```java
try {
    tenantService.createTenant("acme");
} catch (TenantCreationException e) {
    // Handle tenant creation failure
    log.error("Failed to create tenant: {}", e.getMessage());
} catch (IllegalArgumentException e) {
    // Handle invalid tenant ID
    log.error("Invalid tenant ID: {}", e.getMessage());
}
```

### Logging

Enable debug logging to troubleshoot multi-tenancy issues:

```properties
logging.level.com.jovine360.multitenancy4j=DEBUG
logging.level.org.hibernate.SQL=DEBUG
```

Debug logs include:
- Tenant resolution events
- Schema routing decisions
- Connection acquisition
- DataSource cache operations

### Testing

#### Unit Tests with Tenant Context

```java
@Test
void shouldSaveCustomerToTenantSchema() {
    // Set tenant context
    TenantContext.setCurrentTenant("test-tenant");
    
    try {
        // Perform operations
        Customer customer = new Customer("John Doe", "john@test.com");
        customerRepository.save(customer);
        
        // Verify
        List<Customer> customers = customerRepository.findAll();
        assertThat(customers).hasSize(1);
    } finally {
        TenantContext.clear();
    }
}
```

#### Integration Tests

```java
@SpringBootTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class MultiTenantIntegrationTest {
    
    @Autowired
    private TenantService tenantService;
    
    @Autowired
    private CustomerRepository customerRepository;
    
    @Test
    void shouldIsolateDataBetweenTenants() {
        // Create tenants
        tenantService.createTenant("tenant-a");
        tenantService.createTenant("tenant-b");
        
        // Add data to tenant A
        TenantContext.setCurrentTenant("tenant-a");
        customerRepository.save(new Customer("Alice", "alice@a.com"));
        TenantContext.clear();
        
        // Add data to tenant B
        TenantContext.setCurrentTenant("tenant-b");
        customerRepository.save(new Customer("Bob", "bob@b.com"));
        TenantContext.clear();
        
        // Verify isolation
        TenantContext.setCurrentTenant("tenant-a");
        assertThat(customerRepository.findAll()).hasSize(1);
        TenantContext.clear();
        
        TenantContext.setCurrentTenant("tenant-b");
        assertThat(customerRepository.findAll()).hasSize(1);
        TenantContext.clear();
    }
}
```

## Examples

### Complete REST API Example

```java
@RestController
@RequestMapping("/api")
public class MultiTenantApiController {
    
    private final TenantService tenantService;
    private final CustomerRepository customerRepository;
    
    public MultiTenantApiController(
            TenantService tenantService,
            CustomerRepository customerRepository) {
        this.tenantService = tenantService;
        this.customerRepository = customerRepository;
    }
    
    // Tenant Management
    
    @PostMapping("/tenants")
    public ResponseEntity<Tenant> createTenant(@RequestBody CreateTenantRequest request) {
        Tenant tenant = tenantService.createTenant(request.getTenantId());
        return ResponseEntity.status(HttpStatus.CREATED).body(tenant);
    }
    
    @GetMapping("/tenants")
    public List<Tenant> listTenants() {
        return tenantService.listTenants();
    }
    
    @DeleteMapping("/tenants/{tenantId}")
    public ResponseEntity<Void> deleteTenant(@PathVariable String tenantId) {
        tenantService.deleteTenant(tenantId);
        return ResponseEntity.noContent().build();
    }
    
    // Tenant-Specific Operations
    
    @PostMapping("/customers")
    public ResponseEntity<Customer> createCustomer(@RequestBody Customer customer) {
        Customer saved = customerRepository.save(customer);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
    
    @GetMapping("/customers")
    public List<Customer> getCustomers() {
        return customerRepository.findAll();
    }
    
    @GetMapping("/customers/{id}")
    public ResponseEntity<Customer> getCustomer(@PathVariable Long id) {
        return customerRepository.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
}
```

### Async Operations with Tenant Context

```java
@Service
public class AsyncReportService {
    
    @Async
    public CompletableFuture<Report> generateReportAsync(String tenantId) {
        try {
            // Set tenant context for async thread
            TenantContext.setCurrentTenant(tenantId);
            
            // Generate report
            Report report = generateReport();
            
            return CompletableFuture.completedFuture(report);
        } finally {
            TenantContext.clear();
        }
    }
    
    private Report generateReport() {
        // Report generation logic
        return new Report();
    }
}
```

### Scheduled Tasks

```java
@Component
public class TenantMaintenanceScheduler {
    
    private final TenantService tenantService;
    
    public TenantMaintenanceScheduler(TenantService tenantService) {
        this.tenantService = tenantService;
    }
    
    @Scheduled(cron = "0 0 2 * * *") // Run at 2 AM daily
    public void performMaintenanceForAllTenants() {
        List<Tenant> tenants = tenantService.listTenants();
        
        for (Tenant tenant : tenants) {
            try {
                TenantContext.setCurrentTenant(tenant.getTenantId());
                performMaintenance();
            } finally {
                TenantContext.clear();
            }
        }
    }
    
    private void performMaintenance() {
        // Tenant-specific maintenance logic
    }
}
```

## Troubleshooting

### Common Issues

#### Hibernate cannot determine tenant ID

**Symptoms**: `NullPointerException` or "No tenant identifier" errors

**Solutions**:
- Verify `TenantResolver` is configured correctly
- Check that tenant header/JWT is present in requests
- Ensure `TenantContext` is set for background jobs

#### Schema not created for tenant

**Symptoms**: "Table doesn't exist" errors

**Solutions**:
- Verify `jovine.multitenancy4j.ddl-auto=update` is set
- Check database user has `CREATE SCHEMA` privileges
- Review logs for schema provisioning errors

#### Wrong schema data appears

**Symptoms**: Data from different tenants mixed together

**Solutions**:
- Ensure `TenantContext.clear()` is called after operations
- Check for static/global caching of EntityManagerFactory
- Verify tenant resolution is working correctly

#### Connection pool exhaustion

**Symptoms**: "Unable to acquire connection" errors

**Solutions**:
- Increase connection pool size in DataSource configuration
- Ensure connections are properly released
- Monitor active connections per tenant

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Setup

1. Clone the repository:
```bash
git clone https://github.com/josiah-orie/multitenancy4j.git
cd multitenancy4j
```

2. Build the project:
```bash
mvn clean install
```

3. Run tests:
```bash
mvn test
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- **Documentation**: [Developer Guide](developer_guide.md)
- **Issues**: [GitHub Issues](https://github.com/josiah-orie/multitenancy4j/issues)
- **Discussions**: [GitHub Discussions](https://github.com/josiah-orie/multitenancy4j/discussions)

## Acknowledgments

Built with:
- [Spring Boot](https://spring.io/projects/spring-boot)
- [Hibernate](https://hibernate.org/)
- [HikariCP](https://github.com/brettwooldridge/HikariCP)
- [Flyway](https://flywaydb.org/)

---

**Made with ❤️ for the Java community**
