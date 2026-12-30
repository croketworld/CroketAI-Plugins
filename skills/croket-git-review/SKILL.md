---
name: croket-git-review
description: Revisa los cambios locales de un repositorio Git y propone el mensaje del commit.
---
# Revisar cambios de Git

Úsala cuando el usuario escriba `/git-review` o `/git-commit-msg`, o pida revisar sus cambios antes de guardarlos. No guardes, subas ni descartes nada: solo se mira y se propone.

## 1. Mirar los cambios

1. `git status --short`: qué archivos cambian y cuáles son nuevos.
2. `git diff --staged`; si no hay nada preparado, `git diff`.
3. Si el cambio es largo, mira primero `git diff --stat` y después archivo por archivo.
4. Lee el archivo entero solo cuando el trozo que ha cambiado no se entienda solo.

## 2. Con `/git-review`: buscar problemas

Busca, por este orden:

1. Claves, contraseñas o datos personales que no deberían guardarse.
2. Errores: casos vacíos, nulos o fuera de rango, condiciones al revés, recursos sin cerrar.
3. Cambios que rompen a quien ya usaba ese código.
4. Restos: texto de depuración, código comentado, archivos que sobran.
5. Pruebas que faltan para lo que ha cambiado.

De cada problema di el archivo y la línea, qué pasa y cómo se arregla, en una o dos frases. Si no encuentras ninguno, dilo así, sin inventar.

## 3. Con `/git-commit-msg`: proponer el mensaje

El mismo cambio tiene que dar siempre el mismo mensaje, así que sigue estas reglas sin adornos:

1. Primera línea: `tipo: qué cambia`, en 72 letras como mucho y sin punto final.
2. Tipo: `feat` si añade algo que se puede usar, `fix` si corrige un fallo, `docs` si solo cambia documentación, `test` si solo cambia pruebas, `refactor` si no cambia lo que hace y `chore` para lo demás. Si hay varios, el primero de esta lista que se cumpla.
3. Escríbela en el idioma de los últimos commits (`git log -5 --format=%s`).
4. Si hay que explicar el porqué, deja una línea en blanco y ponlo debajo, en una o dos frases.
5. Si hay cambios sin relación entre sí, propón separarlos y di qué archivos van en cada commit.

Enseña el mensaje en un bloque de código para poder copiarlo.
