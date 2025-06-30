## Introduction to OutWit.Common.Proxy

`OutWit.Common` provides the core interfaces (IProxyInterceptor, IProxyInvocation), models, and attributes (ProxyTargetAttribute) for creating and using compile-time proxies with the OutWit.Common.Proxy.Generator. This package is required at runtime to implement the interception logic. 

### Key Features

* **Compile-Time Safety**: All proxies are generated during compilation, providing maximum performance and type safety at runtime.
* **Decoupled by Design**: Your business logic interacts with clean interfaces, while cross-cutting concerns are neatly encapsulated in interceptors.
* **Rich Invocation Context**: The `IProxyInvocation` interface provides detailed metadata about every member call.

## Getting Started

This guide will walk you through all the steps to create your first proxy class.

### Step 1: Installation

You will need to install two packages: the core library and the generator.

```shell
dotnet add package OutWit.Common.Proxy
dotnet add package OutWit.Common.Proxy.Generator
```

### Step 2: Define an Interface
Create an interface for which you want to generate a proxy. Decorate it with the `[ProxyTarget]` attribute. You can specify a name for the generated class; if you don't, the name will default to `[InterfaceName]Proxy`.

```csharp
// MyApp.Services.IMyService.cs
using OutWit.Common.Proxy.Attributes;
using System.Threading.Tasks;

namespace MyApp.Services
{
    // The generator will create a class named "MyServiceProxy"
    [ProxyTarget("MyServiceProxy")]
    public interface IMyService
    {
        string GetGreeting(string name);
        Task DoWorkAsync();
    }
}
```

### Step 3: Implement the Interceptor
This is the central part of your logic. Create a class that implements `IProxyInterceptor`. The `Intercept` method will be called for every member access on your proxy object.

```csharp
// MyApp.Interceptors.LoggingInterceptor.cs
using OutWit.Common.Proxy.Interfaces;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace MyApp.Interceptors
{
    public class LoggingInterceptor : IProxyInterceptor // 
    {
        public void Intercept(IProxyInvocation invocation) // 
        {
            var paramsString = string.Join(", ", invocation.Parameters.Select(p => p?.ToString() ?? "null"));
            Console.WriteLine($"[LOG] Method invoked: {invocation.MethodName}({paramsString})");

            // --- Your logic goes here ---
            
            // Example: If the method should return a value, set it on the ReturnValue property
            if (invocation.MethodName == "GetGreeting")
            {
                var name = invocation.Parameters[0] as string;
                invocation.ReturnValue = $"Hello, {name}!"; // Set the return value
            }
            
            // Example: For async Task methods, you must return a completed task
            if (invocation.MethodName == "DoWorkAsync")
            {
                invocation.ReturnValue = Task.CompletedTask;
            }
        }
    }
}
```

### Step 4: Use the Proxy

Now you can create an instance of the generated MyServiceProxy class and pass your interceptor to it.

```csharp
// Program.cs
using MyApp.Services;
using MyApp.Interceptors;
using System;
using System.Threading.Tasks;

// The MyServiceProxy class was generated automatically!
IMyService service = new MyServiceProxy(new LoggingInterceptor());

// Use the proxy just as you would use a regular interface implementation
string greeting = service.GetGreeting("World");
Console.WriteLine(greeting);

await service.DoWorkAsync();

/*
Expected output:
[LOG] Method invoked: GetGreeting(World)
Hello, World!
[LOG] Method invoked: DoWorkAsync()
*/
```

## API Reference

### Namespace: `OutWit.Common.Proxy.Attributes`

#### `ProxyTargetAttribute`

An attribute used to mark interfaces for which a proxy class should be generated.

* **Constructor**: `ProxyTargetAttribute(string name = "")`
    * `name`: An optional name for the generated class. If not provided, a default name (`[InterfaceName]Proxy`) will be used.

### Namespace: `OutWit.Common.Proxy.Interfaces`

#### `IProxyInterceptor`

The main interface you must implement to define interception logic.

* **Method**: `void Intercept(IProxyInvocation invocation)` 
    * This method is called for every member invocation on the proxy object. The `invocation` parameter contains all the details of the call.

#### `IProxyInvocation`

An interface representing the information about a single invocation of a proxy member.

| Property                | Type         | Description                                                                 |
| ----------------------- | ------------ | --------------------------------------------------------------------------- |
| `MethodName`            | `string`     | The name of the invoked member (e.g., `DoWork`, `get_Name`, `add_MyEvent`). |
| `Parameters`            | `object[]`   | An array of arguments passed to the method.                               |
| `ParametersTypes`       | `string[]`   | An array of string representations of the parameter types.                 |
| `GenericArguments`      | `string[]`   | An array of string representations of the method's generic arguments.      |
| `HasReturnValue`        | `bool`       | `true` if a synchronous method has a non-void return type.               |
| `ReturnValue`           | `object`     | **Set this property** to provide a return value for the call.                     |
| `ReturnType`            | `string`     | A string representation of the return type.                                |
| `ReturnsTask`           | `bool`       | `true` if the method returns a non-generic `Task`.                         |
| `ReturnsTaskWithResult` | `bool`       | `true` if the method returns a generic `Task<T>`.                          |
| `TaskResultType`        | `string`     | The string representation of type `T` in `Task<T>`.                          |

### Namespace: `OutWit.Common.Proxy.Utils`

#### `ProxyUtils`

A static class providing extension methods for working with `IProxyInvocation`.

* **Methods**:
    * `Type[] GetParametersTypes(this IProxyInvocation me)`: Parses the `ParametersTypes` array and returns an array of `System.Type`.
    * `Type[] GetGenericArguments(this IProxyInvocation me)`: Parses the `GenericArguments` array and returns an array of `System.Type`.
    * `Type GetReturnType(this IProxyInvocation me)`: Parses the `ReturnType` string and returns the corresponding `System.Type`.

## Advanced Usage & Recipes

### Handling Return Values

Correctly handling return values in your interceptor is critical.

* **`void` methods**: No action is needed.
* **Synchronous (`TResult`) methods**: Assign a value to the `invocation.ReturnValue` property. The type must match the method's return type.
    ```csharp
    invocation.ReturnValue = 42; // For a method that returns int
    ```
* **Asynchronous (`Task`) methods**: Assign a completed task or a task that needs to be awaited to `invocation.ReturnValue`.
    ```csharp
    invocation.ReturnValue = Task.CompletedTask;
    ```
* **Asynchronous (`Task<TResult>`) methods**: Assign an instance of `Task<TResult>` to `invocation.ReturnValue`. The easiest way is to use `Task.FromResult`. **Do not assign the raw `TResult` value!**
    ```csharp
    // CORRECT
    invocation.ReturnValue = Task.FromResult(42);

    // INCORRECT
    // invocation.ReturnValue = 42; 
    ```

### Recipe: Asynchronous Caching

This example shows how to implement a simple cache for asynchronous methods.

```csharp
public class CachingInterceptor : IProxyInterceptor
{
    private readonly ConcurrentDictionary<string, object> _cache = new();

    public void Intercept(IProxyInvocation invocation)
    {
        // Generate a cache key from the method name and its parameters
        var cacheKey = $"{invocation.MethodName}_{string.Join("_", invocation.Parameters)}";

        // If the method returns a Task<T> and the value is in the cache...
        if (invocation.ReturnsTaskWithResult && _cache.TryGetValue(cacheKey, out var cachedValue))
        {
            Console.WriteLine($"[CACHE] HIT for key: {cacheKey}");
            invocation.ReturnValue = cachedValue; // cachedValue is already a Task<T>
            return;
        }

        Console.WriteLine($"[CACHE] MISS for key: {cacheKey}");
        
        // --- Logic to call the real service ---
        // In a real app, you would call the actual service here.
        // For this example, we just create a result.
        var resultTask = Task.FromResult(new Random().Next()); // Generate a "result"
        
        // Cache the task itself
        if (invocation.ReturnsTaskWithResult)
        {
            _cache[cacheKey] = resultTask;
        }
        
        invocation.ReturnValue = resultTask;
    }
}
```

### Recipe: Attribute-Based Authorization
You can inspect custom attributes on interface methods to perform checks.

#### 1. Create your custom attribute:

```csharp
[AttributeUsage(AttributeTargets.Method)]
public class RequiresRoleAttribute : Attribute
{
    public string Role { get; }
    public RequiresRoleAttribute(string role) => Role = role;
}
```

#### 2. Apply it to your interface:

```csharp
[ProxyTarget("SecureServiceProxy")]
public interface ISecretDataService
{
    [RequiresRole("Admin")]
    string GetSecretData();
}
```

#### 3. Implement the check in the interceptor:

```csharp
public class AuthInterceptor : IProxyInterceptor
{
    private readonly Type _interfaceType;

    public AuthInterceptor(Type interfaceType)
    {
        _interfaceType = interfaceType;
    }

    public void Intercept(IProxyInvocation invocation)
    {
        // Find the method on the original interface to read its attributes
        var methodInfo = _interfaceType.GetMethod(invocation.MethodName);
        var requiredRoleAttr = methodInfo?.GetCustomAttribute<RequiresRoleAttribute>();

        if (requiredRoleAttr != null)
        {
            // Logic to check the current user's role
            var currentUserHasRole = IsUserInRole(requiredRoleAttr.Role); 
            if (!currentUserHasRole)
            {
                throw new SecurityException($"User does not have required role: {requiredRoleAttr.Role}");
            }
        }

        // ... if the check passes, execute the main logic ...
        Console.WriteLine("Access granted!");
        invocation.ReturnValue = "This is secret data.";
    }

    private bool IsUserInRole(string role)
    {
        // Stub for a real role check
        return role == "Admin";
    }
}
```
