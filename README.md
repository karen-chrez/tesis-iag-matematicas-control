# El uso de Inteligencia Artificial Generativa aplicada a cursos de Matemáticas Avanzadas para Control

Material de la tesis de maestría de **Ing. Karen Chamú Ramírez**, Centro Nacional de Investigación y Desarrollo Tecnológico (TecNM/CENIDET).
Director de tesis: **Dr. Enrique Quintero Mármol Márquez**.

**Página del proyecto:** <https://karen-chrez.github.io/tesis-iag-matematicas-control/>

El repositorio reúne el corpus experimental de la tesis: las 200 respuestas de ChatGPT y Gemini a 50 ejercicios del curso, cada una con su ficha de registro, los prompts utilizados y, conforme se completen, las soluciones de referencia y la evaluación.

> **Enunciados.** Las imágenes de los ejercicios no se publican; se comparten por separado con el comité revisor. Los ejercicios de los temas 2 a 5 fueron proporcionados por el director de tesis. Los de ecuaciones diferenciales son ejercicios propuestos de *Cuaderno de ejercicios de ecuaciones diferenciales* (Ramírez Galindo y Arenas Sánchez, Facultad de Ingeniería, UNAM, 2009); ver [Procedencia de los ejercicios](#procedencia-de-los-ejercicios).

## Estado

| Componente | Avance |
| --- | --- |
| Ejercicios seleccionados y clasificados | 50 / 50 |
| Respuestas de IAG con ficha de registro | 200 / 200 |
| Prompts IDEAR (congelados) | 50 / 50 |
| Soluciones de referencia | En proceso (`referencias/`) |
| Rúbrica y matriz de evaluación | En proceso (`evaluacion/`) |

## Estructura

```
├── index.html           Página del proyecto (GitHub Pages)
├── articulo/            PDF del artículo presentado en el CITCA 2026
├── respuestas/          200 PDF: ficha de registro + respuesta completa
│   └── <tema>/          <ID>.pdf, por ejemplo EDO-01-GPT-IDEAR.pdf
├── prompts/             Instrucciones zero-shot e IDEAR, tal como se registraron
├── referencias/         Soluciones de referencia, una carpeta por ejercicio
├── evaluacion/          Rúbrica, matriz de evaluación y resultados
└── registro.csv         Índice de las 200 respuestas con los datos de cada ficha
```

## Diseño experimental

50 ejercicios × 2 herramientas × 2 condiciones = **200 respuestas**, una por combinación.

| Factor | Niveles |
| --- | --- |
| Tema (10 ejercicios cada uno) | Ecuaciones diferenciales · Transformada de Laplace · Transformada Z · Espacio de estado · Dominio de la frecuencia |
| Herramienta | ChatGPT · Gemini |
| Condición de instrucción | Zero-shot (`Resuelve este problema`) · IDEAR (Identidad, Destinatario, Estructura, Acción, Referencia) |

### Modelos y condiciones de uso

| Plataforma | Cuenta | Modelo (según el selector) | Nivel de razonamiento | Fechas de las corridas |
| --- | --- | --- | --- | --- |
| ChatGPT | Plus | GPT-5.6 Sol | Alta | 27-nov-2026 a 06-dic-2026 |
| Gemini | Educativa (TecNM/CENIDET) | Hydrogen | Alta | 28-nov-2026 a 06-dic-2026 |

Todas las respuestas se obtuvieron en la aplicación de escritorio, con la memoria (memorias guardadas y chats anteriores) y las instrucciones personalizadas desactivadas y sin herramientas activas.

### Protocolo

1. Conversación nueva para cada respuesta, sin mensajes previos ni de seguimiento.
2. La imagen del ejercicio y el prompt completo en un solo mensaje.
3. Se conserva la primera respuesta, sin regenerarla.
4. La respuesta se guarda en PDF junto con su ficha de registro, que llena la investigadora y no el modelo.

## Identificadores

Cada respuesta tiene un ID con la forma `TEMA-NN-PLATAFORMA-CONDICIÓN`, por ejemplo `EDO-01-GPT-IDEAR`.

| Código | Tema | Numeración global |
| --- | --- | --- |
| `EDO` | Ecuaciones diferenciales | E01–E10 |
| `LAP` | Transformada de Laplace | E11–E20 |
| `TRZ` | Transformada Z | E21–E30 |
| `ESP` | Espacio de estado | E31–E40 |
| `DFR` | Dominio de la frecuencia | E41–E50 |

`GPT` = ChatGPT, `GEM` = Gemini; `ZERO` = zero-shot, `IDEAR` = IDEAR. La columna `id_global` de `registro.csv` relaciona cada ID con la numeración E01–E50 usada en los reportes.

## Procedencia de los ejercicios

| Tema | Fuente |
| --- | --- |
| Ecuaciones diferenciales (E01–E10) | Ramírez Galindo, M. y Arenas Sánchez, E. (2009). *Cuaderno de ejercicios de ecuaciones diferenciales*. División de Ciencias Básicas, Facultad de Ingeniería, UNAM. |
| Transformada de Laplace, transformada Z, espacio de estado y dominio de la frecuencia (E11–E50) | Ejercicios proporcionados por el Dr. Enrique Quintero Mármol Márquez |

Ubicación de los ejercicios de ecuaciones diferenciales en el cuaderno (sección «Ejercicios propuestos» de cada tema; página impresa):

| Ejercicio | ID | Tema del cuaderno | Ejercicio propuesto | Página |
| --- | --- | --- | --- | --- |
| E01 | `EDO-01` | 2. Ecuaciones diferenciales de primer orden | 6 | 46 |
| E02 | `EDO-02` | 2. Ecuaciones diferenciales de primer orden | 10 | 47 |
| E03 | `EDO-03` | 2. Ecuaciones diferenciales de primer orden | 17 | 49 |
| E04 | `EDO-04` | 2. Ecuaciones diferenciales de primer orden | 19 | 49 |
| E05 | `EDO-05` | 3. Ecuaciones diferenciales lineales | 3 | 104 |
| E06 | `EDO-06` | 3. Ecuaciones diferenciales lineales | 5 | 105 |
| E07 | `EDO-07` | 2. Ecuaciones diferenciales de primer orden | 5 | 46 |
| E08 | `EDO-08` | 3. Ecuaciones diferenciales lineales | 14 | 107 |
| E09 | `EDO-09` | 3. Ecuaciones diferenciales lineales | 12 | 107 |
| E10 | `EDO-10` | 3. Ecuaciones diferenciales lineales | 7 | 105 |

## Productos relacionados

- Chamú Ramírez, K. y Quintero Mármol Márquez, E. «The Use of Generative Artificial Intelligence in Advanced Mathematics Courses» (presentado como «El uso de Inteligencia Artificial Generativa en cursos de Matemáticas Avanzadas»). 7.º Congreso Internacional de Tecnología y Ciencia Aplicada (CITCA 2026), TecNM/CENIDET, noviembre de 2026. [PDF del artículo](articulo/Chamu_Quintero_CITCA2026.pdf) · Material suplementario: <https://karen-chrez.github.io/material-suplementario-iag/>
