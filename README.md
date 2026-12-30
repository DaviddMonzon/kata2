# Kata 2 - Ingeniería del Software II

**Autor:** David Monzón Sarmiento · Universidad de Las Palmas de Gran Canaria

## Objetivo

Practicar la entrada de datos en Java con streams: cómo se codifica un texto en bytes, cómo se lee un fichero con distintos lectores y cómo se leen datos desde una URL para convertirlos en objetos.

La versión final lee de una URL un fichero TSV de películas, convierte cada fila en un `Movie` y las muestra por consola.

## Vídeo

Vídeo explicativo: https://youtu.be/T3DMYqmO49U

## Compilar y ejecutar

Hace falta **JDK 27**, Maven y conexión a Internet, porque los datos se leen de GitHub. No tiene dependencias externas.

```bash
git clone https://github.com/DaviddMonzon/kata2.git
cd kata2
mvn compile
java -cp target/classes software.ulpgc.katas.Main
```

También se puede abrir en IntelliJ IDEA y ejecutar `Main`.

## Estructura

El código está en `src/main/java/software/ulpgc/katas`:

| Clase | Responsabilidad |
|---|---|
| `Movie` | Record con el nombre, el año, el director y la duración de una película |
| `Main` | Abre la URL, salta la cabecera, convierte cada fila en un `Movie` y las muestra |

Los datos:

| Fichero | Contenido |
|---|---|
| `hello.txt` | Texto de ejemplo para los pasos de lectura de ficheros |
| [`movies.tsv`](https://github.com/DaviddMonzon/kata2/blob/main/movies.tsv) | Las películas, separadas por tabuladores. Está en la rama `main`, de donde lo lee el programa |

## Pasos

Cada paso de la kata es un commit:

1. Texto y bytes: codificar y decodificar con UTF-8 e ISO-8859-1.
2. Leer un fichero con `FileReader`, primero cerrándolo a mano y después con *try-with-resources*.
3. Decorar la lectura con `BufferedReader` y con `BufferedInputStream`.
4. Leer desde una URL.
5. Convertir las filas en objetos `Movie`, primero con un bucle y después con programación funcional.

## Repeticiones

La kata está hecha tres veces, cada una en su rama y siguiendo los mismos pasos desde el commit `Project created`:

| Rama | Fecha |
|---|---|
| `develop` | 06/10/2026 |
| `develop-2` | 07/10/2026 |
| `develop-3` | 08/10/2026 |

El código es el mismo en las tres, sin variaciones. La versión final es la de `develop-3`, que está en `master`.

## Verificación

Comprobaciones manuales, hechas el 30/12/2026 con JDK 27:

| Comprobación | Resultado |
|---|---|
| Compilar el proyecto desde cero | Compila sin errores |
| Codificar en UTF-8 y decodificar en ISO-8859-1 | `Â¡Hola Mundo!`: el texto sale mal si no coinciden |
| Leer `hello.txt` en cada paso de lectura | Las cuatro versiones muestran el mismo contenido |
| Leer `movies.tsv` desde la URL | Muestra las tres películas, sin la cabecera |

Salida de la versión final:

```text
Movie[name=El Padrino, year=1972, director=Coppola, duration=132]
Movie[name=Avatar, year=2011, director=Cameron, duration=182]
Movie[name=La Odisea, year=2026, director=Nolan, duration=178]
```
