# Cotizador 3D · SANJ CORP TECHNOLOGY

Aplicación de escritorio local para calcular, guardar y convertir en ventas las cotizaciones de impresión 3D. Está construida con .NET 8, Windows Forms y SQLite.

![Vista principal con el logo oficial](docs/screenshots/aplicacion-logo.png)

## Funciones principales

- Cotización por cliente, proyecto, impresora, tiempo, cantidad y consumibles multicolor.
- Catálogo e inventario de filamentos y resinas por tipo, color, peso y existencias.
- Alertas cuando el consumible elegido no tiene existencias.
- Códigos correlativos unidos y fáciles de copiar.
- Recuperación de cotizaciones por código, cliente o proyecto.
- Confirmación y reportes de ventas.
- Administración de impresoras, materiales, costos, impuestos y respaldos.
- Exportación CSV y almacenamiento SQLite exclusivamente local.

## Requisitos para desarrollar

- Windows 10 u 11 de 64 bits.
- SDK de .NET 8.
- PowerShell 5.1 o superior.

## Inicio rápido

```powershell
git clone <URL-DEL-REPOSITORIO>
cd SANJ-CORP-3D
.\scripts\build.ps1
dotnet run --project .\CotizadorSanjCorp3D\CotizadorSanjCorp3D.csproj
```

Para generar la aplicación autónoma y el instalador:

```powershell
.\scripts\build-installer.ps1
```

Los resultados quedan en `artifacts/app` y `artifacts/installer`.

## Datos locales

La base se crea en `%LocalAppData%\SanjCorp3D\cotizador.db`. Nunca debe agregarse al repositorio. Desinstalar la aplicación conserva esos datos para evitar perder cotizaciones o ajustes.

## Documentación

- [Arquitectura](docs/ARCHITECTURE.md)
- [Instalación y distribución](docs/INSTALLATION.md)
- [Lista de verificación de versiones](docs/RELEASE_CHECKLIST.md)
- [Contribución](CONTRIBUTING.md)
- [Seguridad](SECURITY.md)
- [Cambios de la versión](CHANGELOG.md)

## Estado

Versión actual: **1.0.0**. El proyecto funciona de forma local; una futura fase puede incorporar MongoDB y lectura de resultados de laminadores 3MF/G-code.

Copyright © 2026 SANJ CORP TECHNOLOGY. Uso sujeto a [LICENSE.txt](LICENSE.txt).
