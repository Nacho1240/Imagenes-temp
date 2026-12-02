# Tarea 3 · Procesamiento de Imágenes

Dos aplicaciones web hechas con Gradio que comparten el mismo núcleo: puntos de interés, emparejamiento y homografía con RANSAC.

- **Antes y después:** alinea dos fotos de una misma escena y marca los objetos que aparecieron o desaparecieron.
- **Panorama:** une 2 o 3 fotos tomadas girando el teléfono.

En las dos el usuario elige el método de emparejamiento (SIFT, ORB o DISK + LightGlue) y la app muestra los pares que respetan la homografía y sus medidas.

**Entrega:** martes 1 de diciembre, 23:59.
**Demostración e interrogación:** jueves 3 de diciembre, en clases. La demostración es grupal y vale 50 %, la interrogación es individual y vale el otro 50 %. No hay informe.

## Contenido del repositorio

```
Tarea3_Apellido1_Apellido2_Apellido3.ipynb   cuaderno (renombrar con los apellidos antes de entregar)
imagenes/
├── cambios/     set común: pares facil y medio
├── panorama/    set común: panorama de 3 fotos (1.jpeg, 2.jpeg, 3.jpeg)
└── propias/     fotos nuestras: antes.jpeg y despues.jpeg (par dificil) y pano_1, pano_2, pano_3
```

El par `dificil` es nuestro par propio de cambios, según lo que indicó el profesor, así que `PARES["dificil"]` apunta a `imagenes/propias/antes.jpeg` y `despues.jpeg`.

## Estado

Todo el cuaderno está implementado y corre de principio a fin.

- Parte 1: `emparejar` con SIFT, ORB y DISK + LightGlue, `estimar_homografia` con MAGSAC y `medidas`.
- Parte 2: `alinear` y `detectar_cambios`.
- Parte 3: `panorama`, con la foto central como referencia.
- Parte 4: Tablas 1, 2 y 3. La columna `alineó` de la Tabla 1 está en el diccionario `ALINEO`, decidida mirando los tableros.

Lo que no se modifica, según el enunciado: las funciones marcadas como *Entregado*, la interfaz de Gradio y los parámetros fijos (`LADO_MAX = 1024`, `RAZON = 0.8`, `UMBRAL_RANSAC = 5.0`, `MIN_INLIERS = 15`).

## Cómo ejecutarlo en Colab

1. Abrir el cuaderno en Colab y cambiar el entorno a GPU (Entorno de ejecución → Cambiar tipo de entorno → T4).
2. Ejecutar todo. La primera celda instala `gradio` y `kornia`. Si Colab pide reiniciar la sesión, se acepta y se sigue desde la celda siguiente.
3. La segunda celda clona este repositorio cuando no encuentra la carpeta `imagenes/`, así que no hay que subir nada a mano.
4. La última celda queda corriendo y muestra un enlace `https://....gradio.live`, que se abre en el teléfono. El enlace funciona solo mientras esa celda siga activa.

Para la entrega, el cuaderno se descarga desde Colab con las salidas guardadas.

## Entregables

1. Cuaderno `Tarea3_Apellido1_Apellido2_Apellido3.ipynb`, ejecutado completo y con las salidas, incluidas las tres tablas.
2. La carpeta `imagenes/propias/` comprimida en un `.zip`.
3. Video de respaldo de hasta 2 minutos, grabado con el teléfono, con las dos apps funcionando.

El zip y el video se guardan en `entrega/`, que está en el `.gitignore`.

## Para la demo y la interrogación

El profesor puede preguntarle a cualquiera sobre cualquier parte, así que los tres tenemos que manejar todo el flujo. Los temas que marca el enunciado son:

- El flujo completo: detectar, describir, emparejar, RANSAC y homografía.
- La prueba de razón de Lowe, por qué SIFT usa L2 y ORB Hamming, y qué cambia con el método aprendido.
- Por qué muchos inliers no garantizan una buena alineación, y por qué el error de los inliers queda bajo el umbral de RANSAC.
- Casos de fracaso: paralaje, iluminación, poca textura y ángulo. En nuestros resultados, el par medio no tiene cambios reales y aun así se detectan cajas, y el panorama propio muestra fantasmas en los árboles por paralaje.
- Cómo leer cada tabla.

Antes del jueves:

- [ ] El cuaderno corre en Colab de principio a fin.
- [ ] El enlace de Gradio abre en el teléfono y se puede proyectar.
- [ ] Ensayar la demo en vivo con escenas que tengan textura (libros, papeles, objetos con letras).
- [ ] Tener el video de respaldo a mano.

## Git

Antes de trabajar, `git pull`. El cuaderno se sube sin salidas mientras se edita, para evitar conflictos, y solo la versión final va con salidas.
