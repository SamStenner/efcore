# Repositorio

[![estado de compilación](https://img.shields.io/azure-devops/build/dnceng-public/public/17/main)](https://dev.azure.com/dnceng-public/public/_build?definitionId=17) [![resultados de pruebas](https://img.shields.io/azure-devops/tests/dnceng-public/public/17/main)](https://dev.azure.com/dnceng-public/public/_build?definitionId=17)

Este repositorio alberga los siguientes proyectos de la [.NET Foundation](https://dotnetfoundation.org/). Estos proyectos son mantenidos por [Microsoft](https://github.com/microsoft) y están licenciados bajo la [Licencia MIT](LICENSE.txt).

* [Entity Framework Core](#entity-framework-core)
* [Microsoft.Data.Sqlite](#microsoftdatasqlite)

## <img alt="EF" src="./logo/ef-logo.png" width="32"/> Entity Framework Core

[![última versión](https://img.shields.io/nuget/v/Microsoft.EntityFrameworkCore)](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore) [![versión preliminar](https://img.shields.io/nuget/vpre/Microsoft.EntityFrameworkCore)](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore/absoluteLatest) [![descargas](https://img.shields.io/nuget/dt/Microsoft.EntityFrameworkCore)](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore)

EF Core es un mapeador objeto–base de datos moderno para .NET. Admite consultas LINQ, seguimiento de cambios, actualizaciones y migraciones de esquema. EF Core funciona con SQL Server, Azure SQL Database, SQLite, Azure Cosmos DB, MariaDB, MySQL, PostgreSQL y otras bases de datos a través de una API de complementos de proveedor.

### Instalación

EF Core está disponible en [NuGet](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore). Instala el paquete del proveedor correspondiente a tu base de datos de destino. Consulta la [lista de proveedores](https://docs.microsoft.com/ef/core/providers/) en la documentación para bases de datos adicionales.

```sh
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Cosmos
```

Usa la opción `--version` para especificar una [versión preliminar](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore/absoluteLatest) a instalar.

### Compilaciones diarias

Recomendamos usar las [compilaciones diarias](docs/DailyBuilds.md) para obtener el código más reciente y proporcionar comentarios sobre EF Core. Estas compilaciones contienen las últimas características y correcciones de errores; las vistas previas y los lanzamientos oficiales van con un rezago significativo.

### Uso básico

El siguiente código demuestra el uso básico de EF Core. Para un tutorial completo sobre cómo configurar el `DbContext`, definir el modelo y crear la base de datos, consulta [introducción](https://docs.microsoft.com/ef/core/get-started/) en la documentación.

```cs
using var db = new BloggingContext();

// Inserción de datos en la base de datos
db.Add(new Blog { Url = "http://blogs.msdn.com/adonet" });
db.SaveChanges();

// Consulta
var blog = db.Blogs
    .OrderBy(b => b.BlogId)
    .First();

// Actualización
blog.Url = "https://devblogs.microsoft.com/dotnet";
blog.Posts.Add(
    new Post
    {
        Title = "Hello World",
        Content = "¡Escribí una aplicación usando EF Core!"
    });
db.SaveChanges();

// Eliminación
db.Remove(blog);
db.SaveChanges();
```

### Compilar desde el código fuente

La mayoría de las personas usan EF Core instalando paquetes de NuGet precompilados, como se muestra arriba. Alternativamente, [el código puede compilarse y los paquetes pueden crearse directamente en tu máquina de desarrollo](./docs/getting-and-building-the-code.md).

### Contribuciones

Aceptamos pull requests de la comunidad para correcciones de errores, mejoras y documentación. Consulta [Cómo contribuir](./.github/CONTRIBUTING.md) para más información.

### Obtener soporte

Si tienes una pregunta específica sobre el uso de estos proyectos, te recomendamos [hacerla en Stack Overflow](https://stackoverflow.com/questions/tagged/entity-framework-core*?tab=Votes). Si encuentras un error o deseas solicitar una característica, [crea un issue](https://github.com/dotnet/efcore/issues/new/choose). Para más detalles, consulta [obtener soporte](.github/SUPPORT.md).

## Microsoft.Data.Sqlite

[![última versión](https://img.shields.io/nuget/v/Microsoft.Data.Sqlite)](https://www.nuget.org/packages/Microsoft.Data.Sqlite) [![versión preliminar](https://img.shields.io/nuget/vpre/Microsoft.Data.Sqlite)](https://www.nuget.org/packages/Microsoft.Data.Sqlite/absoluteLatest) [![descargas](https://img.shields.io/nuget/dt/Microsoft.Data.Sqlite.Core)](https://www.nuget.org/packages/Microsoft.Data.Sqlite)

Microsoft.Data.Sqlite es un proveedor ADO.NET ligero para SQLite. El proveedor de EF Core para SQLite está construido sobre esta biblioteca. Sin embargo, también puede usarse de forma independiente o con otras bibliotecas de acceso a datos.

### Instalación

La última versión estable está disponible en [NuGet](https://www.nuget.org/packages/Microsoft.Data.Sqlite).

```sh
dotnet add package Microsoft.Data.Sqlite
```

Usa la opción `--version` para especificar una [versión preliminar](https://www.nuget.org/packages/Microsoft.Data.Sqlite/absoluteLatest) a instalar.

### Compilaciones diarias

Recomendamos usar las [compilaciones diarias](docs/DailyBuilds.md) para obtener el código más reciente y proporcionar comentarios sobre Microsoft.Data.Sqlite. Estas compilaciones contienen las últimas características y correcciones de errores; las vistas previas y los lanzamientos oficiales van con un rezago significativo.

### Uso básico

Esta biblioteca implementa las abstracciones comunes de [ADO.NET](https://docs.microsoft.com/dotnet/framework/data/adonet/) para conexiones, comandos, lectores de datos, etc. Para más información, consulta [Microsoft.Data.Sqlite](https://docs.microsoft.com/dotnet/standard/data/sqlite/) en Microsoft Docs.

```cs
using var connection = new SqliteConnection("Data Source=Blogs.db");
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "SELECT Url FROM Blogs";

using var reader = command.ExecuteReader();
while (reader.Read())
{
    var url = reader.GetString(0);
}
```

### Compilar desde el código fuente

La mayoría de las personas usan Microsoft.Data.Sqlite instalando paquetes de NuGet precompilados, como se muestra arriba. Alternativamente, [el código puede compilarse y los paquetes pueden crearse directamente en tu máquina de desarrollo](./docs/getting-and-building-the-code.md).

### Contribuciones

Aceptamos pull requests de la comunidad para correcciones de errores, mejoras y documentación. Consulta [Cómo contribuir](./.github/CONTRIBUTING.md) para más información.

### Obtener soporte

Si tienes una pregunta específica sobre el uso de estos proyectos, te recomendamos [hacerla en Stack Overflow](https://stackoverflow.com/questions/tagged/microsoft.data.sqlite). Si encuentras un error o deseas solicitar una característica, [crea un issue](https://github.com/dotnet/efcore/issues/new/choose). Para más detalles, consulta [obtener soporte](.github/SUPPORT.md).

## Consulta también

* [Documentación](https://docs.microsoft.com/ef/core/)
* [Hoja de ruta](https://docs.microsoft.com/ef/core/what-is-new/roadmap)
* [Actualizaciones de estado semanales](https://github.com/dotnet/efcore/issues/23884)
* [Proceso de planificación de lanzamientos](https://docs.microsoft.com/ef/core/what-is-new/release-planning)
* [Cómo escribir un proveedor de EF Core](https://docs.microsoft.com/ef/core/providers/writing-a-provider)
* [Seguridad](./docs/security.md)
* [Código de conducta](.github/CODE_OF_CONDUCT.md)
