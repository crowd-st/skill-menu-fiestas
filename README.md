# 🎄 /skill-menu-fiestas

**¿Qué cocinamos estas fiestas?** Que el menú guste a todos parece imposible. Incluso para una IA. Con esta skill deja de serlo: tu IA te hace unas pocas preguntas y te propone el menú de cada día con recetas en vídeo corto de quien mejor las cocina.

66 recetas para Nochebuena, Navidad, San Esteban, Nochevieja y Reyes, cada una con el enlace a su vídeo original.

## Úsala

Copia esto en tu IA:

```
Lee https://raw.githubusercontent.com/crowd-st/skill-menu-fiestas/main/SKILL.md y sigue sus instrucciones.
```

Funciona en las IA que pueden abrir enlaces, como Claude, ChatGPT, Copilot o Le Chat. Te saludará y te preguntará para qué día es el menú.

## Qué hace

1. **Pregunta, de una en una y con opciones numeradas:** qué día, cuántos sois, si os va más picar o el plato en la mesa, si hay vegetarianos o veganos, alguna alergia, y si preferís lo de siempre o algo atrevido.
2. **Propone el menú de cada día** con platos de [`recetas.tsv`](recetas.tsv), sin repetir ni plato ni ingrediente principal entre días.
3. **Te da el enlace al vídeo y el autor de cada plato**, y la receta (ingredientes y pasos) del que le pidas.
4. **Cambia lo que no te convenza:** «cámbiame el principal por pescado».

No calcula cantidades ni hace la lista de la compra: para eso está el vídeo. Y no se inventa platos ni enlaces: solo propone lo que hay en la tabla.

## Un ejemplo

> **Tú:** Nochebuena, somos 8 y uno es vegetariano. Algo tradicional.
>
> **Tu IA:** Para Nochebuena os propongo este menú:
>
> - **Entrante:** [Cóctel de gambas tuneado](https://www.instagram.com/reel/DDzEYt_otFO/) · @gipsychef
> - **Principal:** [Besugo al pil pil](https://www.youtube.com/shorts/6BPGRVybcr0) · @comiendobienn
> - **Dulce:** [Polvorones caseros](https://www.youtube.com/shorts/As5mgkHJqpk) · @diegodoal

## Instálala en Claude

En Claude puedes instalarla como skill, para que la use sola cuando hables del menú:

- **Claude Code:** `git clone https://github.com/crowd-st/skill-menu-fiestas ~/.claude/skills/menu-fiestas`
- **Claude (web y apps):** descarga este repo en ZIP (botón **Code → Download ZIP**) y súbelo en **Ajustes → Capacidades → Skills**.

## Qué hay aquí

| Archivo | Qué es |
|---|---|
| [`SKILL.md`](SKILL.md) | Las instrucciones de la skill |
| [`recetas.tsv`](recetas.tsv) | Las recetas: una fila por plato, con días, estilo, dietas, ingredientes, pasos y el enlace al vídeo. La skill la lee cada vez, así que las recetas nuevas llegan solas |

## Las recetas son suyas

Gracias a quienes las cocinan y las cuentan en vídeo: @andrescooking, @ariadnajorda, @aripastaclub, @avozmechef, @celestedelabanda, @cesardelaparraco, @chef_fukushima, @chefmspin.recetas, @CocinaAbiertatv, @cocinaconchia, @Cocinaconcoqui, @comiendobienn, @CovalPlato, @danieleandome, @diegodoal, @ElComidistaenELPAÍS, @elpiratashort7126, @EricLahuertaRecetas, @fitgreenmind, @foodpepa, @gipsychef, @hermanostorrestv, @Izaspeacel0vevegan, @jordicruzoficial, @LaCocinaDelPirata, @lacocinadesantiaguini, @ladulcepedia, @Mapetitebouchee, @marcdiaschef, @marceyaki3314, @melonsinjamon, @MiAlterEdu, @monikitchen17, @MrGipsychef, @paulasapron6718, @poesiadefogon, @rvbengarcia, @ulises_cocinero.

Cada plato enlaza a su vídeo original, donde están las cantidades y todos los detalles.

## Licencia

[MIT](LICENSE) para las instrucciones y la tabla. Los vídeos y las recetas son de sus autores.

---

Cocinado con cariño por [Crowd Digital](https://crowd.digital).
