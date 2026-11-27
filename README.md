# Proyecto Vanessa — Game Assets

Assets oficiales del juego de plataformas **Proyecto Vanessa** (protagonizado por Vanessa).

## Estructura del repositorio

- `assets/` — Las 14 imágenes originales en `.jpg` (`1376x768`) descargadas y etiquetadas secuencialmente según su rol y emoción.
- `sprites/` — Versiones `.png` con fondo transparente, sombras de piso removidas y **celdas de tamaño uniforme** en tira horizontal (`N × 1`) listas para dibujar en HTML5 Canvas / Phaser / PixiJS sin halos ni cortes.
- `assets_manifest.json` — Manifiesto JSON con las URLs raw, cantidad de frames, dimensiones de celda (`frame_width`, `frame_height`) y rol lógico de cada asset.

## Inventario y URLs directas (`raw.githubusercontent.com`)

Base URL: `https://raw.githubusercontent.com/YomarRo/proyecto-vanessa-assets/main`

| Archivo | Frames | Celda PNG (`sprites/`) | Rol en el juego |
|---|---:|---|---|
| `01_escena_principal_vanessa.jpg` | 1 | *(solo en `assets/`)* | Portada, referencia de estilo visual (cielo, montañas, plataformas de tierra/pasto, moneda, corazón, Vanessa saludando). |
| `02_spritesheet_correr_normal` | 8 | `178 x 278` | Estado estable: correr/moverse normalmente. |
| `03_spritesheet_saltar` | 7 | `221 x 529` | Salto normal (secuencia: impulso, ascenso, ápice, caída, aterrizaje, recuperación). |
| `04_spritesheet_tomar_pastilla_curarse` | 6 | `285 x 388` | Animación al tomar Litio o Risperidona y estabilizarse (termina con brillos verdes `+`). |
| `05_spritesheet_correr_enojada` | 6 | `241 x 346` | Episodio de **Ira sin razón** (salto automático constante; jugador solo controla dirección horizontal). |
| `06_spritesheet_caminar_cansada` | 8 | `190 x 320` | Episodio de **Insomnio** (lentitud + efecto borroso; se quita tomando **Risperidona**). |
| `07_spritesheet_correr_asustada` | 7 | `210 x 278` | Estado de crisis / ansiedad / alerta cuando falta medicación o recibe daño. |
| `08_spritesheet_correr_feliz` | 8 | `202 x 295` | Episodio de **Manía** (corre sola automáticamente sin freno; el jugador solo puede saltar). |
| `09_spritesheet_correr_emocionada` | 6 | `245 x 319` | Euforia intensa / aceleración maníaca o celebración al completar objetivo. |
| `10_spritesheet_caminar_triste` | 8 | `192 x 367` | Episodio de **Depresión** (velocidad muy ralentizada, no puede saltar). |
| `11_spritesheet_caminar_llorando` | 8 | `200 x 337` | Episodio de **Depresión severa** (llanto, lentitud extrema, sin salto). |
| `12_item_pastilla_R_rosa` | 1 | `628 x 574` | Ítem **Risperidona (`R +`)**: quita el insomnio y restaura visión/velocidad normal. |
| `13_item_pastilla_Li_azul` | 1 | `604 x 608` | Ítem **Litio (`Li`)**: consumo periódico para mantener la estabilidad y evitar episodios. |
| `14_item_libro_magico` | 1 | `905 x 697` | Recompensa de nivel: **El Diario de Layla**. |
