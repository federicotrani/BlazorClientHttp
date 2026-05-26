# BlazorClientHttp

Aplicacion cliente **Blazor WebAssembly** que consume datos HTTP desde `https://jsonplaceholder.typicode.com/`.

## Requisitos

- .NET SDK 10 (`net10.0`)
- Navegador moderno (Edge, Chrome, Firefox)

## Ejecutar en desarrollo

```powershell
dotnet restore .\BlazorClientHttp.sln
dotnet run --project .\BlazorClientHttp\BlazorClientHttp.csproj
```

Abrir la URL local mostrada por consola (normalmente `https://localhost:<puerto>`).

## Compilar

```powershell
dotnet build .\BlazorClientHttp.sln
```

## Publicar

```powershell
dotnet publish .\BlazorClientHttp\BlazorClientHttp.csproj -c Release
```

Salida: `BlazorClientHttp/bin/Release/net10.0/publish/wwwroot/`

## Estructura principal

- `BlazorClientHttp/Program.cs`: configuracion del host y `HttpClient`.
- `BlazorClientHttp/Pages/`: paginas Razor (`Home`, `Counter`, `Weather`, `TodoPage`).
- `BlazorClientHttp/Models/Todo.cs`: modelo para datos remotos.
- `BlazorClientHttp/Layout/`: layout y menu lateral.

## Notas

- `TodoPage` utiliza paginacion de 10 registros por pagina.
- La ruta de ejemplo para la pagina de tareas es `/fetchdata`.

