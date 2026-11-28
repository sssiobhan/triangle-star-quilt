# Triangle Star Quilt Block

Live page: https://sssiobhan.github.io/triangle-star-quilt/

A quilt block pattern rebuilt in pure CSS — no images — for CS50A
Module 10: CSS Box Model (Ethan Wilde, Fall 2026).

## The star

The middle pattern from the Quilt Block Library screenshot: an
8-point star on a teal square. I measured the photo first-hand:

- Teal background `#82aca8`, olive points `#676557`, dark points `#312d2a`.
- The star is 8 triangles meeting at the center. Each triangle is the
  center plus two neighboring outer points. The outer points are the
  four corners of the square and four short points halfway to each
  edge midpoint.
- The triangles alternate olive / dark around the star.

Each triangle is a `div` clipped with `clip-path: polygon()`. The
Module 10 border trick (zero-size div, thick borders) cannot draw
these exact triangles — each one leans so far that the center's
projection falls outside its base — so the page also includes a real
border-trick triangle and a border-radius circle, the techniques from
the module's two example links:

- https://www.howtocreate.co.uk/tutorials/css/slopes (border triangles)
- https://css-tricks.com/the-shapes-of-css/ (Shapes of CSS gallery)

## The page

- `index.html` — the star (8 clip-path triangles) plus the Module 10
  shapes section.
- `style.css` — all the CSS. Three shapes, three different position
  values (star `relative`, triangle `absolute`, circle `static`), each
  with a `:hover` rule. Hover the star and the olive and dark points swap.

## Credit

Quilt block pattern from the Quilt Block Library at
scissortailquilting.com. Page code written with lizard man, an AI
assistant, for CS50A Module 10. Not posted to the school server.
