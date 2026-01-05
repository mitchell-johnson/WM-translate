# webMethods to C# Microservices Migration Guide

## AI-Assisted Translation Guidelines

This document provides comprehensive guidelines for using AI to translate webMethods Integration Server services into C# .NET microservices.

---

## Table of Contents

1. [Understanding webMethods Package Structure](#1-understanding-webmethods-package-structure)
2. [Export Zip Anatomy](#2-export-zip-anatomy)
3. [Concept Mapping: webMethods to C#](#3-concept-mapping-webmethods-to-c)
4. [Pre-Migration Analysis](#4-pre-migration-analysis)
5. [AI Prompt Templates](#5-ai-prompt-templates)
6. [Step-by-Step Migration Process](#6-step-by-step-migration-process)
7. [Code Generation Patterns](#7-code-generation-patterns)
8. [Handling Common webMethods Constructs](#8-handling-common-webmethods-constructs)
9. [Testing and Validation](#9-testing-and-validation)
10. [Best Practices](#10-best-practices)

---

## 1. Understanding webMethods Package Structure

### 1.1 What is a webMethods Package?

A webMethods package is a deployable unit containing:
- **Flow Services**: Visual programming constructs (XML-based)
- **Java Services**: Custom Java code
- **Document Types**: Data structure definitions (similar to DTOs)
- **Specifications**: Interface contracts
- **Triggers**: Event listeners and subscribers
- **Adapter Connections**: External system configurations

### 1.2 Package Hierarchy

```
PackageName/
├── ns/                          # Namespace folder (contains all services)
│   └── folderName/
│       ├── serviceName/
│       │   ├── node.ndf         # Service metadata
│       │   └── flow.xml         # Flow service definition
│       └── documentType/
│           └── node.ndf         # Document type definition
├── code/                        # Java source code
│   └── source/
│       └── packageName/
│           └── ClassName.java
├── manifest.v3                  # Package manifest
└── package.properties           # Package configuration
```

---

## 2. Export Zip Anatomy

### 2.1 Extracting the Export

When you export a webMethods package, you receive a ZIP file. Extract it to analyze:

```bash
unzip PackageName.zip -d PackageName_extracted
```

### 2.2 Critical Files to Analyze

| File/Folder | Purpose | Migration Relevance |
|-------------|---------|---------------------|
| `ns/**/*.ndf` | Node definition files | Contains service signatures, I/O parameters |
| `ns/**/flow.xml` | Flow service logic | **Primary translation target** |
| `code/source/**/*.java` | Java services | Direct code migration |
| `manifest.v3` | Dependencies | Identify required packages |
| `config/**` | Configurations | Environment-specific settings |

### 2.3 Understanding node.ndf Files

The `node.ndf` file is an XML file containing:
- Service signature (inputs/outputs)
- Service type (flow, java, spec)
- ACL (access control)
- Audit settings

**Example node.ndf structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Values version="2.0">
  <value name="node_type">service</value>
  <value name="svc_type">flow</value>
  <value name="svc_sig">folderName.serviceName:serviceSignature</value>
  <record name="svc_sig_v2">
    <record name="sig_in">
      <value name="field_name">inputField1</value>
      <value name="field_type">string</value>
    </record>
    <record name="sig_out">
      <value name="field_name">outputField1</value>
      <value name="field_type">record</value>
    </record>
  </record>
</Values>
```

### 2.4 Understanding flow.xml Files

Flow services are the core logic. The `flow.xml` contains:
- INVOKE steps (calling other services)
- MAP steps (data transformations)
- BRANCH steps (conditional logic)
- LOOP steps (iteration)
- SEQUENCE steps (grouping)
- EXIT steps (return/throw)

**Example flow.xml structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<FLOW VERSION="3.0">
  <SEQUENCE>
    <MAP>
      <MAPSET field="pipeline/outputField">
        <MAPVALUE value="pipeline/inputField"/>
      </MAPSET>
    </MAP>
    <INVOKE SERVICE="pub.string:concat">
      <MAP>
        <MAPCOPY from="/inString1" to="/inString1"/>
        <MAPCOPY from="/inString2" to="/inString2"/>
      </MAP>
    </INVOKE>
    <BRANCH SWITCH="/conditionField">
      <SEQUENCE LABEL="value1">
        <!-- Logic for condition value1 -->
      </SEQUENCE>
      <SEQUENCE LABEL="$default">
        <!-- Default logic -->
      </SEQUENCE>
    </BRANCH>
  </SEQUENCE>
</FLOW>
```

---

## 3. Concept Mapping: webMethods to C#

### 3.1 Core Concepts

| webMethods Concept | C# Equivalent | Notes |
|--------------------|---------------|-------|
| Package | .NET Project/Assembly | One package = one microservice project |
| Folder | Namespace | Maintain hierarchy |
| Flow Service | Method/Service Class | Async methods preferred |
| Java Service | Method/Service Class | Direct translation |
| Document Type | Class/Record/DTO | Use C# records for immutable types |
| Pipeline | Method Parameters + Return | Transform to strongly-typed I/O |
| pub.* Services | .NET Standard Library | Map to equivalent .NET methods |
| JDBC Adapter | Entity Framework/Dapper | ORM or micro-ORM |
| JMS Trigger | Message Queue Consumer | RabbitMQ, Azure Service Bus, etc. |
| HTTP Port | ASP.NET Controller | REST API endpoints |

### 3.2 Flow Steps to C# Constructs

| Flow Step | C# Equivalent |
|-----------|---------------|
| INVOKE | Method call (await for async) |
| MAP | Object mapping (AutoMapper or manual) |
| BRANCH | `if`/`else` or `switch` statement |
| LOOP | `foreach` or `for` loop |
| SEQUENCE | Method body / code block |
| EXIT (signal SUCCESS) | `return` statement |
| EXIT (signal FAILURE) | `throw new Exception()` |
| REPEAT | `while` or `do-while` loop |
| TRY-CATCH | `try-catch-finally` block |

### 3.3 Built-in Services Mapping (pub.*)

| webMethods Service | C# Equivalent |
|--------------------|---------------|
| `pub.string:concat` | `string.Concat()` or `$"{a}{b}"` |
| `pub.string:substring` | `str.Substring()` |
| `pub.string:replace` | `str.Replace()` |
| `pub.string:toLower` | `str.ToLower()` |
| `pub.string:toUpper` | `str.ToUpper()` |
| `pub.string:trim` | `str.Trim()` |
| `pub.list:*` | LINQ methods |
| `pub.math:*` | `System.Math` class |
| `pub.date:*` | `DateTime` / `DateTimeOffset` |
| `pub.io:*` | `System.IO` namespace |
| `pub.xml:*` | `System.Xml.Linq` (XDocument) |
| `pub.json:*` | `System.Text.Json` |
| `pub.flow:debugLog` | `ILogger.Log*()` |
| `pub.flow:getLastError` | Exception handling |
| `pub.flow:throwExceptionForRetry` | `throw` with retry policy |

---

## 4. Pre-Migration Analysis

### 4.1 Package Inventory Checklist

Before starting migration, document:

```markdown
## Package Analysis: [PackageName]

### Services Inventory
- [ ] Total Flow Services: ___
- [ ] Total Java Services: ___
- [ ] Total Document Types: ___
- [ ] Total Specifications: ___

### Dependencies
- [ ] Internal package dependencies: ___
- [ ] External package dependencies (pub.*, WmART, etc.): ___
- [ ] Adapter connections (JDBC, SAP, etc.): ___

### Complexity Assessment
- [ ] Services with 50+ flow steps: ___
- [ ] Services calling external systems: ___
- [ ] Services with complex transformations: ___

### External Integrations
- [ ] Database connections: ___
- [ ] HTTP/REST calls: ___
- [ ] File system operations: ___
- [ ] Message queue interactions: ___
```

### 4.2 Dependency Graph

Create a service dependency graph to determine migration order:

```
ServiceA
├── calls → ServiceB
├── calls → ServiceC
│   └── calls → ServiceD
└── calls → pub.string:concat
```

**Migration Rule**: Migrate leaf services (no dependencies) first, then work upward.

---

## 5. AI Prompt Templates

### 5.1 Master Prompt for Service Translation

Use this prompt structure when asking AI to translate a webMethods service:

```
You are translating a webMethods Integration Server service to C# .NET 8.

## Source Service Information
- **Package**: [PackageName]
- **Service Path**: [folder.subfolder:serviceName]
- **Service Type**: [Flow/Java]

## Input Parameters
[Paste the input signature from node.ndf or describe the inputs]

## Output Parameters
[Paste the output signature from node.ndf or describe the outputs]

## Service Logic (flow.xml or Java code)
```xml
[Paste the flow.xml content or Java code here]
```

## Translation Requirements
1. Create a C# service class with async methods
2. Use dependency injection for external dependencies
3. Map all inputs to strongly-typed parameters
4. Map all outputs to a strongly-typed response object
5. Preserve all business logic exactly
6. Add appropriate exception handling
7. Add logging statements where pub.flow:debugLog was used
8. Follow C# naming conventions (PascalCase for methods, camelCase for parameters)

## Target Architecture
- Framework: .NET 8
- Pattern: [Repository/Service/Controller pattern]
- DI Container: Microsoft.Extensions.DependencyInjection
- Logging: Microsoft.Extensions.Logging
- HTTP Client: IHttpClientFactory
- Database: [Entity Framework Core / Dapper]

Please provide:
1. The C# service class
2. The DTO classes for input/output
3. The service interface
4. Any required extension methods or helpers
```

### 5.2 Document Type Translation Prompt

```
Translate this webMethods Document Type to a C# class/record.

## Document Type Definition (node.ndf)
```xml
[Paste the document type node.ndf content]
```

## Requirements
1. Use C# record types for immutable data
2. Use appropriate C# types (string, int, DateTime, etc.)
3. Handle nullable fields appropriately
4. Add System.Text.Json attributes for serialization if needed
5. Follow C# naming conventions

Please provide:
1. The C# record/class definition
2. Any nested types required
```

### 5.3 Flow Logic Analysis Prompt

```
Analyze this webMethods flow.xml and explain the business logic step by step.

```xml
[Paste flow.xml content]
```

Please provide:
1. A plain-English description of what this service does
2. The sequence of operations
3. All conditional branches and their conditions
4. All loops and what they iterate over
5. All external service calls
6. Any error handling logic
7. The final output construction
```

### 5.4 Complex Mapping Translation Prompt

```
Translate this webMethods MAP step to C# code.

## MAP Step XML
```xml
[Paste the MAP element from flow.xml]
```

## Source Document Structure
[Describe or paste the input document type]

## Target Document Structure
[Describe or paste the output document type]

## Requirements
1. Preserve all field mappings exactly
2. Handle any transformers (concat, lookup, etc.)
3. Handle nested document mappings
4. Handle list/array mappings
5. Handle null/empty checks appropriately
```

### 5.5 Batch Service Translation Prompt

When translating multiple related services:

```
I need to translate a group of related webMethods services to C#.

## Services to Translate
1. [folder:service1] - [brief description]
2. [folder:service2] - [brief description]
3. [folder:service3] - [brief description]

## Shared Document Types
[List any document types shared between services]

## Service Definitions
### Service 1: [folder:service1]
```xml
[flow.xml content]
```

### Service 2: [folder:service2]
```xml
[flow.xml content]
```

[Continue for all services]

## Requirements
1. Create a single C# service class containing all methods
2. Identify and extract shared logic into private helper methods
3. Create shared DTOs used across methods
4. Ensure consistent naming and patterns across all methods
```

---

## 6. Step-by-Step Migration Process

### 6.1 Phase 1: Extract and Analyze

```
Step 1.1: Extract the webMethods export ZIP
Step 1.2: Inventory all services, document types, and dependencies
Step 1.3: Create a dependency graph
Step 1.4: Identify migration order (leaf services first)
Step 1.5: Document all external integrations (databases, APIs, queues)
```

### 6.2 Phase 2: Project Setup

```
Step 2.1: Create .NET solution structure
  - MySolution.sln
  - src/
    - MyService.Api/           (ASP.NET Web API)
    - MyService.Core/          (Business logic)
    - MyService.Infrastructure/(Data access, external services)
    - MyService.Contracts/     (DTOs, interfaces)
  - tests/
    - MyService.Tests/

Step 2.2: Configure dependency injection
Step 2.3: Set up logging (Serilog recommended)
Step 2.4: Configure HTTP clients for external APIs
Step 2.5: Set up database context if needed
```

### 6.3 Phase 3: Document Type Migration

```
Step 3.1: Extract all document types from ns/**/node.ndf files
Step 3.2: Use AI to translate each to C# records/classes
Step 3.3: Place in MyService.Contracts project
Step 3.4: Add JSON serialization attributes as needed
Step 3.5: Generate validation logic if required
```

### 6.4 Phase 4: Service Translation

```
Step 4.1: Start with leaf services (no internal dependencies)
Step 4.2: For each service:
  a. Extract node.ndf (signature) and flow.xml (logic)
  b. Use AI prompt template to translate
  c. Review and refine the generated code
  d. Add unit tests
  e. Mark as migrated in tracking document
Step 4.3: Move to services that depend on migrated services
Step 4.4: Repeat until all services are migrated
```

### 6.5 Phase 5: Integration Layer

```
Step 5.1: Create ASP.NET controllers for HTTP-exposed services
Step 5.2: Set up message queue consumers for trigger replacements
Step 5.3: Configure adapter replacements (JDBC → EF Core, etc.)
Step 5.4: Implement authentication/authorization
```

### 6.6 Phase 6: Testing and Validation

```
Step 6.1: Unit test all migrated services
Step 6.2: Integration test external connections
Step 6.3: Compare outputs with original webMethods services
Step 6.4: Performance testing
Step 6.5: Security review
```

---

## 7. Code Generation Patterns

### 7.1 Service Class Template

```csharp
using Microsoft.Extensions.Logging;

namespace MyService.Core.Services;

public interface IMyFlowService
{
    Task<MyOutputDto> ExecuteAsync(MyInputDto input, CancellationToken cancellationToken = default);
}

public class MyFlowService : IMyFlowService
{
    private readonly ILogger<MyFlowService> _logger;
    private readonly IExternalService _externalService;
    private readonly IRepository _repository;

    public MyFlowService(
        ILogger<MyFlowService> logger,
        IExternalService externalService,
        IRepository repository)
    {
        _logger = logger;
        _externalService = externalService;
        _repository = repository;
    }

    public async Task<MyOutputDto> ExecuteAsync(MyInputDto input, CancellationToken cancellationToken = default)
    {
        _logger.LogDebug("Starting MyFlowService with input: {@Input}", input);

        try
        {
            // Translated flow logic here

            _logger.LogDebug("MyFlowService completed successfully");
            return new MyOutputDto { /* ... */ };
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error in MyFlowService");
            throw;
        }
    }
}
```

### 7.2 DTO Template

```csharp
using System.Text.Json.Serialization;

namespace MyService.Contracts;

/// <summary>
/// Translated from webMethods Document Type: folder.docType:MyDocument
/// </summary>
public record MyDocumentDto
{
    [JsonPropertyName("fieldName")]
    public required string FieldName { get; init; }

    [JsonPropertyName("optionalField")]
    public string? OptionalField { get; init; }

    [JsonPropertyName("nestedDoc")]
    public NestedDocumentDto? NestedDocument { get; init; }

    [JsonPropertyName("itemList")]
    public List<ItemDto> Items { get; init; } = [];
}
```

### 7.3 Controller Template

```csharp
using Microsoft.AspNetCore.Mvc;

namespace MyService.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class MyController : ControllerBase
{
    private readonly IMyFlowService _service;
    private readonly ILogger<MyController> _logger;

    public MyController(IMyFlowService service, ILogger<MyController> logger)
    {
        _service = service;
        _logger = logger;
    }

    /// <summary>
    /// Migrated from: folder.subfolder:myService
    /// </summary>
    [HttpPost("execute")]
    public async Task<ActionResult<MyOutputDto>> Execute(
        [FromBody] MyInputDto input,
        CancellationToken cancellationToken)
    {
        var result = await _service.ExecuteAsync(input, cancellationToken);
        return Ok(result);
    }
}
```

---

## 8. Handling Common webMethods Constructs

### 8.1 Pipeline Variable Access

**webMethods:**
```xml
<MAPVALUE field="pipeline/myVariable"/>
```

**C#:**
```csharp
// Pipeline variables become method parameters or local variables
var myVariable = input.MyVariable;
```

### 8.2 BRANCH with Expressions

**webMethods:**
```xml
<BRANCH SWITCH="/status" LABELEXPRESSIONS="true">
  <SEQUENCE LABEL="%/status% == 'ACTIVE'">
    <!-- Active logic -->
  </SEQUENCE>
  <SEQUENCE LABEL="$default">
    <!-- Default logic -->
  </SEQUENCE>
</BRANCH>
```

**C#:**
```csharp
if (status == "ACTIVE")
{
    // Active logic
}
else
{
    // Default logic
}
```

### 8.3 LOOP Over Document List

**webMethods:**
```xml
<LOOP IN="/documentList">
  <SEQUENCE>
    <INVOKE SERVICE="processItem"/>
  </SEQUENCE>
</LOOP>
```

**C#:**
```csharp
foreach (var item in documentList)
{
    await ProcessItemAsync(item, cancellationToken);
}
```

### 8.4 TRY-CATCH Blocks

**webMethods:**
```xml
<SEQUENCE EXIT-ON="FAILURE">
  <!-- Main logic -->
</SEQUENCE>
<!-- After sequence - only reached on success -->
```

**C#:**
```csharp
try
{
    // Main logic
    // Continues to after sequence on success
}
catch (Exception ex)
{
    // Handle failure or rethrow
    throw;
}
```

### 8.5 MAP with Transformers

**webMethods:**
```xml
<MAP>
  <MAPSET field="/fullName">
    <MAPVALUE transformer="concat" value="/firstName"/>
    <MAPLITERAL value=" "/>
    <MAPVALUE value="/lastName"/>
  </MAPSET>
</MAP>
```

**C#:**
```csharp
var fullName = $"{firstName} {lastName}";
// or
var fullName = string.Concat(firstName, " ", lastName);
```

### 8.6 Service Specifications (Invoke Signature)

**webMethods Spec:**
```xml
<record name="sig_in">
  <value name="customerId">string</value>
  <value name="includeHistory">boolean</value>
</record>
<record name="sig_out">
  <value name="customer">record</value>
  <value name="errorMessage">string</value>
</record>
```

**C# Interface:**
```csharp
public interface ICustomerService
{
    Task<CustomerResponse> GetCustomerAsync(CustomerRequest request, CancellationToken ct);
}

public record CustomerRequest(string CustomerId, bool IncludeHistory);
public record CustomerResponse(CustomerDto? Customer, string? ErrorMessage);
```

### 8.7 Adapter Services (JDBC Example)

**webMethods JDBC Adapter:**
```xml
<INVOKE SERVICE="myAdapter.myConnection:selectCustomer">
  <MAP>
    <MAPCOPY from="/customerId" to="/input/customerId"/>
  </MAP>
</INVOKE>
```

**C# with Entity Framework:**
```csharp
public async Task<Customer?> GetCustomerAsync(string customerId, CancellationToken ct)
{
    return await _dbContext.Customers
        .FirstOrDefaultAsync(c => c.CustomerId == customerId, ct);
}
```

**C# with Dapper:**
```csharp
public async Task<Customer?> GetCustomerAsync(string customerId, CancellationToken ct)
{
    using var connection = _connectionFactory.CreateConnection();
    return await connection.QueryFirstOrDefaultAsync<Customer>(
        "SELECT * FROM Customers WHERE CustomerId = @CustomerId",
        new { CustomerId = customerId });
}
```

### 8.8 pub.flow:debugLog

**webMethods:**
```xml
<INVOKE SERVICE="pub.flow:debugLog">
  <MAP>
    <MAPLITERAL field="/message" value="Processing customer"/>
    <MAPCOPY from="/customerId" to="/function"/>
  </MAP>
</INVOKE>
```

**C#:**
```csharp
_logger.LogDebug("Processing customer: {CustomerId}", customerId);
```

### 8.9 pub.flow:getLastError

**webMethods:**
```xml
<INVOKE SERVICE="pub.flow:getLastError"/>
<MAP>
  <MAPCOPY from="/lastError/error" to="/errorMessage"/>
</MAP>
```

**C#:**
```csharp
catch (Exception ex)
{
    var errorMessage = ex.Message;
    // or for full details
    var errorMessage = ex.ToString();
}
```

---

## 9. Testing and Validation

### 9.1 Unit Test Template

```csharp
using Xunit;
using Moq;
using FluentAssertions;

namespace MyService.Tests;

public class MyFlowServiceTests
{
    private readonly Mock<ILogger<MyFlowService>> _loggerMock;
    private readonly Mock<IExternalService> _externalServiceMock;
    private readonly MyFlowService _service;

    public MyFlowServiceTests()
    {
        _loggerMock = new Mock<ILogger<MyFlowService>>();
        _externalServiceMock = new Mock<IExternalService>();
        _service = new MyFlowService(_loggerMock.Object, _externalServiceMock.Object);
    }

    [Fact]
    public async Task ExecuteAsync_WithValidInput_ReturnsExpectedOutput()
    {
        // Arrange
        var input = new MyInputDto { /* ... */ };

        // Act
        var result = await _service.ExecuteAsync(input);

        // Assert
        result.Should().NotBeNull();
        result.SomeField.Should().Be("expected value");
    }

    [Fact]
    public async Task ExecuteAsync_WithInvalidInput_ThrowsException()
    {
        // Arrange
        var input = new MyInputDto { /* invalid data */ };

        // Act & Assert
        await Assert.ThrowsAsync<ValidationException>(
            () => _service.ExecuteAsync(input));
    }
}
```

### 9.2 Comparison Testing Strategy

To validate that the C# implementation matches the original webMethods service:

1. **Capture webMethods Test Cases**
   - Document all test inputs and expected outputs from webMethods
   - Export sample pipeline data before and after service execution

2. **Replay in C#**
   - Create test cases using the same inputs
   - Assert that outputs match exactly (or within acceptable tolerance)

3. **Edge Cases**
   - Null/empty inputs
   - Maximum length strings
   - Boundary values for numbers
   - Special characters
   - Unicode content

### 9.3 Integration Test Checklist

```markdown
- [ ] Database connections work correctly
- [ ] HTTP client calls reach correct endpoints
- [ ] Authentication/authorization is enforced
- [ ] Error responses match expected format
- [ ] Logging captures appropriate detail
- [ ] Performance is acceptable (compare to webMethods baseline)
```

---

## 10. Best Practices

### 10.1 Migration Best Practices

1. **Preserve Business Logic Exactly**
   - Don't "improve" or refactor during migration
   - Match behavior first, optimize later

2. **Maintain Traceability**
   - Add comments referencing original webMethods service path
   - Keep a mapping document

3. **Incremental Migration**
   - Migrate one service at a time
   - Validate each before moving on

4. **Version Control Everything**
   - Commit after each service migration
   - Tag milestones

### 10.2 AI Usage Best Practices

1. **Provide Complete Context**
   - Include both node.ndf and flow.xml
   - Describe all dependencies

2. **Review All Generated Code**
   - AI may miss nuances
   - Validate business logic correctness

3. **Iterate on Complex Services**
   - Break complex services into smaller prompts
   - Translate step by step

4. **Use Consistent Prompts**
   - Standardize on prompt templates
   - Document any project-specific modifications

### 10.3 Common Pitfalls to Avoid

| Pitfall | Solution |
|---------|----------|
| Losing null handling logic | Explicitly handle nullables in C# |
| Different string comparison behavior | Use `StringComparison.OrdinalIgnoreCase` where needed |
| Missing exception translation | Map webMethods exceptions to C# equivalents |
| Losing transaction scope | Use `TransactionScope` or EF Core transactions |
| Date/time zone issues | Use `DateTimeOffset` and explicit time zone handling |
| Encoding differences | Ensure UTF-8 throughout |

### 10.4 Performance Considerations

1. **Async All the Way**
   - Use `async`/`await` for I/O operations
   - Avoid `.Result` or `.Wait()` blocking calls

2. **Connection Pooling**
   - Use `IHttpClientFactory` for HTTP clients
   - Configure database connection pools appropriately

3. **Caching**
   - Implement caching for frequently accessed data
   - Use `IMemoryCache` or distributed cache

4. **Batch Operations**
   - Convert loops with individual calls to batch operations where possible

---

## Appendix A: Quick Reference Cards

### A.1 Flow Step Translation Quick Reference

| Flow Step | C# Pattern |
|-----------|------------|
| `<INVOKE SERVICE="x"/>` | `await _xService.ExecuteAsync()` |
| `<MAP>...</MAP>` | Object initialization / property assignment |
| `<BRANCH SWITCH="x">` | `switch (x)` or `if/else` |
| `<LOOP IN="list">` | `foreach (var item in list)` |
| `<SEQUENCE>` | Code block `{ }` |
| `<EXIT SIGNAL="SUCCESS"/>` | `return result;` |
| `<EXIT SIGNAL="FAILURE"/>` | `throw new Exception();` |
| `<REPEAT COUNT="n">` | `for (int i = 0; i < n; i++)` |
| `<REPEAT UNTIL="cond">` | `while (!condition)` |

### A.2 pub.* Services Quick Reference

| webMethods | C# |
|------------|---|
| `pub.string:concat(s1,s2)` | `$"{s1}{s2}"` |
| `pub.string:length(s)` | `s.Length` |
| `pub.string:indexOf(s,sub)` | `s.IndexOf(sub)` |
| `pub.string:substring(s,b,e)` | `s.Substring(b, e-b)` |
| `pub.string:replace(s,o,n)` | `s.Replace(o, n)` |
| `pub.string:tokenize(s,d)` | `s.Split(d)` |
| `pub.list:appendToList(l,o)` | `l.Add(o)` |
| `pub.list:sizeOfList(l)` | `l.Count` |
| `pub.math:addInts(a,b)` | `a + b` |
| `pub.date:getCurrentDate()` | `DateTime.Now` |
| `pub.date:formatDate(d,p)` | `d.ToString(p)` |

---

## Appendix B: Project Structure Template

```
MySolution/
├── src/
│   ├── MyService.Api/
│   │   ├── Controllers/
│   │   ├── Program.cs
│   │   └── appsettings.json
│   ├── MyService.Core/
│   │   ├── Services/
│   │   │   └── [Migrated Flow Services]
│   │   └── Interfaces/
│   ├── MyService.Infrastructure/
│   │   ├── Data/
│   │   ├── ExternalServices/
│   │   └── Repositories/
│   └── MyService.Contracts/
│       └── [Migrated Document Types as DTOs]
├── tests/
│   ├── MyService.UnitTests/
│   └── MyService.IntegrationTests/
├── docs/
│   └── migration-tracking.md
└── MySolution.sln
```

---

## Appendix C: Migration Tracking Template

```markdown
# Migration Tracking: [PackageName]

## Overall Progress
- Total Services: ___
- Migrated: ___
- In Progress: ___
- Remaining: ___

## Services

| Original Path | C# Class | Status | Notes |
|---------------|----------|--------|-------|
| folder:service1 | MyService.cs | ✅ Done | |
| folder:service2 | MyOtherService.cs | 🔄 In Progress | Complex mapping |
| folder:service3 | - | ⏳ Pending | Depends on service1 |

## Document Types

| Original Path | C# Type | Status |
|---------------|---------|--------|
| docs:MyDoc | MyDocDto.cs | ✅ Done |

## Issues & Decisions

| Issue | Resolution | Date |
|-------|------------|------|
| How to handle custom adapter X? | Use HttpClient with custom handler | 2024-01-15 |
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | - | Initial version |

---

*This guide is designed to be a living document. Update it as new patterns and solutions are discovered during migration.*
