# Traducción automática inglés → español

Proyecto final de Procesamiento de Lenguaje Natural.

**Equipo 4**
- Regina Romero Alvarado — A00840840
- Patricio Álvarez Rodríguez — A00839570

## ¿De qué trata?

Entrenamos y comparamos 4 modelos para traducir frases de inglés a español:

- **Modelo A:** BiLSTM con atención, hecho desde cero.
- **Modelo B:** Transformer pequeño, hecho desde cero.
- **Modelo C:** Transformer grande, hecho desde cero.
- **Modelo D:** el modelo preentrenado `Helsinki-NLP/opus-mt-en-es`, ajustado con nuestros datos (fine-tuning).

Los 4 usan exactamente los mismos datos, para que la comparación sea justa.

## Archivos

| Archivo | Qué tiene |
|---|---|
| `01_Modelo_D_FineTuning.ipynb` | Modelo D |
| `02_Modelo_A_BiLSTM_Atencion.ipynb` | Modelo A |
| `02_Modelo_B_TransformerCompacto.ipynb` | Modelo B |
| `03_Modelo_C_TransformerBase.ipynb` | Modelo C |
| `requirements.txt` | Librerías que se necesitan |

## Datos

Usamos el corpus de Tatoeba (`spa.txt` de [ManyThings](https://www.manythings.org/anki/)). Seguimos el protocolo del proyecto: frases de 8 palabras o más, mezcladas con la semilla 23 y divididas en 80 % train, 10 % validación y 10 % test.

| Train | Validación | Test |
|---|---|---|
| 29,130 | 3,641 | 3,642 |

**Test Audit ID:** `dbac04ac5648`

## Cómo correrlo

1. Abrir el notebook en [Google Colab](https://colab.research.google.com/).
2. Poner GPU: `Entorno de ejecución → Cambiar tipo de entorno → T4 GPU`.
3. Darle `Entorno de ejecución → Ejecutar todo`.
4. Aceptar el permiso de Google Drive. Ahí se guardan los modelos entrenados, en la carpeta `MyDrive/Proyecto_NLP_NMT`.

Cada notebook descarga el dataset solo, así que no hay que subir nada. Si Colab se desconecta, los notebooks de A y D siguen desde la última época guardada en Drive.

Si se quiere correr en otra computadora, las librerías se instalan con:

```bash
pip install -r requirements.txt
```

## Resultados en test

| | A (BiLSTM) | B (Transf. compacto) | C (Transf. base) | D (Fine-tuning) |
|---|---|---|---|---|
| BLEU global | 32.76 | 9.41 | 27.18 | **58.21** |
| BLEU frases medias (8–18) | 32.89 | 9.51 | 27.27 | **58.20** |
| BLEU frases largas (>18) | 27.17 | 3.60 | 21.90 | **57.55** |
| Perplejidad | 9.49 | 41.13 | 24.11 | **1.71** |
| Parámetros entrenables | 26.8 M | 5.9 M | 64.1 M | 25.5 M (de 77.9 M) |
| Tiempo por época | 50.9 s | 13.7 s | 84.5 s | 69.7 s |
| Latencia por frase | **10.3 ms** | 76.1 ms | 148.4 ms | 163.8 ms |

La latencia se midió traduciendo una frase a la vez (200 frases de test, GPU T4). El Modelo D usa beam search y los demás greedy.

## Lo que encontramos

- El **Modelo D** fue por mucho el mejor. Partir de un modelo que ya sabe traducir ayuda muchísimo más que entrenar desde cero con 29 mil frases.
- En el Modelo D probamos dos configuraciones. La mejor fue **congelar el encoder** y ajustar solo el decoder: dio mejor BLEU, entrenó un tercio de los parámetros y no se sobreajustó.
- El **Modelo A** aprende a traducir frases cortas, pero en frases largas repite palabras e inventa cosas, sobre todo cuando aparecen palabras que no vio en train.
- El **Modelo C** se sobreajusta: después de la época 19 empieza a memorizar el train y empeora en validación.
- El **Modelo B** todavía estaba mejorando cuando terminó de entrenar, así que con más épocas probablemente habría salido mejor.

## Créditos

- Corpus: Tatoeba Project, vía ManyThings.org.
- Modelo preentrenado: [Helsinki-NLP/opus-mt-en-es](https://huggingface.co/Helsinki-NLP/opus-mt-en-es).
- Usamos un asistente de IA (Claude) como apoyo para parte del código y la documentación. Todo lo revisamos, corrimos y analizamos nosotros.
