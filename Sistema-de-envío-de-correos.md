<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Estructura de Mail en Laravel</h1>
<h2>Flujo general</h2>
<pre><code>Controller → Mailable → Vista Blade → Proveedor (Resend)
</code></pre>
<p>El <strong>Controller</strong> llama a <code>Mail::to()-&gt;send()</code>, el <strong>Mailable</strong> define los datos y configuración del correo, y la <strong>Vista Blade</strong> renderiza el HTML que se envía.</p>
<hr>
<h2>1. Controller</h2>
<p>Punto de entrada. Recibe el request, extrae los datos y dispara el correo.</p>
<pre><code class="language-php">public function send(Request $request): RedirectResponse
{
    Mail::to($request-&gt;input('email'))-&gt;send(
        new SendQuote($action, $description, $project, $technician)
    );

    return back();
}
</code></pre>
<hr>
<h2>2. Mailable (<code>app/Mail/SendQuote.php</code>)</h2>
<p>Clase que encapsula toda la lógica del correo. Se genera con:</p>
<pre><code class="language-bash">php artisan make:mail SendQuote
</code></pre>
<p>Tiene tres métodos clave:</p>
<pre><code class="language-php">class SendQuote extends Mailable
{
    public function __construct(
        private string $action,
        private string $description,
        private string $project,
        private string $technician,
    ) {}

    // Define remitente y asunto
    public function envelope(): Envelope
    {
        return new Envelope(
            subject: 'Notificación de actividad',
        );
    }

    // Define qué vista renderizar y qué datos pasarle
    public function content(): Content
    {
        return new Content(
            view: 'emails.notification',
            with: [
                'viewData' =&gt; [
                    'action'      =&gt; $this-&gt;action,
                    'description' =&gt; $this-&gt;description,
                    'project'     =&gt; $this-&gt;project,
                    'technician'  =&gt; $this-&gt;technician,
                    'timestamp'   =&gt; now()-&gt;toDateTimeString(),
                ],
            ],
        );
    }

    // Define archivos adjuntos (opcional)
    public function attachments(): array
    {
        return [];
    }
}
</code></pre>
<hr>
<h2>3. Vista Blade (<code>resources/views/emails/notification.blade.php</code>)</h2>
<p>Renderiza el HTML del correo usando los datos recibidos via <code>$viewData[]</code>.
Está dividida en componentes reutilizables ubicados en <code>resources/views/components/mail/</code>:</p>

Componente | Responsabilidad
-- | --
layout.blade.php | Estructura HTML base y todo el CSS
header.blade.php | Título y label superior
card.blade.php | Contenedor de sección reutilizable
data-row.blade.php | Fila de label + valor con variantes de estilo
footer.blade.php | Pie de página con nombre de la app


<p>El componente <code>data-row</code> acepta un prop <code>type</code> para aplicar estilos específicos:
<code>badge</code> · <code>timestamp</code> · <code>technician</code> · <code>project</code> · <code>default</code></p>
<hr>
<h2>4. Configuración (<code>.env</code>)</h2>
<pre><code class="language-env">MAIL_MAILER=resend
MAIL_FROM_ADDRESS=notificaciones@tuapp.com
MAIL_FROM_NAME="QuotePro"
</code></pre>
<p>El <code>MAIL_FROM_ADDRESS</code> actúa como remitente global para todos los correos,
a menos que se sobreescriba en el <code>envelope()</code> de un Mailable específico.</p></body></html><!--EndFragment-->
</body>
</html>