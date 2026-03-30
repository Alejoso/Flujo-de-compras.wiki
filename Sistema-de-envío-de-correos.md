# Flujo general

```
App/Controllers/NotificationController → App/Mail/SendQuote → Template Blade → Proveedor (Resend)
```

# Flujo especifico

## 1. Controller
Punto de entrada. Recibe el request, extrae los datos y dispara el correo.
El correo se envía a todos los usuarios que tengan el campo _recibeNotificaciones_ con true.

## 2. SendQuote 
Clase que encapsula toda la lógica del correo. Aquí se definen tres métodos claves:
- construct -> Se crea la instancia con los datos de la cotización.
  - Estado: Estado de la cotización.
  - Descripción: Descripción corta de la acción realizada (si actualizo o es primera creación).
  - Nombre del proyecto: Nombre del proyecto al que pertenece la cotización.
  - Nombre del técnico: Técnico que desencadenó la acción. En este caso que opero sobre una cotización
  - Fecha y hora: Año, mes, día, hora, minuto y segundo en el que se hizo desencadenó el envío del correo. 
- envelope -> Define el asunto del correo
- content -> Aquí se organizan las variables del constructor en un arreglo asociativo. El arreglo se envía a una vista blade que será la plantilla del correo. Esto con el fin de usar la información previamente construida en el _construct_
- attachments -> Se define el archivo que va a ir adjunto en el correo.

## 3. Template Blade
Aquí está el template que el correo va a utilizar. Se encuentra en la carpeta `views/components/mail`
Este templete maneja el modo oscuro y el modo claro, para que en ambas condiciones se vea bien.

| Componente | Responsabilidad |
|---|---|
| `layout.blade.php` | Estructura HTML base y todo el CSS |
| `header.blade.php` | Título y label superior |
| `card.blade.php` | Contenedor de sección reutilizable |
| `dataRow.blade.php` | Fila de label + valor con variantes de estilo |
| `footer.blade.php` | Pie de página con nombre de la app |
| `notification.blade.php` | Es donde se unifican todas las vistas anteriores. Es aquí donde se usa `$viewData` y se modifican los textos del correo |

## 4: ¿Dónde se configuran las personas a enviar la notificación?

- notification.index es el lugar donde se pueden agregar o eliminar las personas a las que se les envían las notificaciones
- Cuando se le da a un a crear, aparecerá un select con todos los usuarios que tengan _recibeNotificaciones_ como false.
- El método save y destroy del NotificationController cumplen como función de poner el campo _recibeNotificaciones_  como true o false, respectivamente, del usuario seleccionado.

# Configuracion realizada
- Se hace el siguiente comando para instalar los drives de Resend `composer require resend/resend-php`
- Se añadió la API key de Resend al env *RESEND_API_KEY* (variable de entorno)
- Se configuró `MAIL_MAILER` para que el servicio por defecto fuera Resend. (Variable de entorno)
- Se utilizó este comando para crear clases de correos `php artisan make:mail SendQuote`
- Definimos en `config/mail.php` un ``from`` global. De este modo, no hay que especificar nada en la función ``envelope`` y se va a utilizar el from por defecto del env.
- Se tuvo que configurar el archivo ``config/app.php`` para ajustar la zona horaria `'timezone' => 'America/Bogota',` 
- Para configurar de dónde se mandan los correos, se cambia esta variable de entorno _MAIL_FROM_ADDRESS_
- Para configurar el nombre que aparece en los correos, se cambia esta variable de entorno _MAIL_FROM_NAME_

# Documentación de Laravel
- [Laravel Resend config](https://laravel.com/docs/12.x/mail#resend-driver)
- [Laravel writing mailables](https://laravel.com/docs/12.x/mail#writing-mailables)
- [Laravel sending-mail](https://laravel.com/docs/12.x/mail#sending-mail)

# Consultar disponibilidad de Resend
- [Resend status](https://resend-status.com/)
