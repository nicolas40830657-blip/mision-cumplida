# Misión Cumplida

Prototipo navegable de la app (misionero, aliado y administrador): un juego de turismo por Misiones donde los usuarios cumplen misiones en lugares reales, suben de nivel (de Recién Llegado a Misionero de Ley) y reservan actividades de aliados locales.

## Cómo verlo

Abrí `index.html` en el navegador. Funciona sin instalar nada y usa datos de ejemplo que se guardan solo en tu navegador.

## Demo del mapa real

`mapa.html` muestra el mapa satelital de Misiones con MapLibre y las misiones encima. Por defecto usa imágenes de Esri sin clave; con un token público de Mapbox se ve el satelital de Mapbox.

## Identidad visual

Paleta, tipografías (Rubik Dirt, Archivo Black e Inter) y el tucán como personaje. Los stickers, fondos e ícono están en `img/marca/`.

## Cómo entrar

Al abrirlo elegís el rol: misionero, aliado o administrador. Para volver a elegir: Perfil › Cambiar de rol, o en el aliado: Más › Cambiar de rol.

## Qué incluye: misionero

- Mapa de inicio con misiones, aliados y misioneros cerca
- Misiones con pasos, pistas y check-in (GPS simulado, QR, foto o respuesta)
- Actividades con turnos y cupos: reservás sin pagar y pagás allá
- Progreso: niveles, racha, insignias, caminos del Mate y la Tierra Colorada, ranking
- Comunidad: historias con foto, menciones con @ y álbumes por misión
- Notificaciones con contador

## Qué incluye: aliado

- Hoy: mapa con los misioneros que llegan y sus reservas
- Reservas en lista o semana: confirmar, rechazar, cancelar, marcar asistencia o no vino
- Escaneo del QR del misionero (al validarlo, el misionero avanza en su misión)
- Actividades: crear y editar con foto, precios, cupos, horarios y promos; se ven al instante en la app
- Ventas y métricas, opiniones con respuesta, misiones patrocinadas y mensajes
- Botón fijo "Ver como misionero" para revisar cómo queda lo publicado

## Qué incluye: administración

- Inicio con mapa, números del día y todo lo que hay para revisar
- Partners: alta, aprobación (Socio Fundador con código), contrato, comisión y estado; pausar un partner lo saca de la app
- Misiones: crear y editar con pasos y check-in, programar por temporada, pausar y aprobar las propuestas de partners
- Usuarios: lista, actividad, suspender, moderación de historias y reportes
- Finanzas: ventas, comisiones y liquidaciones por partner
- Métricas: activos, misiones cumplidas, conversión de misión a reserva, ciudades y partners top
- Comunicación: promos en historias, avisos a partners y newsletters, siempre como borrador que aprueba el director
- Equipo y permisos: módulos por persona (probá entrar como la contadora o el de contenido desde Más)

## Próximo paso

1. Conexión a Supabase (login, base de datos, fotos y tiempo real) y publicación
