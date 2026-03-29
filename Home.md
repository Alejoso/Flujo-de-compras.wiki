# Flujo de Cotización y Facturación (Compra)
 
> Sistema de gestión de cotizaciones, facturas y materiales para proyectos de construcción/obra. Automatiza el flujo desde la solicitud del técnico hasta la generación de estadísticas de valor mediante OCR.
 
---
 
## De qué trata este proyecto
 
Este sistema digitaliza y automatiza el proceso de cotización entre técnicos de obra, el administrador (Simón) y los proveedores. Permite:
 
- Crear y versionar cotizaciones por proyecto
- Enviar solicitudes a proveedores y gestionar cambios
- Procesar facturas mediante OCR con validación manual
- Exportar estadísticas de valor en Dashboard, Excel o PDF
 
---
 
## Navegación de la Wiki
 
| Página | Descripción |
|--------|-------------|
| [Home](./Home) | Esta página — visión general del proyecto |
| [Estrategia de Ramificación (Workflow)](./Estrategia-de-Ramificación-(Workflow)) | Estrategia de ramas Git para el equipo |
| [Diagramas](./Diagramas) | Diagramas de flujo, clases y estados |
| [Documentación](./Documentacion) | Documentación técnica y funcional |
| [Guía de Estilo de Programación](./Guía-de-Estilo-de-Programación) | Convenciones de código del proyecto |
| [Reglas de Programación](./Reglas-de-Programación) | Reglas y buenas prácticas del equipo |
 
---
 
## Flujo General del Proceso
 
El proceso tiene tres actores principales: **Técnico**, **Simón (Admin)** y **Proveedor**.
 
```
Técnico         →  Llena formulario de cotización
Simón           →  Revisa, hace cambios y envía al proveedor
                   ↺  Si hay cambios → repite revisión
Proveedor       →  Genera factura
Simón           →  Descarga factura → OCR → Valida extracción
                   ↺  Si no está bien → edita manualmente
                   ✓  Si está bien → genera estadísticos de valor
```
 
> Ver diagrama completo en [Diagramas](./Diagramas)
 
---
 
## Entidades Principales
 
| Entidad | Descripción |
|---------|-------------|
| `Proyecto` | Agrupa cotizaciones y facturas; tiene costo total |
| `Cotizacion` | Creada por un técnico, tiene versiones y estados |
| `VersionCotizacion` | Cada iteración de una cotización con sus materiales |
| `Factura` | Generada por proveedor, procesada por OCR |
| `MaterialFactura` | Ítems extraídos de la factura (precio, cantidad, tipo) |
| `TipoMaterial` | Categorización del material con su tipo y unidad |
| `Usuario` | Puede ser `admin` o `tecnico` |
 
> Ver modelo completo en [Diagramas](./Diagramas)
 
---
 
## Estados de una Cotización
 
```
Tecnico → [¿Cambios?] → TecnicoEditada
                ↓ No
           Pendiente → [¿Cambios?] → AdminEditada
                ↓ No
           En Proceso → [Respuesta proveedor]
                ↓ Exitosa          ↓ No exitosa
           Facturado          [¿Se cancela?]
                                ↓ Si     ↓ No
                           Cancelada  AdminEditada
```
 
---
 
## Estados de una Factura
 
```
OCR crea la factura → [¿Está bien la información?]
                            ↓ Si         ↓ No
                        Acentado    EditadoAdmin
```
 
> **Solo las facturas `Acentadas` se suman al costo total del proyecto.**
 
---
 
## Stack Tecnológico
 
| Capa | Tecnología |
|------|------------|
| Backend | Laravel (PHP) |
| Frontend | Blade / Laravel Views |
| Base de datos | mysql|
| OCR | Por definir |
| Exportación | Excel / PDF / Dashboard |