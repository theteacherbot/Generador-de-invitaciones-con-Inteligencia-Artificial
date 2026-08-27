# INVITAIA Studio

Generador de invitaciones con Inteligencia Artificial que crea tarjetas de invitación completas y profesionales como una única composición gráfica.

## Características

- **Generación de invitaciones con IA**: Crea invitaciones completas usando modelos de IA (Pollinations API)
- **Múltiples tipos de eventos**: Cumpleaños, bodas, quinceañeras, graduaciones, comuniones, baby showers, aniversarios, fiestas, bautizos, despedidas, eventos corporativos y cenas navideñas
- **Composición unificada**: La IA genera la invitación completa con tipografía integrada, sin capas superpuestas
- **Personalización completa**: Campos específicos para cada tipo de evento
- **Gestión de proyectos**: Guarda, carga, duplica y elimina proyectos
- **Integración con Supabase**: Almacenamiento en la nube opcional
- **Almacenamiento local**: Alternativa sin configuración de base de datos

## Tecnologías

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **API de IA**: Pollinations Image Generation
- **Base de datos**: Supabase (opcional)
- **Almacenamiento local**: LocalStorage
- **Librerías externas**:
  - Supabase JS Client
  - QRCode.js
  - jsPDF
  - html2canvas

## Configuración

### API Key de Pollinations

Para generar invitaciones, necesitas una API Key de Pollinations:

1. Obtén tu API Key en [Pollinations](https://pollinations.ai/)
2. En la aplicación, ingresa la key en el campo "API Key de Pollinations"
3. La key se guardará en tu navegador para uso futuro

### Supabase (Opcional)

Para usar el almacenamiento en la nube:

1. Crea un proyecto en [Supabase](https://supabase.com/)
2. Crea una tabla `projects` con la estructura adecuada
3. Configura las credenciales en el archivo `config.js` (si existe)

## Uso

1. **Selecciona una plantilla**: Elige el tipo de evento de la lista
2. **Completa el formulario**: Ingresa los detalles del evento
3. **Personaliza el diseño**: Ajusta paleta, estilo y tipografía
4. **Genera la invitación**: Haz clic en "Generar Tarjeta"
5. **Descarga**: Guarda la imagen como PNG

## Estructura del Proyecto

```
index/
├── index_4.html          # Aplicación principal (HTML + CSS + JS)
└── README.md             # Este archivo
```

## Modelos de IA Disponibles

- zimage
- seedream5-Pro
- seedream5
- Nanobanana-2-lite
- gpt-image-2
- Nanobanana
- seedream

## Especificaciones de Imagen

- **Dimensiones**: 1024 x 1792 píxeles (vertical)
- **Formato**: PNG
- **Relación de aspecto**: 9:16

## Arquitectura de Generación

La aplicación utiliza un enfoque de "composición unificada":

1. **Prompt completo**: Se construye un prompt detallado que incluye todos los datos del evento
2. **Generación única**: La IA crea la invitación completa en una sola generación
3. **Sin superposiciones**: No se utilizan capas de texto HTML/CSS sobre un background
4. **Tipografía integrada**: El texto es parte integral del diseño generado por la IA

## Campos W4H1

El sistema utiliza una estructura W4H1 (Who, What, When, Where, Why, How) para organizar la información del evento:

- **Who**: Quién celebra / Quién es el anfitrión
- **What**: Tipo de evento
- **When**: Fecha y hora
- **Where**: Lugar y dirección
- **Why**: Motivo / Mensaje especial
- **How**: Código de vestimenta / Contacto

## Licencia

Este proyecto es propiedad del profesor Édgar Herrera Morales.

## Soporte

Para problemas o consultas, contacta al equipo de desarrollo.
