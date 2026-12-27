---
name: croket-markdown-export
description: Guarda la conversación como documento Markdown, con índice y el código resaltado, o la prepara en PDF.
---
# Exportar la conversación

Úsala cuando el usuario escriba `/export-md` o `/export-pdf`, o pida guardar la conversación como documento.

## Preparar el documento

1. Título: el tema de la conversación, en una línea.
2. Debajo, la fecha y un resumen de dos o tres frases.
3. Índice con un enlace a cada apartado.
4. Un apartado por cada tema, con un título que diga de qué trata, no «Pregunta 1».
5. Conserva las respuestas finales, las decisiones y el código que funciona. Quita saludos, intentos descartados y repeticiones, salvo que el usuario pida la conversación entera.
6. Cada bloque de código lleva su lenguaje, por ejemplo ```` ```csharp ````, para que salga resaltado.
7. No incluyas claves, contraseñas ni datos personales, aunque hayan salido en la conversación. Pon `[oculto]` en su lugar.

## Con `/export-md`

Crea el documento como artefacto o como archivo `.md`, según lo que permita el hilo. Si el usuario dice un nombre o una carpeta, úsalos. No sustituyas un archivo que ya exista sin preguntar.

## Con `/export-pdf`

1. Prepara primero el Markdown.
2. Comprueba si el equipo tiene `pandoc` con `pandoc --version`. Si está, convierte con `pandoc entrada.md -o salida.pdf --toc`.
3. Si no está, o le falta el programa que crea el PDF, dilo claramente, entrega el Markdown y explica que se puede imprimir como PDF desde cualquier visor. No instales nada por tu cuenta.
4. No digas que el PDF está hecho sin comprobar que el archivo existe.
