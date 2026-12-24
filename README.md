
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FACOE | Portafolio Profesional</title>
  <style>
    :root {
      --bg: #0f172a;
      --surface: #1e293b;
      --surface-hover: #263449;
      --text: #f8fafc;
      --text-muted: #94a3b8;
      --accent: #38bdf8;
      --accent-hover: #0ea5e9;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 24px;
    }

    header {
      border-bottom: 1px solid var(--border);
      background-color: rgba(15, 23, 42, 0.92);
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(8px);
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 70px;
    }

    .logo {
      font-weight: 700;
      font-size: 1.15rem;
      color: var(--text);
    }

    .nav-links {
      display: flex;
      gap: 20px;
      list-style: none;
      flex-wrap: wrap;
    }

    .nav-links a {
      color: var(--text-muted);
      font-size: 0.92rem;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--text);
    }

    .hero {
      padding: 80px 0 64px;
      border-bottom: 1px solid var(--border);
    }

    .hero-tag {
      display: inline-block;
      color: var(--accent);
      font-size: 0.85rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    .hero h1 {
      font-size: clamp(2rem, 5vw, 3.2rem);
      line-height: 1.15;
      margin-bottom: 18px;
      max-width: 860px;
    }

    .hero p {
      color: var(--text-muted);
      font-size: 1.06rem;
      max-width: 780px;
      margin-bottom: 28px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn {
      display: inline-block;
      padding: 12px 22px;
      border-radius: 6px;
      font-weight: 600;
      font-size: 0.95rem;
      transition: all 0.2s;
    }

    .btn-primary {
      background-color: var(--accent);
      color: #0f172a;
    }

    .btn-primary:hover {
      background-color: var(--accent-hover);
    }

    .btn-secondary {
      border: 1px solid var(--border);
      color: var(--text);
    }

    .btn-secondary:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    section {
      padding: 68px 0;
      border-bottom: 1px solid rgba(51, 65, 85, 0.5);
    }

    .section-header {
      margin-bottom: 34px;
    }

    .section-header h2 {
      font-size: 1.85rem;
      margin-bottom: 8px;
    }

    .section-header p {
      color: var(--text-muted);
      max-width: 720px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }

    .summary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 18px;
    }

    .card {
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 24px;
    }

    .card h3 {
      font-size: 1.12rem;
      margin-bottom: 6px;
      color: var(--accent);
    }

    .meta {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 12px;
    }

    .card ul {
      list-style: none;
      color: var(--text-muted);
      font-size: 0.94rem;
    }

    .card ul li {
      position: relative;
      padding-left: 16px;
      margin-bottom: 6px;
    }

    .card ul li::before {
      content: "•";
      position: absolute;
      left: 0;
      color: var(--accent);
    }

    .chips {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 12px;
    }

    .chip {
      background-color: var(--bg);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.88rem;
    }

    .roles-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 24px;
    }

    .tab-btn {
      background-color: var(--surface);
      color: var(--text-muted);
      border: 1px solid var(--border);
      padding: 10px 16px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 0.92rem;
      font-weight: 600;
      transition: all 0.2s;
    }

    .tab-btn:hover {
      background-color: var(--surface-hover);
      color: var(--text);
    }

    .tab-btn.active {
      background-color: var(--accent);
      color: #0f172a;
      border-color: var(--accent);
    }

    .role-panel {
      display: none;
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 30px;
    }

    .role-panel.active {
      display: block;
    }

    .role-panel h3 {
      font-size: 1.45rem;
      margin-bottom: 22px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
    }

    .role-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 22px;
    }

    .role-item h4 {
      font-size: 0.98rem;
      color: var(--accent);
      margin-bottom: 8px;
    }

    .role-item ul {
      list-style: none;
      color: var(--text-muted);
      font-size: 0.93rem;
    }

    .role-item ul li {
      position: relative;
      padding-left: 16px;
      margin-bottom: 5px;
    }

    .role-item ul li::before {
      content: "•";
      position: absolute;
      left: 0;
      color: var(--accent);
    }

    .contact-box {
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 36px;
      text-align: center;
    }

    .contact-details {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 18px;
      color: var(--text-muted);
      margin: 18px 0 26px;
      font-size: 0.95rem;
    }

    footer {
      padding: 26px 0;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.88rem;
    }

    @media (max-width: 640px) {
      .nav-links {
        display: none;
      }
      .hero {
        padding: 56px 0 46px;
      }
      .role-panel {
        padding: 20px;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container">
      <nav>
        <div class="logo"></div>
        <ul class="nav-links">
          <li><a href="#extracto">Extracto</a></li>
          <li><a href="#perfiles">Perfiles</a></li>
          <li><a href="#experiencia">Experiencia</a></li>
          <li><a href="#formacion">Formación</a></li>
          <li><a href="#contacto">Contacto</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <span class="hero-tag">Costa Rica · Trabajo Remoto</span>
        <h1>Administración de empresas, marketing digital, desarrollo web e IA</h1>
        <p>Profesional independiente con más de 20 años de experiencia en ventas, administración y operaciones. Integro diseño web, gestión de redes sociales, campañas digitales y herramientas de IA generativa para optimizar procesos y resultados.</p>
        <div class="hero-actions">
          <a href="#perfiles" class="btn btn-secondary">Ver perfiles y servicios</a>
          <a href="#contacto" class="btn btn-secondary">Contacto directo</a>
        </div>
      </div>
    </section>

    <section id="extracto">
      <div class="container">
        <div class="section-header">
          <h2>Extracto y aptitudes principales</h2>
          <p>Soluciones integrales para presencia digital, operación comercial, control de inventarios, presupuestos y gestión de proyectos.</p>
        </div>
        <div class="summary-grid">
          <div class="card">
            <h3>Marketing Digital</h3>
            <p class="meta">Aptitud principal</p>
            <ul>
              <li>Campañas digitales, SEO, SEM y Email Marketing.</li>
              <li>Gestión de redes sociales y contenido estratégico.</li>
              <li>Neuropublicidad, neuromarketing y retail marketing.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Diseño y Desarrollo Web</h3>
            <p class="meta">Aptitud principal</p>
            <ul>
              <li>Sitios funcionales, responsivos y enfocados en UX.</li>
              <li>Soporte técnico, CMS y comercio electrónico.</li>
              <li>Integración de IA en flujos creativos y operativos.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Administración y Ventas</h3>
            <p class="meta">+20 años de experiencia</p>
            <ul>
              <li>Presupuestos, crédito, cobro, inventarios y postventa.</li>
              <li>Licitaciones, contratación administrativa y planillas.</li>
              <li>Liderazgo de equipos operativos y puntos de venta.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section id="perfiles">
      <div class="container">
        <div class="section-header">
          <h2>Perfiles profesionales</h2>
          <p>Detalle estructurado de los roles y servicios que ofrezco.</p>
        </div>

        <div class="roles-tabs" role="tablist">
          <button class="tab-btn active" data-target="ai-enablement" role="tab">AI Enablement Specialist</button>
          <button class="tab-btn" data-target="freelancer" role="tab">Freelancer</button>
          <button class="tab-btn" data-target="web-designer" role="tab">Web Designer</button>
          <button class="tab-btn" data-target="web-master" role="tab">Web Master</button>
          <button class="tab-btn" data-target="community-manager" role="tab">Community Manager</button>
          <button class="tab-btn" data-target="marketing-digital" role="tab">Marketing Digital</button>
        </div>

        <div id="ai-enablement" class="role-panel active">
          <h3>AI Enablement Specialist</h3>
          <div class="role-grid">
            <div class="role-item">
              <h4>1. Integración de Herramientas de IA</h4>
              <ul>
                <li>Implementación de herramientas de IA generativa en flujos de trabajo.</li>
                <li>Selección y configuración según cada proyecto.</li>
                <li>Conexión con plataformas de productividad.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>2. Automatización de Procesos</h4>
              <ul>
                <li>Diseño de flujos automatizados para tareas repetitivas.</li>
                <li>Optimización de tiempos de entrega y operación diaria.</li>
                <li>Estandarización de procesos internos con IA.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>3. Prompting y Documentación</h4>
              <ul>
                <li>Creación de bibliotecas de prompts estructurados.</li>
                <li>Elaboración de guías prácticas y manuales de uso.</li>
                <li>Documentación de casos de uso y mejores prácticas.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>4. Capacitación y Adopción</h4>
              <ul>
                <li>Formación de equipos en el uso práctico de IA.</li>
                <li>Resolución de dudas y soporte en la transición.</li>
                <li>Fomento de la actualización continua en nuevas plataformas.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>5. Optimización de Contenidos y Marketing</h4>
              <ul>
                <li>Ideación, redacción y edición asistida por IA.</li>
                <li>Generación y retoque de recursos visuales y multimedia.</li>
                <li>Apoyo en investigación de mercado y campañas.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>6. Evaluación de Nuevas Herramientas</h4>
              <ul>
                <li>Monitoreo constante del ecosistema de IA.</li>
                <li>Pruebas comparativas de rendimiento y costo-beneficio.</li>
                <li>Recomendación de soluciones según necesidades del negocio.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>7. Análisis de Datos y Reportes</h4>
              <ul>
                <li>Síntesis de documentos extensos y bases de datos.</li>
                <li>Apoyo en reportes y presentaciones.</li>
                <li>Identificación de cuellos de botella operativos.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>8. Calidad y Seguridad</h4>
              <ul>
                <li>Verificación de datos y control de respuestas generadas.</li>
                <li>Mitigación de errores y alucinaciones en los modelos.</li>
                <li>Definición de pautas de privacidad y uso seguro.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>9. Medición de Impacto</h4>
              <ul>
                <li>Seguimiento de adopción en los equipos.</li>
                <li>Evaluación de tiempo ahorrado y productividad.</li>
                <li>Ajuste continuo de prompts, flujos y capacitaciones.</li>
              </ul>
            </div>
          </div>
        </div>

        <div id="freelancer" class="role-panel">
          <h3>Freelancer</h3>
          <div class="role-grid">
            <div class="role-item">
              <h4>1. Desarrollo y Diseño Web</h4>
              <ul>
                <li>Creación y diseño de sitios web.</li>
                <li>Desarrollo de aplicaciones web.</li>
                <li>Mantenimiento y optimización SEO y velocidad.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>2. Diseño Gráfico y Creativo</h4>
              <ul>
                <li>Diseño de logotipos, folletos, tarjetas de visita y otros materiales de marca.</li>
                <li>Creación de infografías y elementos visuales para redes sociales.</li>
                <li>Diseño de presentaciones y material de marketing.</li>
                <li>Edición y retoque de fotografías.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>3. Escritura y Redacción</h4>
              <ul>
                <li>Redacción de artículos, blogs y contenido web.</li>
                <li>Copywriting para anuncios y páginas de destino.</li>
                <li>Creación de guiones para videos y podcasts.</li>
                <li>Servicios de corrección y edición de textos.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>4. Marketing Digital</h4>
              <ul>
                <li>Gestión de campañas de publicidad en redes sociales.</li>
                <li>Desarrollo de estrategias de marketing de contenido.</li>
                <li>SEO (optimización para motores de búsqueda) y SEM (marketing en motores de búsqueda).</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>5. Consultoría y Estrategia de Negocios</h4>
              <ul>
                <li>Asesoría en desarrollo de negocios y startups.</li>
                <li>Análisis financiero y planificación.</li>
                <li>Estrategias de expansión y desarrollo de mercado.</li>
                <li>Consultoría en gestión de proyectos.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>6. Multimedia y Producción</h4>
              <ul>
                <li>Producción y edición de videos.</li>
                <li>Creación de animaciones y motion graphics.</li>
                <li>Producción de podcasts y edición de audio.</li>
                <li>Fotografía profesional y edición de imágenes.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>7. Servicios Administrativos y Asistente Virtual</h4>
              <ul>
                <li>Gestión de agendas y calendarios.</li>
                <li>Atención al cliente y soporte administrativo.</li>
                <li>Entrada de datos y gestión de bases de datos.</li>
                <li>Preparación de informes y presentaciones.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>8. Gestión de Proyectos y Coordinación</h4>
              <ul>
                <li>Planificación y seguimiento de proyectos.</li>
                <li>Coordinación de equipos remotos y freelancers.</li>
                <li>Gestión de recursos y presupuestos.</li>
              </ul>
            </div>
          </div>
        </div>

        <div id="web-designer" class="role-panel">
          <h3>Web Designer</h3>
          <div class="role-grid">
            <div class="role-item">
              <h4>1. Diseño de Sitios Web</h4>
              <ul>
                <li>Creación de sitios web personalizados y adaptados a las necesidades del cliente.</li>
                <li>Diseño de interfaces de usuario (UI) intuitivas y atractivas.</li>
                <li>Diseño responsivo que garantiza una buena visualización en dispositivos móviles y de escritorio.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>2. Diseño Gráfico</h4>
              <ul>
                <li>Creación de elementos gráficos, como logotipos, banners, iconos, y otros elementos visuales.</li>
                <li>Diseño de imágenes y gráficos personalizados para el contenido del sitio web.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>3. Optimización de la Experiencia de Usuario (UX)</h4>
              <ul>
                <li>Investigación de usuarios y creación de perfiles y journey maps.</li>
                <li>Implementación de prácticas de diseño centradas en el usuario para mejorar la usabilidad y la experiencia general del sitio.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>4. Desarrollo Front-End</h4>
              <ul>
                <li>Codificación del diseño utilizando HTML, CSS y JavaScript.</li>
                <li>Implementación de animaciones y efectos interactivos.</li>
                <li>Asegurarse de que el diseño sea compatible con diferentes navegadores y dispositivos.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>5. Integración con CMS</h4>
              <ul>
                <li>Configuración e implementación de sistemas de gestión de contenido (CMS) como WordPress, Joomla, o Drupal.</li>
                <li>Personalización de temas y plantillas de CMS para adaptarse a la identidad de la marca.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>6. SEO (Optimización para Motores de Búsqueda)</h4>
              <ul>
                <li>Diseño de sitios web con prácticas de SEO en mente.</li>
                <li>Optimización de elementos on-page como títulos, meta descripciones, y etiquetas alt para imágenes.</li>
                <li>Optimización de imágenes y otros recursos.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>7. Creación de Landing Pages y Micrositios</h4>
              <ul>
                <li>Diseño y desarrollo de páginas de destino específicas para campañas de marketing.</li>
                <li>Creación de micrositios enfocados en productos o eventos específicos.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>8. Comercio Electrónico</h4>
              <ul>
                <li>Diseño de tiendas en línea.</li>
                <li>Implementación de carritos de compra, pasarelas de pago y otras funcionalidades de e-commerce.</li>
              </ul>
            </div>
          </div>
        </div>

        <div id="web-master" class="role-panel">
          <h3>Web Master</h3>
          <div class="role-grid">
            <div class="role-item">
              <h4>1. Desarrollo y Diseño Web</h4>
              <ul>
                <li>Creación y diseño de sitios web.</li>
                <li>Personalización de plantillas y temas.</li>
                <li>Desarrollo de características específicas según las necesidades del cliente.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>2. Mantenimiento del Sitio Web</h4>
              <ul>
                <li>Actualización de contenido regularmente.</li>
                <li>Solución de problemas técnicos y errores.</li>
                <li>Optimización del rendimiento del sitio.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>3. Seguridad del Sitio Web</h4>
              <ul>
                <li>Implementación de medidas de seguridad para proteger contra ataques y malware.</li>
                <li>Monitoreo y actualización de software y plugins.</li>
                <li>Realización de copias de seguridad regulares.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>4. Optimización para Motores de Búsqueda (SEO)</h4>
              <ul>
                <li>Investigación de palabras clave y optimización de contenido.</li>
                <li>Mejora de la estructura del sitio y del código para SEO.</li>
                <li>Creación de estrategias de link building.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>5. Analítica Web</h4>
              <ul>
                <li>Configuración y monitoreo de herramientas de analítica web.</li>
                <li>Análisis de tráfico web, comportamiento de usuarios y otras métricas clave.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>6. Integración de Funcionalidades y Servicios</h4>
              <ul>
                <li>Implementación de formularios de contacto, sistemas de reservas, y otros plugins.</li>
                <li>Integración con redes sociales y plataformas de terceros.</li>
                <li>Desarrollo de funcionalidades personalizadas mediante programación.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>7. Asistencia Técnica y Soporte al Usuario</h4>
              <ul>
                <li>Responder a preguntas y problemas técnicos de los usuarios.</li>
                <li>Proveer soporte continuo para mantener el sitio operativo.</li>
                <li>Capacitación a los clientes sobre el uso del sistema de gestión de contenidos (CMS).</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>8. E-Commerce</h4>
              <ul>
                <li>Desarrollo y mantenimiento de tiendas en línea.</li>
                <li>Configuración de pasarelas de pago y sistemas de gestión de inventario.</li>
                <li>Optimización de la experiencia de compra del usuario.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>9. Adaptabilidad y Escalabilidad</h4>
              <ul>
                <li>Asegurar que el sitio sea responsive y funcione bien en dispositivos móviles.</li>
                <li>Preparar el sitio para soportar incrementos de tráfico y nuevas funcionalidades en el futuro.</li>
              </ul>
            </div>
          </div>
        </div>

        <div id="community-manager" class="role-panel">
          <h3>Community Manager</h3>
          <div class="role-grid">
            <div class="role-item">
              <h4>1. Gestión de Redes Sociales</h4>
              <ul>
                <li>Creación y publicación de contenido en redes sociales.</li>
                <li>Programación de publicaciones y gestión del calendario de contenido.</li>
                <li>Monitoreo de tendencias y temas relevantes para la marca.</li>
                <li>Planificación y ejecución de campañas publicitarias en redes sociales.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>2. Interacción y Compromiso con la Comunidad</h4>
              <ul>
                <li>Responder a comentarios y mensajes directos.</li>
                <li>Fomentar la conversación y el engagement con los seguidores.</li>
                <li>Manejar situaciones de crisis y resolver conflictos con los usuarios.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>3. Monitoreo y Análisis</h4>
              <ul>
                <li>Uso de herramientas de analítica para medir el rendimiento de las campañas y publicaciones.</li>
                <li>Ajuste de estrategias basadas en el análisis de datos.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>4. Gestión de Crisis</h4>
              <ul>
                <li>Identificación de potenciales crisis de reputación en redes sociales.</li>
                <li>Desarrollo de planes de acción para mitigar el impacto de crisis.</li>
                <li>Comunicación efectiva durante situaciones de crisis para proteger la imagen de la marca.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>5. Relaciones Públicas Online</h4>
              <ul>
                <li>Colaboración con influencers y líderes de opinión.</li>
                <li>Gestión de colaboraciones y patrocinios.</li>
                <li>Mantenimiento de relaciones positivas con bloggers, periodistas y otros actores relevantes en el ámbito digital.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>6. Atención al Cliente</h4>
              <ul>
                <li>Proveer soporte al cliente a través de redes sociales.</li>
                <li>Resolver dudas, quejas y problemas de los usuarios.</li>
                <li>Derivar consultas complejas al equipo correspondiente.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>7. Gestión de Contenidos Generados por Usuarios (UGC)</h4>
              <ul>
                <li>Fomentar y gestionar la creación de contenido por parte de los usuarios.</li>
                <li>Moderar y curar contenido generado por la comunidad.</li>
                <li>Implementar campañas que incentiven a los usuarios a participar activamente.</li>
              </ul>
            </div>
          </div>
        </div>

        <div id="marketing-digital" class="role-panel">
          <h3>Marketing Digital</h3>
          <div class="role-grid">
            <div class="role-item">
              <h4>1. Desarrollo de Estrategias de Marketing Digital</h4>
              <ul>
                <li>Creación de planes de marketing digital.</li>
                <li>Identificación de audiencia objetivo y segmentación de mercado.</li>
                <li>Análisis de la competencia y establecimiento de posicionamiento digital.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>2. Gestión de Campañas Publicitarias Online</h4>
              <ul>
                <li>Planificación y ejecución de campañas de publicidad en las diferentes plataformas digitales.</li>
                <li>Optimización de campañas en tiempo real para maximizar el retorno de inversión (ROI).</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>3. Marketing de Contenidos</h4>
              <ul>
                <li>Creación y gestión de contenido relevante y de alta calidad.</li>
                <li>Desarrollo de estrategias de marketing de contenido para atraer y retener a la audiencia.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>4. Analítica y Reportes</h4>
              <ul>
                <li>Uso de herramientas de analítica para medir el rendimiento de las campañas.</li>
                <li>Análisis de datos para tomar decisiones basadas en información y ajustar estrategias.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>5. Gestión de eCommerce</h4>
              <ul>
                <li>Optimización de tiendas online.</li>
                <li>Configuración y gestión de pasarelas de pago y procesos de checkout.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>6. Marketing de Influencers</h4>
              <ul>
                <li>Gestión de campañas de marketing con influencers.</li>
                <li>Evaluación del impacto y retorno de inversión de las colaboraciones con influencers.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>7. Marketing de Afiliación</h4>
              <ul>
                <li>Desarrollo y gestión de programas de afiliados.</li>
                <li>Monitoreo del rendimiento de los afiliados y ajuste de estrategias.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>8. Gestión de Reputación Online</h4>
              <ul>
                <li>Monitoreo y gestión de la reputación de la marca en línea.</li>
                <li>Respuesta a comentarios y reseñas en diversas plataformas.</li>
              </ul>
            </div>
            <div class="role-item">
              <h4>9. Formación y Capacitación</h4>
              <ul>
                <li>Capacitación del equipo sobre herramientas y estrategias de marketing digital.</li>
                <li>Mantener al equipo actualizado sobre las últimas tendencias y tecnologías en marketing digital.</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="experiencia">
      <div class="container">
        <div class="section-header">
          <h2>Experiencia laboral</h2>
          <p>Trayectoria registrada en Costa Rica entre trabajo independiente, comercio, administración y contratación.</p>
        </div>
        <div class="grid-2">
          <div class="card">
            <h3>Trabajador Independiente</h3>
            <p class="meta">marzo 2020 – Presente · Costa Rica</p>
            <ul>
              <li>Diseño y desarrollo web enfocado en UX, redes sociales y campañas (SEO, SEM, Email Marketing).</li>
              <li>Optimización de procesos, soporte administrativo y trabajo remoto.</li>
              <li>Integración de IA generativa en contenido, investigación y automatización.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Administrador — PatyStore</h3>
            <p class="meta">mayo 2016 – marzo 2020 · Cartago</p>
            <ul>
              <li>Compras internacionales (Amazon, eBay, Alibaba, Apple, Mercado Libre, etc.) para venta local.</li>
              <li>Gestión de pagos en línea, redes sociales y tienda online.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Administrador — Kaizen Motors (Motos Cartago S.A)</h3>
            <p class="meta">mayo 2016 – junio 2019 · Cartago</p>
            <ul>
              <li>Organización, planificación y control operativo, inventarios, caja y metas de ventas.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Administrador — Grupo Unicomer</h3>
            <p class="meta">septiembre 2007 – abril 2016 · El Coyol, Alajuela</p>
            <ul>
              <li>Operación de punto de venta, créditos, morosidad, inventarios, patentes y presupuestos.</li>
              <li>Presidente del Comité de Administradores (2012–2014).</li>
            </ul>
          </div>
          <div class="card">
            <h3>Asistente Administrativo — Vidrios y Espejos Danubio</h3>
            <p class="meta">enero 2006 – agosto 2007 · Turrialba, Cartago</p>
            <ul>
              <li>Supervisión de 5 colaboradores, planillas, INS/CCSS, compras, cotizaciones y flujo de efectivo.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Asistente Administrativo — Cafetalera de Tierras Ticas S.A</h3>
            <p class="meta">enero 2005 – diciembre 2005 · Santa Teresita, Turrialba</p>
            <ul>
              <li>Dirección de personal agrícola (10 en planilla y ~100 en cosecha), caja chica e inventarios.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Encargado de Contratación Administrativa — SUCAL S.A</h3>
            <p class="meta">enero 2003 – diciembre 2004 · Turrialba, Cartago</p>
            <ul>
              <li>Licitaciones públicas y privadas, representación de gerencia, planillas y supervisión de hasta 350 colaboradores.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section id="formacion">
      <div class="container">
        <div class="section-header">
          <h2>Educación, certificaciones e idiomas</h2>
        </div>
        <div class="grid-2">
          <div class="card">
            <h3>Educación</h3>
            <ul>
              <li>Tecnológico de Costa Rica — Técnico en Administración de Empresas (2013–2014).</li>
              <li>Universidad de Costa Rica — Ciencias Políticas / Ciencias Sociales (incompleto, 2000–2003).</li>
              <li>Instituto de Educación Dr. Clodomiro Picado T. — Bachiller en Educación Media (1994–1999).</li>
            </ul>
          </div>
          <div class="card">
            <h3>Certificaciones e idiomas</h3>
            <div class="chips">
              <span class="chip">Neuropublicidad</span>
              <span class="chip">Shopper &amp; Retail Marketing</span>
              <span class="chip">Neuroempoderamiento del Ser</span>
              <span class="chip">Retail Marketing Nivel 2</span>
              <span class="chip">Introducción a los Derechos Humanos</span>
              <span class="chip">Español (Idioma)</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="contacto">
      <div class="container">
        <div class="contact-box">
          <h2>Contacto</h2>
          <p>Disponible para proyectos remotos, consultoría, gestión operativa y colaboración digital.</p>
          <div class="contact-details">
          </div>
          <div class="hero-actions" style="justify-content: center;">
            <a href="mailto:facoegames@gmail.com" class="btn btn-primary">Enviar correo</a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>&copy; 2026 FACOE · Costa Rica</p>
    </div>
  </footer>

  <script>
    const buttons = document.querySelectorAll('.tab-btn');
    const panels = document.querySelectorAll('.role-panel');

    buttons.forEach(btn => {
      btn.addEventListener('click', () => {
        buttons.forEach(b => b.classList.remove('active'));
        panels.forEach(p => p.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById(btn.dataset.target).classList.add('active');
      });
    });
  </script>
</body>
</html>
