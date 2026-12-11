# Asistente de Liturgia — prueba de roles v3.0.1

Esta entrega es una prueba reversible para el generador del programa de culto. La plantilla `plantilla.webp` se conserva exactamente igual; las etiquetas se dibujan mediante JavaScript en la vista previa del lienzo y se incorporan al JPG exportado.

## ¿Qué cambió?

- En la columna RESPONSABLES, la persona que conduce la actividad aparece con etiqueta azul: **Dirige, Anuncia, Invita o Presenta**, según la parte del programa.
- La persona que desarrolla la participación aparece con etiqueta verde: **Dirige oración, Realiza, Interpreta o Predica**.
- La etiqueta de cada rol se genera automáticamente. No hay campos nuevos ni que escribir las funciones semanalmente.
- Las etiquetas se ajustan a la anchura de la columna para reducir desbordamientos.
- Se adapta internamente el dibujo a las dimensiones reales de la plantilla (971 × 2048) manteniendo el sistema de coordenadas 1728 × 3642, sin alterar la plantilla original.
- Se mantienen el formulario, el almacenamiento local, la fecha, la exportación a JPG y las acciones de compartir.

## Instalación en GitHub Pages

1. Haz una copia de seguridad del sitio actual.
2. Sustituye `index.html`, `script.js` y `styles.css` por los del ZIP. Sube `plantilla.webp` solo si no la tienes ya publicada.
3. Revisa la vista previa con tus nombres, y exporta un JPG antes de compartir el resultado con la congregación.
4. Esta versión es una prueba: si prefieres el diseño anterior, vuelve a subir los archivos del respaldo. No borres los datos del navegador.

## Archivos

- `index.html`: formulario y vista previa.
- `script.js`: dibujo de etiquetas, nombres y exportación.
- `styles.css`: apariencia de la aplicación web (sin cambios funcionales).
- `plantilla.webp`: fondo de la liturgia, **sin modificaciones**.
- `NOTAS_PRUEBA_ROLES.md`: detalles de cambios.

## Consideración

La distribución de acompañantes se mantiene como estaba en la versión fuente. Las funciones se asignan según el bloque del culto. Verifica el programa final antes de usarlo públicamente, especialmente si una persona ocupa varias responsabilidades.
