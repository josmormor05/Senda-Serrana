# Informe · Práctica UD4 · Optimiza las imágenes

Nombre y apellidos: José Manuel Morante Morales
Grupo: 2º DAW

## 1. Pesos antes y después

Rellena una fila por foto con los datos que veas en la pestaña Red y en Squoosh.
El ahorro es (peso original − peso WebP) / peso original × 100.

| Imagen | Peso original | Anchura final (px) | Peso WebP | Peso JPEG optimizado | Ahorro del WebP (%) |
|--------|---------------|--------------------|-----------|----------------------|---------------------|
| foto-1 | 2.402 kB | 1440 | 92,3 kB | | 96,16 % |
| foto-2 | 2.401 kB | 1440 | 87,3 kB | | 96,36 % |
| foto-3 | 2.405 kB | 1440 | 94,1 kB | | 96,09 % |
| foto-4 | 2.369 kB | 1440 | 88,9 kB | | 96,25 % |
| Total  | 9.577 kB (9.576.572 bytes / 9,13 MB en Windows) | 1440 | 362,6 kB (362.630 bytes / 354 KB en Windows) | | 96,21 % |

## 2. Calidad elegida en cada foto

Anota la calidad que has usado en el WebP y qué has visto al comparar con el original
con el deslizador de Squoosh (en qué zona se nota antes la pérdida: cielo, sombras, bordes...).

| Imagen | Calidad WebP | ¿Se nota la diferencia? | Por qué elijo esa calidad |
|--------|--------------|-------------------------|---------------------------|
| foto-1 | 85 (Effort 6) | Apenas se aprecia a simple vista en la vista general; en calidades menores (60–80) se nota antes en el cielo y bordes de árboles | Mantiene limpio el degradado del cielo y los contornos de las copas de árboles en primer plano sin disparar el peso (92,3 kB, 96,16 % de ahorro) |
| foto-2 | 85 (Effort 6) | Prácticamente imperceptible en el conjunto; al bajar calidad se aprecia pérdida en el halo luminoso del sol/cielo y en las sombras del follaje | Conserva la transición suave de luz en el cielo y el detalle en las sombras y bordes de las montañas y árboles con 87,3 kB (96,36 % de ahorro) |
| foto-3 | 85 (Effort 6) | Muy sutil al mover el deslizador; en calidades inferiores se notan antes bandas de color en el cielo y pérdida de definición en bordes | Preserva los tonos cálidos del cielo/horizonte y los bordes entre montañas y vegetación inferior con 94,1 kB (96,09 % de ahorro) |
| foto-4 | 85 (Effort 6) | Apenas perceptible en el uso normal; en calidades más bajas se nota antes en las zonas de luz del cielo y en los bordes de las copas | Mantiene nitidez en los bordes de los árboles y montañas y evita artefactos en el cielo claro con 88,9 kB (96,25 % de ahorro) |

## 3. Capturas que se entregan (carpeta capturas/)

- [x] red-antes.png: pestaña Red filtrada por Img, con el total de transferencia, antes de optimizar.
- [x] red-despues.png: la misma pestaña, después de optimizar.
- [x] squoosh-comparador.png: Squoosh con el deslizador de comparación a la vista.
```[cite: 6, 7, 8, 9, 10, 11, 12, 13, 18, 19]

Si me dices cuánto pesan los 4 `foto-X.jpg` optimizados (o mandas una captura con sus tamaños), te relleno esa columna al instante.