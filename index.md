---
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tutoriales de Computación</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Guías y Tutoriales de Computación</h1>
        <p>Aprende desde lo básico hasta temas avanzados paso a paso.</p>
        <nav>
            <a href="#basico">Básico</a>
            <a href="#ofimatica">Ofimática</a>
            <a href="#programacion">Programación</a>
            <a href="#mantenimiento">Mantenimiento</a>
        </nav>
    </header>

    <main>
        <!-- Sección Básico -->
        <section id="basico" class="categoria">
            <h2>1. Fundamentos de Computación</h2>
            <div class="grid-tutoriales">
                <article class="tarjeta">
                    <h3>Atajos de teclado esenciales</h3>
                    <p>Domina Ctrl+C, Ctrl+V, Alt+Tab y otros atajos para trabajar el doble de rápido.</p>
                    <a href="tutoriales/atajos.html" class="btn">Leer guía</a>
                </article>
                <article class="tarjeta">
                    <h3>Organización de archivos y carpetas</h3>
                    <p>Aprende a mantener tu escritorio limpio y a encontrar documentos al instante.</p>
                    <a href="tutoriales/archivos.html" class="btn">Leer guía</a>
                </article>
            </div>
        </section>

        <!-- Sección Ofimática -->
        <section id="ofimatica" class="categoria">
            <h2>2. Ofimática (Word, Excel, PowerPoint)</h2>
            <div class="grid-tutoriales">
                <article class="tarjeta">
                    <h3>Primeros pasos en Excel</h3>
                    <p>Fórmulas básicas: SUMA, PROMEDIO, SI y cómo crear gráficos sencillos.</p>
                    <a href="tutoriales/excel-basico.html" class="btn">Leer guía</a>
                </article>
                <article class="tarjeta">
                    <h3>Formato profesional en Word</h3>
                    <p>Índices automáticos, encabezados, pies de página y saltos de sección.</p>
                    <a href="tutoriales/word-formato.html" class="btn">Leer guía</a>
                </article>
            </div>
        </section>

        <!-- Sección Programación -->
        <section id="programacion" class="categoria">
            <h2>3. Programación y Desarrollo</h2>
            <div class="grid-tutoriales">
                <article class="tarjeta">
                    <h3>Crea tu primera página web</h3>
                    <p>Introducción a HTML y CSS desde cero para publicar en GitHub Pages.</p>
                    <a href="tutoriales/html-css.html" class="btn">Leer guía</a>
                </article>
                <article class="tarjeta">
                    <h3>Introducción a Python</h3>
                    <p>Instalación, variables, condicionales y tu primer script.</p>
                    <a href="tutoriales/python.html" class="btn">Leer guía</a>
                </article>
            </div>
        </section>

        <!-- Sección Mantenimiento -->
        <section id="mantenimiento" class="categoria">
            <h2>4. Mantenimiento y Seguridad</h2>
            <div class="grid-tutoriales">
                <article class="tarjeta">
                    <h3>Cómo acelerar Windows</h3>
                    <p>Desactiva programas de inicio y libera espacio en disco sin programas externos.</p>
                    <a href="tutoriales/acelerar-pc.html" class="btn">Leer guía</a>
                </article>
                <article class="tarjeta">
                    <h3>Seguridad básica en Internet</h3>
                    <p>Cómo identificar correos falsos (phishing) y crear contraseñas seguras.</p>
                    <a href="tutoriales/seguridad.html" class="btn">Leer guía</a>
                </article>
            </div>
        </section>
    </main>

    <footer>
        <p>© 2026 - Creado con GitHub Pages</p>
    </footer>

</body>
</html>
layout: default
title: Tutoriales de Computación
---

<div class="portal-tutoriales">
  <header class="portal-header">
    <h1>Guías y Tutoriales de Computación</h1>
    <p>Aprende desde lo básico hasta temas avanzados paso a paso.</p>
  </header>

  <section class="controles">
    <input
      type="text"
      id="buscador"
      placeholder="Buscar tutorial (ej. Excel, atajos, Python, Windows)..."
      aria-label="Buscar tutoriales"
    >
    <div class="filtros">
      <button class="btn-filtro activo" data-categoria="todas">Todas</button>
      <button class="btn-filtro" data-categoria="basico">Básico</button>
      <button class="btn-filtro" data-categoria="ofimatica">Ofimática</button>
      <button class="btn-filtro" data-categoria="programacion">Programación</button>
      <button class="btn-filtro" data-categoria="mantenimiento">Mantenimiento</button>
    </div>
  </section>

  <p id="sin-resultados" class="oculto">No se encontraron tutoriales que coincidan con tu búsqueda.</p>

  <section id="basico" class="categoria" data-categoria="basico">
    <h2>1. Fundamentos de Computación</h2>
    <div class="grid-tutoriales">
      <article class="tarjeta">
        <h3>Atajos de teclado esenciales</h3>
        <p>Domina Ctrl+C, Ctrl+V, Alt+Tab y otros atajos para trabajar el doble de rápido.</p>
        <a href="tutoriales/atajos.html" class="btn">Leer guía</a>
      </article>
      <article class="tarjeta">
        <h3>Organización de archivos y carpetas</h3>
        <p>Aprende a mantener tu escritorio limpio y a encontrar documentos al instante.</p>
        <a href="tutoriales/archivos.html" class="btn">Leer guía</a>
      </article>
    </div>
  </section>

  <section id="ofimatica" class="categoria" data-categoria="ofimatica">
    <h2>2. Ofimática (Word, Excel, PowerPoint)</h2>
    <div class="grid-tutoriales">
      <article class="tarjeta">
        <h3>Primeros pasos en Excel</h3>
        <p>Fórmulas básicas: SUMA, PROMEDIO, SI y cómo crear gráficos sencillos.</p>
        <a href="tutoriales/excel-basico.html" class="btn">Leer guía</a>
      </article>
      <article class="tarjeta">
        <h3>Formato profesional en Word</h3>
        <p>Índices automáticos, encabezados, pies de página y saltos de sección.</p>
        <a href="tutoriales/word-formato.html" class="btn">Leer guía</a>
      </article>
    </div>
  </section>

  <section id="programacion" class="categoria" data-categoria="programacion">
    <h2>3. Programación y Desarrollo</h2>
    <div class="grid-tutoriales">
      <article class="tarjeta">
        <h3>Crea tu primera página web</h3>
        <p>Introducción a HTML y CSS desde cero para publicar en GitHub Pages.</p>
        <a href="tutoriales/html-css.html" class="btn">Leer guía</a>
      </article>
      <article class="tarjeta">
        <h3>Introducción a Python</h3>
        <p>Instalación, variables, condicionales y tu primer script.</p>
        <a href="tutoriales/python.html" class="btn">Leer guía</a>
      </article>
    </div>
  </section>

  <section id="mantenimiento" class="categoria" data-categoria="mantenimiento">
    <h2>4. Mantenimiento y Seguridad</h2>
    <div class="grid-tutoriales">
      <article class="tarjeta">
        <h3>Cómo acelerar Windows</h3>
        <p>Desactiva programas de inicio y libera espacio en disco sin programas externos.</p>
        <a href="tutoriales/acelerar-pc.html" class="btn">Leer guía</a>
      </article>
      <article class="tarjeta">
        <h3>Seguridad básica en Internet</h3>
        <p>Cómo identificar correos falsos (phishing) y crear contraseñas seguras.</p>
        <a href="tutoriales/seguridad.html" class="btn">Leer guía</a>
      </article>
    </div>
  </section>
</div>

<style>
  .portal-tutoriales {
    max-width: 1100px;
    margin: 0 auto;
    padding: 1rem;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }

  .portal-header {
    background-color: #1e293b;
    color: #ffffff;
    padding: 2rem 1.5rem;
    border-radius: 12px;
    text-align: center;
    margin-bottom: 2rem;
  }

  .portal-header p {
    color: #cbd5e1;
    margin: 0.5rem 0 0;
  }

  .controles {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 2rem;
  }

  #buscador {
    width: 100%;
    padding: 0.85rem 1rem;
    font-size: 1rem;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    outline: none;
  }

  #buscador:focus {
    border-color: #2563eb;
    box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
  }

  .filtros {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
  }

  .btn-filtro {
    background-color: #e2e8f0;
    color: #1e293b;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 20px;
    cursor: pointer;
    font-size: 0.9rem;
    font-weight: 500;
  }

  .btn-filtro.activo {
    background-color: #2563eb;
    color: #ffffff;
  }

  .categoria {
    margin-bottom: 2.5rem;
  }

  .categoria h2 {
    margin-bottom: 1.2rem;
    padding-bottom: 0.5rem;
    border-bottom: 2px solid #cbd5e1;
    color: #1e293b;
  }

  .grid-tutoriales {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }

  .tarjeta {
    background: #ffffff;
    padding: 1.5rem;
    border-radius: 10px;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
    border: 1px solid #e2e8f0;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  .tarjeta h3 {
    color: #0f172a;
    margin-top: 0;
    margin-bottom: 0.5rem;
  }

  .tarjeta p {
    color: #475569;
    font-size: 0.95rem;
    margin-bottom: 1.2rem;
  }

  .btn {
    display: inline-block;
    text-align: center;
    background-color: #2563eb;
    color: #ffffff !important;
    text-decoration: none;
    padding: 0.6rem 1rem;
    border-radius: 6px;
    font-weight: 500;
  }

  .btn:hover {
    background-color: #1d4ed8;
  }

  .oculto {
    display: none !important;
  }

  #sin-resultados {
    text-align: center;
    color: #64748b;
    padding: 2rem 1rem;
  }
</style>

<script>
  const buscador = document.getElementById('buscador');
  const botonesFiltro = document.querySelectorAll('.btn-filtro');
  const secciones = document.querySelectorAll('.categoria');
  const mensajeVacio = document.getElementById('sin-resultados');

  let categoriaActiva = 'todas';

  function filtrarTutoriales() {
    const texto = buscador.value.toLowerCase().trim();
    let totalVisibles = 0;

    secciones.forEach(seccion => {
      const catSeccion = seccion.getAttribute('data-categoria');
      const coincideCategoria = (categoriaActiva === 'todas' || catSeccion === categoriaActiva);

      const tarjetas = seccion.querySelectorAll('.tarjeta');
      let visiblesEnSeccion = 0;

      tarjetas.forEach(tarjeta => {
        const contenido = tarjeta.textContent.toLowerCase();
        const coincideTexto = contenido.includes(texto);

        if (coincideCategoria && coincideTexto) {
          tarjeta.classList.remove('oculto');
          visiblesEnSeccion++;
          totalVisibles++;
        } else {
          tarjeta.classList.add('oculto');
        }
      });

      seccion.classList.toggle('oculto', visiblesEnSeccion === 0);
    });

    mensajeVacio.classList.toggle('oculto', totalVisibles > 0);
  }

  buscador.addEventListener('input', filtrarTutoriales);

  botonesFiltro.forEach(boton => {
    boton.addEventListener('click', () => {
      botonesFiltro.forEach(b => b.classList.remove('activo'));
      boton.classList.add('activo');
      categoriaActiva = boton.getAttribute('data-categoria');
      filtrarTutoriales();
    });
  });
</script>
