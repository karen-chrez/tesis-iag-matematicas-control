# Prompts

Los prompts están congelados: se redactaron antes de las corridas y no se modificaron entre ellas. Si alguno cambia, se guarda como una versión nueva y se anota aquí.

## Condición zero-shot

Los 50 ejercicios usan la misma instrucción, junto con la imagen del enunciado:

```text
Resuelve este problema
```

## Condición IDEAR

Un prompt por ejercicio, con cinco elementos:

| Elemento | Contenido |
| --- | --- |
| Identidad | Profesor de Matemáticas Avanzadas en un posgrado de control automático (igual en todos) |
| Destinatario | Estudiante de primer semestre de maestría con los antecedentes del tema (uno por tema) |
| Estructura | Organización por inciso o por pasos, una ecuación por línea, tabla resumen y código MATLAB |
| Acción | «Resuelve el problema de la imagen adjunta» (igual en todos) |
| Referencia | Convenciones del curso (Zill, Ogata), específicas de cada ejercicio |

Un archivo por tema:

- [1_ecuaciones_diferenciales.md](1_ecuaciones_diferenciales.md)
- [2_transformada_laplace.md](2_transformada_laplace.md)
- [3_transformada_z.md](3_transformada_z.md)
- [4_espacio_estado.md](4_espacio_estado.md)
- [5_dominio_frecuencia.md](5_dominio_frecuencia.md)

El texto se tomó de las fichas de registro de ChatGPT. En las fichas de Gemini, EDO-02 usa viñetas «•» en lugar de «-» y EDO-10 no tiene el punto final; el contenido es el mismo.
