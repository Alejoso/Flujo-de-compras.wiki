# Flujo de Cotizacion - Tecnico

## Flujo general

```
Tecnico selecciona proyecto -> Crea version de cotizacion -> Sistema guarda materiales -> Admin recibe la cotizacion
```

```
Proyecto -> Cotizacion -> VersionCotizacion -> TipoMaterialVersionCotizacion
```

---

## 1. Listado de proyectos (`tecnico.project.index`)

El tecnico ve todos los proyectos registrados en el sistema. Cada tarjeta muestra:

- Nombre del proyecto
- Ciudad y direccion
- Costo total
- Estado (En Negociacion, En ejecucion, Finalizado)
- Boton **Ver cotizaciones** - lleva al historial de versiones
- Boton **Nueva** - abre el formulario de creacion

**Archivo:** `app/Http/Controllers/Tecnico/ProjectController.php`
**Vista:** `resources/views/tecnico/project/index.blade.php`

---

## 2. Formulario de cotizacion (`tecnico.cotizacion.create`)

Formulario dinamico donde el tecnico agrega materiales al proyecto. Cada fila contiene:

- **Select** - elige el material (descripcion + tipo/especificacion)
- **Unidad** - se actualiza automaticamente al seleccionar el material (calculada desde `Tipo -> UnidadMedidaCantidad -> UnidadMedida`)
- **Cantidad** - numero ingresado por el tecnico

Las filas se agregan y eliminan sin recargar la pagina (JavaScript vanilla). Al enviar, se valida que haya al menos un material.

**Archivo:** `app/Http/Controllers/Tecnico/CotizacionController.php` - metodo `create()`
**Vista:** `resources/views/tecnico/cotizacion/create.blade.php`

---

## 3. Guardado (`StoreCotizacionRequest` + `store()`)

### Validacion

La validacion esta separada en una Form Request:

| Campo | Regla |
|---|---|
| `materiales` | requerido, array, minimo 1 elemento |
| `materiales.*.tipoMaterialId` | requerido, debe existir en `tipo_materiales` |
| `materiales.*.cantidad` | requerido, numerico, minimo 0.01 |

**Archivo:** `app/Http/Requests/StoreCotizacionRequest.php`

### Logica de guardado

Se ejecuta dentro de una transaccion Eloquent para garantizar consistencia:

```
1. firstOrCreate(Cotizacion) por proyectoId
   Una cotizacion por proyecto. Si ya existe, se reutiliza.

2. Marcar todas las versiones anteriores como esLaMasReciente = false

3. Crear VersionCotizacion
   numeroVersion = count(versiones anteriores) + 1

4. Crear TipoMaterialVersionCotizacion por cada material del formulario
```

**Archivo:** `app/Http/Controllers/Tecnico/CotizacionController.php` - metodo `store()`

---

## 4. Historial de versiones (`tecnico.cotizacion.index`)

Lista todas las versiones de la cotizacion de un proyecto, ordenadas de la mas antigua a la mas reciente. Muestra:

- Numero de version (V1, V2, V3...)
- Badge **Actual** en la version mas reciente
- Estado de la cotizacion
- Fecha de creacion
- Boton **Ver detalle**

**Archivo:** `app/Http/Controllers/Tecnico/CotizacionController.php` - metodo `index()`
**Vista:** `resources/views/tecnico/cotizacion/index.blade.php`

---

## 5. Detalle de version (`tecnico.cotizacion.show`)

Muestra todos los materiales incluidos en una version especifica:

| Columna | Fuente |
|---|---|
| Material | `TipoMaterial -> Material -> descripcion` |
| Tipo / Especificacion | `TipoMaterial -> Tipo -> especificacion` |
| Unidad | `Tipo -> UnidadMedidaCantidad -> UnidadMedida -> abreviatura` |
| Cantidad | `TipoMaterialVersionCotizacion -> cantidad` |

**Archivo:** `app/Http/Controllers/Tecnico/CotizacionController.php` - metodo `show()`
**Vista:** `resources/views/tecnico/cotizacion/show.blade.php`

---

## 6. Rutas

```
GET  /tecnico/project                          tecnico.project.index
GET  /tecnico/project/{id}/cotizacion          tecnico.cotizacion.index
GET  /tecnico/project/{id}/cotizacion/create   tecnico.cotizacion.create
POST /tecnico/project/{id}/cotizacion          tecnico.cotizacion.store
GET  /tecnico/project/{id}/cotizacion/{vid}    tecnico.cotizacion.show
```

Todas protegidas por el middleware `tecnico` (`TecnicoAuthMiddleware`).

---

## 7. Modelos involucrados

```
Proyecto
    Cotizacion (1 por proyecto)
        VersionCotizacion (1 por envio del formulario)
            TipoMaterialVersionCotizacion (1 por material agregado)
                TipoMaterial
                    Material (descripcion)
                    Tipo
                        UnidadMedidaCantidad
                            UnidadMedida (nombre, abreviatura)
```

---

## 8. CSS

Los estilos del modulo estan en `public/css/tecnico.css`. Las clases principales son:

| Clase | Uso |
|---|---|
| `.cot-header-card` | Tarjeta con info del proyecto |
| `.cot-table-wrap` | Contenedor de la tabla |
| `.cot-table` | Tabla de materiales |
| `.cot-select` / `.cot-input` | Inputs del formulario |
| `.cot-btn-add` | Boton agregar material |
| `.cot-btn-delete` | Boton eliminar fila |
| `.cot-counter` | Badge contador / "Actual" |
| `.cot-unidad-label` | Etiqueta de unidad de medida |
| `.cot-td-*` | Estilos de celdas en la vista detalle |

El layout `tecnico.blade.php` carga primero `admin.css` (variables CSS compartidas) y luego `tecnico.css`.

---

## 9. Seeder

### Comando

```bash
php artisan migrate:fresh --seed
```

> `migrate:fresh` elimina todas las tablas y las vuelve a crear. Usar solo en desarrollo.

Si solo quieres correr el seeder sin resetear la base de datos:

```bash
php artisan db:seed
```

### Datos que inserta

| Tabla | Registros |
|---|---|
| `users` | Admin + 1 tecnico (contrasena: `password`) |
| `clientes` | 1 cliente de ejemplo |
| `proveedores` | 1 proveedor de ejemplo |
| `proyectos` | 1 proyecto asignado al cliente y al tecnico |
| `unidad_medidas` | m, kg, und, l, m2 |
| `tipos` | Estructural, Acabados, Electrico, Hidraulico |
| `materiales` | 8 materiales (Cemento, Arena, Varilla, etc.) |
| `tipo_materiales` | 8 combinaciones material + tipo |
| `cantidades` | 8 valores: 1, 5, 10, 25, 50, 100, 500, 1000 |
| `unidad_medida_cantidades` | Unidades validas por tipo |

### Relacion unidades por tipo

| Tipo | Unidades disponibles |
|---|---|
| Estructural | m, kg, und |
| Acabados | m2, l, und |
| Electrico | m, und |
| Hidraulico | m, und, l |

### Credenciales de acceso tras el seed

| Rol | Email | Contrasena |
|---|---|---|
| Admin | simonSloan@gmail.com | administrador|

### Script SQL de prueba

Alternativa al seeder de Laravel para poblar la base de datos directamente desde PostgreSQL:

```sql
-- ============================================================
-- SEED COMPLETO - Flujo de Compras
-- ============================================================

-- 1. Usuarios (contrasena: "password")
INSERT INTO users (name, email, email_verified_at, password, rol, cedula, sueldo, "numeroTelefono", "recibeNotificaciones", created_at, updated_at)
VALUES
  ('Admin Sistema', 'admin@admin.com',   NOW(), '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin',    '1000000001', 5000000, '3001234567', false, NOW(), NOW()),
  ('Juan Trujillo', 'tecnico@admin.com', NOW(), '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'tecnico',  '1000000002', 3000000, '3009876543', true,  NOW(), NOW());

-- 2. Cliente
INSERT INTO clientes (nombre, cedula, correo, celular, created_at, updated_at)
VALUES ('Constructora Los Andes', '900123456', 'contacto@losandes.com', '3201112233', NOW(), NOW());

-- 3. Proveedor
INSERT INTO proveedores (nit, nombre, "nombreAsesor", "numeroCuenta", created_at, updated_at)
VALUES ('800987654-1', 'Materiales El Constructor', 'Pedro Gomez', '123456789', NOW(), NOW());

-- 4. Proyecto
INSERT INTO proyectos (nombre, direccion, ciudad, "costoTotal", estado, "clienteId", "creadoPor", created_at, updated_at)
VALUES ('Renovacion Sede Principal', 'Calle 50 #30-10', 'Medellin', 85000000, 'En Negociacion', 1, 2, NOW(), NOW());

-- 5. Unidades de medida
INSERT INTO unidad_medidas (nombre, abreviatura, created_at, updated_at)
VALUES
  ('Metro',          'm',   NOW(), NOW()),
  ('Kilogramo',      'kg',  NOW(), NOW()),
  ('Unidad',         'und', NOW(), NOW()),
  ('Litro',          'l',   NOW(), NOW()),
  ('Metro cuadrado', 'm2',  NOW(), NOW());

-- 6. Tipos
INSERT INTO tipos (especificacion, created_at, updated_at)
VALUES
  ('Estructural', NOW(), NOW()),
  ('Acabados',    NOW(), NOW()),
  ('Electrico',   NOW(), NOW()),
  ('Hidraulico',  NOW(), NOW());

-- 7. Materiales
INSERT INTO materiales (descripcion, created_at, updated_at)
VALUES
  ('Cemento',         NOW(), NOW()),
  ('Arena',           NOW(), NOW()),
  ('Varilla',         NOW(), NOW()),
  ('Pintura',         NOW(), NOW()),
  ('Tuberia PVC',     NOW(), NOW()),
  ('Cable electrico', NOW(), NOW()),
  ('Ladrillo',        NOW(), NOW()),
  ('Vidrio',          NOW(), NOW());

-- 8. Tipo_materiales (material + tipo)
INSERT INTO tipo_materiales ("materialId", "tipoId", created_at, updated_at)
VALUES
  (1, 1, NOW(), NOW()),
  (2, 1, NOW(), NOW()),
  (3, 1, NOW(), NOW()),
  (7, 1, NOW(), NOW()),
  (4, 2, NOW(), NOW()),
  (8, 2, NOW(), NOW()),
  (6, 3, NOW(), NOW()),
  (5, 4, NOW(), NOW());

-- 9. Cantidades disponibles
INSERT INTO cantidades (numero, created_at, updated_at)
VALUES
  ('1',    NOW(), NOW()),
  ('5',    NOW(), NOW()),
  ('10',   NOW(), NOW()),
  ('25',   NOW(), NOW()),
  ('50',   NOW(), NOW()),
  ('100',  NOW(), NOW()),
  ('500',  NOW(), NOW()),
  ('1000', NOW(), NOW());

-- 10. Unidad_medida_cantidades
INSERT INTO unidad_medida_cantidades ("cantidadId", "unidadMedidaId", "tipoId", created_at, updated_at)
VALUES
  -- Estructural - m
  (1, 1, 1, NOW(), NOW()), (2, 1, 1, NOW(), NOW()), (3, 1, 1, NOW(), NOW()),
  (5, 1, 1, NOW(), NOW()), (6, 1, 1, NOW(), NOW()),
  -- Estructural - kg
  (1, 2, 1, NOW(), NOW()), (2, 2, 1, NOW(), NOW()), (4, 2, 1, NOW(), NOW()),
  (5, 2, 1, NOW(), NOW()), (6, 2, 1, NOW(), NOW()), (7, 2, 1, NOW(), NOW()),
  (8, 2, 1, NOW(), NOW()),
  -- Estructural - und
  (1, 3, 1, NOW(), NOW()), (2, 3, 1, NOW(), NOW()), (3, 3, 1, NOW(), NOW()),
  (4, 3, 1, NOW(), NOW()), (5, 3, 1, NOW(), NOW()), (6, 3, 1, NOW(), NOW()),

  -- Acabados - m2
  (1, 5, 2, NOW(), NOW()), (2, 5, 2, NOW(), NOW()), (3, 5, 2, NOW(), NOW()),
  (5, 5, 2, NOW(), NOW()), (6, 5, 2, NOW(), NOW()),
  -- Acabados - l
  (1, 4, 2, NOW(), NOW()), (2, 4, 2, NOW(), NOW()), (3, 4, 2, NOW(), NOW()),
  (4, 4, 2, NOW(), NOW()),
  -- Acabados - und
  (1, 3, 2, NOW(), NOW()), (2, 3, 2, NOW(), NOW()), (3, 3, 2, NOW(), NOW()),

  -- Electrico - m
  (1, 1, 3, NOW(), NOW()), (2, 1, 3, NOW(), NOW()), (3, 1, 3, NOW(), NOW()),
  (4, 1, 3, NOW(), NOW()), (5, 1, 3, NOW(), NOW()), (6, 1, 3, NOW(), NOW()),
  -- Electrico - und
  (1, 3, 3, NOW(), NOW()), (2, 3, 3, NOW(), NOW()), (3, 3, 3, NOW(), NOW()),

  -- Hidraulico - m
  (1, 1, 4, NOW(), NOW()), (2, 1, 4, NOW(), NOW()), (3, 1, 4, NOW(), NOW()),
  (4, 1, 4, NOW(), NOW()), (5, 1, 4, NOW(), NOW()),
  -- Hidraulico - und
  (1, 3, 4, NOW(), NOW()), (2, 3, 4, NOW(), NOW()), (3, 3, 4, NOW(), NOW()),
  (4, 3, 4, NOW(), NOW()),
  -- Hidraulico - l
  (1, 4, 4, NOW(), NOW()), (2, 4, 4, NOW(), NOW()), (3, 4, 4, NOW(), NOW());
```

#### Credenciales tras seed por SQL

| Rol | Email | Contrasena |
|---|---|---|
| Admin | adminadmin@admin.com | password|
| Tecnico| tecnico@admin.com | password|