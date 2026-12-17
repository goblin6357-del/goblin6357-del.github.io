---
layout: default
title: Cómo instalar Windows paso a paso
description: Guía práctica y segura para instalar Windows desde una unidad USB booteable.
---
<style>
  /* Banner navideño superior */
  .banner-navidad {
    background: linear-gradient(90deg, #b91c1c, #15803d, #b91c1c);
    color: #ffffff;
    text-align: center;
    padding: 14px 20px;
    border-radius: 10px;
    font-size: 1.25rem;
    font-weight: bold;
    letter-spacing: 0.5px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
    margin-bottom: 24px;
    border: 2px solid #facc15;
  }

  /* Dar más color al fondo general y títulos */
  body {
    background: linear-gradient(180deg, #0f172a 0%, #1e293b 100%) !important;
    color: #f1f5f9 !important;
  }

  h1, h2, h3 {
    color: #38bdf8 !important;
  }

  /* Resaltar el bloque de aviso */
  blockquote {
    background-color: rgba(250, 204, 21, 0.12) !important;
    border-left: 4px solid #facc15 !important;
    padding: 12px 16px !important;
    border-radius: 6px;
    color: #fef08a !important;
  }
</style>

<div class="banner-navidad">
  🎄🎅 Feliz Navidad para todos "APSTI" 🎁✨
</div>


# Cómo instalar Windows paso a paso

Instalar Windows desde cero ayuda a resolver fallos graves del sistema, eliminar malware persistente o preparar un equipo nuevo o un disco recién cambiado.

> **Aviso importante antes de empezar:** una instalación limpia puede borrar los archivos de la partición donde instales Windows. Haz una copia de seguridad de tus documentos, fotos y contraseñas en un disco externo o en la nube antes de continuar.

---

## 1. Requisitos previos y materiales

* **Una memoria USB** de al menos **8 GB** (se formateará por completo durante el proceso).
* **Otro PC con conexión a internet** para descargar la herramienta oficial de Microsoft y crear el USB de instalación.
* **Clave de producto de Windows** (opcional durante la instalación; si tu equipo ya tenía Windows activado con licencia digital vinculada a tu cuenta Microsoft o placa base, suele activarse automáticamente al conectarte a internet).
* **Energía garantizada:** conecta el portátil al cargador o asegúrate de que el PC de escritorio esté protegido frente a cortes de luz.

---

## 2. Crear el USB de instalación

1. Conecta la memoria USB de 8 GB o más al equipo que funciona.
2. Descarga la herramienta oficial de creación de medios (**Media Creation Tool**) desde el sitio web oficial de Microsoft para la versión de Windows que deseas instalar.
3. Ejecuta la herramienta como administrador y acepta los términos de licencia.
4. Selecciona **Crear medios de instalación (unidad flash USB, DVD o archivo ISO)** y elige el idioma, la edición y la arquitectura correspondientes.
5. Elige **Unidad flash USB**, selecciona tu memoria USB de la lista y espera a que complete la descarga y preparación del medio.

---

## 3. Arrancar desde el USB (BIOS / UEFI y menú de arranque)

1. Conecta el USB booteable en el equipo donde vas a instalar Windows y enciéndelo o reinícialo.
2. Pulsa repetidamente la tecla de **menú de arranque (Boot Menu)** o entra en la **BIOS / UEFI** justo al encender el logo del fabricante (las teclas más comunes son `F12`, `F11`, `F10`, `F2`, `Esc` o `Supr` / `Del`, según la marca).
3. Selecciona la **unidad USB** como dispositivo de arranque (preferiblemente en modo **UEFI** si el equipo lo soporta).
4. Guarda los cambios y sal si entraste en la BIOS/UEFI para que el equipo reinicie desde el USB.

---

## 4. Instalar Windows

1. Cuando aparezca la pantalla de configuración de Windows, selecciona **Idioma**, **Formato de hora y moneda** y **Teclado o método de entrada**, y haz clic en **Siguiente**.
2. Pulsa **Instalar ahora** (o sigue el asistente inicial de instalación según la versión).
3. Introduce tu **clave de producto** si la tienes a mano, o selecciona **No tengo clave de producto** para activarlo después.
4. Elige la edición de Windows correspondiente y acepta los términos de licencia.
5. Selecciona **Personalizada: instalar solo Windows (avanzado)** para controlar las particiones.
6. Elige la unidad o partición principal donde se instalará Windows:
   * Si vas a hacer una instalación limpia en esa partición, puedes eliminar las particiones antiguas del sistema o formatear la partición principal (ten cuidado de no borrar discos o particiones donde guardes respaldos).
7. Selecciona el **espacio sin asignar** o la partición formateada y haz clic en **Siguiente**. Espera a que se copien e instalen los archivos; el equipo se reiniciará varias veces.

---

## 5. Configuración inicial (OOBE) y pasos posteriores

1. Tras el último reinicio, configura tu **país/región**, **distribución de teclado** y **nombre del equipo**.
2. Conéctate a Wi-Fi o Ethernet e inicia sesión con tu **cuenta de Microsoft** (o sigue las opciones disponibles según tu edición y versión).
3. Revisa las opciones de privacidad y espera a que termine de preparar el escritorio.
4. **Actualiza el sistema y los controladores:** abre **Windows Update**, busca e instala las actualizaciones pendientes y comprueba en **Administrador de dispositivos** que no queden componentes sin controlador (especialmente tarjeta gráfica, Wi-Fi y chipset).

---

## Solución rápida de problemas comunes

* **El PC no arranca desde el USB:** revisa que el USB esté bien conectado (prueba un puerto USB 2.0 o trasero si falla uno frontal), desactiva temporalmente *Fast Boot* si es necesario o verifica que esté seleccionado en el menú de arranque.
* **No aparece el disco donde quieres instalar:** en equipos recientes o con ciertos controladores de almacenamiento, puede ser necesario cargar el controlador IRST/almacenamiento del fabricante o revisar el modo del controlador en la BIOS/UEFI.
* **Falta Wi-Fi tras instalar:** descarga el controlador de red desde otro equipo en un pendrive o conecta el PC temporalmente por cable Ethernet para ejecutar Windows Update.
