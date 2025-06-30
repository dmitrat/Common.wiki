#### Introduction to OutWit.Common

`OutWit.Common` is a zero-dependency foundational library for the.NET platform, designed to accelerate the development of robust and high-performance applications. It provides a set of ready-to-use components, utilities, and architectural patterns that solve common development tasks.  

The library is designed for broad compatibility, supporting various.NET versions from `netstandard2.0` to modern versions like `net9.0`. This makes it a versatile tool for both new and existing projects.  

#### Key Principles and Philosophy

`OutWit.Common` is built on several key ideas that define its architecture and API.

*   **"Smart Model" Pattern (`ModelBase`)**: The library's core element is the `ModelBase` abstract class. It serves as a foundation for creating domain models that come with built-in capabilities for deep value comparison, cloning, and debug-friendly string representation. This is not just a collection of utilities but a thoughtful approach to data modeling that reduces boilerplate code and increases reliability.
    
*   **Immutability and Safety**: The library actively promotes the use of immutable updates through the `With()` pattern. Instead of modifying an existing object's state, a copy is created with the necessary changes. This approach, borrowed from functional programming, helps avoid side effects, makes application state more predictable, and simplifies the development of multithreaded systems.  
    
*   **Fluent and Discoverable API**: The extensive use of extension methods allows for creating intuitive and easily readable code. Methods logically chain together in call sequences, making the API more "discoverable" through IntelliSense and lowering the entry barrier for new developers.
    
*   **Performance and Optimization**: Despite its rich functionality, the library places a strong emphasis on performance. Caching mechanisms (e.g., for `ToString()` generation), parallel data processing (`SplitParallel`), and efficient binary conversions are used in key areas to ensure high-speed execution of critical operations.  
    

#### Installation

The `OutWit.Common` library is distributed as a NuGet package. Use one of the following methods to install it in your project.

**.NET CLI:**

```
dotnet add package OutWit.Common
```

**Package Manager Console:**

```
Install-Package OutWit.Common
```

**Visual Studio UI:**

1.  Right-click on your project in Solution Explorer and select "Manage NuGet Packages...".
    
2.  Go to the "Browse" tab.
    
3.  In the search bar, type `OutWit.Common`.
    
4.  Select the package from the list and click "Install".