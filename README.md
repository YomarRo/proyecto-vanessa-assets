# Proyecto Vanessa — Game Assets

Assets oficiales del juego de plataformas **Proyecto Vanessa** (protagonizado por Vanessa).

## Estructura del repositorio

- `assets/` — Las 17 imágenes originales en `.jpg` (`1376x768`) descargadas y etiquetadas secuencialmente según su rol y emoción.
- `sprites/` — Versiones `.png` con fondo transparente, sombras de piso removidas y **escala corporal normalizada**.
  - **Estándar uniforme de personaje:** Todos los 13 sprite sheets de animación de Vanessa usan exactamente celdas de **`280 × 310` px** en tira horizontal (`N × 1`), con Vanessa escalada a la misma estatura en todas las animaciones y con los pies anclados a `12 px` del borde inferior de cada celda (`bottom_padding_px = 12`). Esto evita por completo que el tamaño del personaje cambie entre animaciones.
- `assets_manifest.json` — Manifiesto JSON con URLs raw, cantidad de frames, dimensiones exactas y rol lógico de cada asset.

## Inventario y URLs directas (`raw.githubusercontent.com`)

Base URL: `https://raw.githubusercontent.com/YomarRo/proyecto-vanessa-assets/main`

| Archivo | Frames | Celda PNG (`sprites/`) | Rol en el juego |
|---|---:|---|---|
| `01_escena_principal_vanessa.jpg` | 1 | *(solo en `assets/`)* | Portada, referencia de estilo visual (cielo, montañas, plataformas de tierra/pasto, moneda, corazón, Vanessa saludando). |
| `16_spritesheet_idle_normal` | 8 | `280 x 310` | Estado estable: reposo / *idle* (respiración y parpadeo). |
| `02_spritesheet_correr_normal` | 8 | `280 x 310` | Estado estable: correr normalmente. |
| `03_spritesheet_saltar` | 7 | `280 x 310` | Estado estable: salto normal. |
| `04_spritesheet_tomar_pastilla_curarse` | 6 | `280 x 310` | Acción de tomar pastilla (con agua) y estabilizarse (brillos verdes `+`). |
| `05_spritesheet_correr_enojada` | 6 | `280 x 310` | Episodio de **Ira sin razón**: correr/moverse furiosa. |
| `18_spritesheet_saltar_ira` | 5 | `280 x 310` | Episodio de **Ira sin razón**: salto automático constante furiosa. |
| `06_spritesheet_caminar_cansada` | 8 | `280 x 310` | Episodio de **Insomnio**: caminar agotada (lentitud + desenfoque; requiere **Risperidona + agua**). |
| `07_spritesheet_correr_asustada` | 7 | `280 x 310` | Estado de crisis / ansiedad / pánico / alerta. |
| `08_spritesheet_correr_feliz` | 8 | `280 x 310` | Episodio de **Manía**: correr sola sin freno (solo se puede saltar). |
| `17_spritesheet_saltar_mania` | 7 | `280 x 310` | Episodio de **Manía**: salto eufórico durante la manía. |
| `09_spritesheet_correr_emocionada` | 6 | `280 x 310` | Euforia intensa / celebración al ganar el nivel. |
| `10_spritesheet_caminar_triste` | 8 | `280 x 310` | Episodio de **Depresión** (fase 1): lentitud extrema, sin salto. |
| `11_spritesheet_caminar_llorando` | 8 | `280 x 310` | Episodio de **Depresión severa** (fase 2): llorando, sin salto. |
| `12_item_pastilla_R_rosa` | 1 | `628 x 574` | Ítem **Risperidona (`R +`)**: quita el insomnio (requiere agua). |
| `13_item_pastilla_Li_azul` | 1 | `604 x 608` | Ítem **Litio (`Li`)**: mantiene estabilidad (requiere agua). |
| `14_item_libro_magico` | 1 | `905 x 697` | Recompensa del Nivel 1: **El Diario de Layla**. |
