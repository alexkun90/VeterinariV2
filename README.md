# VeterinariV2

Sistema web para la gestión de una clínica veterinaria. Proyecto académico desarrollado en equipo.

## Estructura

La solución `Veterinaria/ProjectVete.sln` (.NET 8) tiene cuatro proyectos:

- `API`: ASP.NET Core Web API con controladores para citas, mascotas, medicamentos, desparasitaciones y vacunas, padecimientos, razas, tipos de mascota, usuarios y autenticación. Incluye Swagger, autenticación JWT Bearer y registro con Serilog.
- `FrontEnd`: aplicación ASP.NET Core MVC que consume la API.
- `DAL`: capa de acceso a datos.
- `Entities`: entidades y contextos de Entity Framework Core (`VeteProV2Context` y `AuthDBContext` para ASP.NET Core Identity).

## Tecnologías

C#, .NET 8, ASP.NET Core MVC y Web API, Entity Framework Core 8, SQL Server, ASP.NET Core Identity, JWT, Serilog y Swagger.

## Requisitos

- SDK de .NET 8.
- SQL Server. La configuración incluida apunta a una instancia local.

## Configuración

- La cadena de conexión `DefaultConnection` está en `Veterinaria/API/appsettings.json`.
- `AuthDBContext` tiene una migración (`IdentityDB`) en `Veterinaria/Entities/Migrations`.
- El repositorio no incluye un script para crear la base de datos de `VeteProV2Context`.
- Los valores de `ApiKey` y `JWT:Key` en `appsettings.json` deben reemplazarse por valores propios antes de usar el proyecto fuera de un entorno local.

## Ejecución

Abrir `Veterinaria/ProjectVete.sln` y ejecutar los proyectos `API` y `FrontEnd`. Los puertos locales están en `Properties/launchSettings.json` de cada proyecto.

## Estado y limitaciones

- No hay un proyecto de pruebas automatizadas.
- Esta documentación se preparó revisando el código. La solución no se compiló ni se ejecutó para escribirla.
