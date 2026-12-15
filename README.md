# Rutas Turísticas de Popayán

**Diego Pachajoa · Frontend developer · SENA internship, Colombia**

[Try the interactive demo](https://diegofer01.github.io/Rutas-Popayan/) · [View the portfolio PDF](Rutas_Popayan_Portfolio.pdf) · [Read the original code excerpts](Code.md)

## My contribution

During my internship at SENA, I designed and built the complete visitor interface shown here for a team tourism project. I used React and CSS Flexbox for the homepage, route cards and reservation screen. I used Framer Motion to make the photo galleries draggable.

Visitors can browse five activities on the homepage and explore four routes in a separate section. On a route card, dragging the photos keeps the route name and description in place. On the reservation screen, I separated trip details and visitor information into two panels.

![Home page and nature card in the portfolio demo](Rutas_Popayan_Upwork.png)

## Try the interface

For offline use, [download the standalone HTML file](index.html) with the raw file download button, then open it in a browser. The Spanish-language demo works offline without a build step.

1. **Inicio** — use the large arrows below the card to move through five activities. Go back from the first card to see the last one.
2. **Rutas** — move to San Juan de Puelenje. Drag its photos horizontally or use the small arrows. The route title and description stay in place.
3. **Reserva** — compare the trip details and personal information panels. The controls are disabled. The demo cannot collect information or book a trip.

## What the original project used

- **React and JavaScript** for reusable cards and circular navigation.
- **CSS Flexbox** for the panels, controls and image strip.
- **Framer Motion** for horizontal dragging.

## About this portfolio version

The demo adapts the project’s React components and styles for offline viewing. It adds mobile layout adjustments, a smaller navigation menu, keyboard controls and gallery bounds based on the available photos. The default **Por tema** option puts a matching project cover first. **Carpetas del ZIP** uses the numbered photos available in each directory. Some folders contain identical photos.

The screenshots show this adaptation. The excerpts in [Code.md](Code.md) document the original implementation. The administrative tools, user services, sign-in and live reservations are outside this sample.

This is a personal portfolio presentation of a team project. It is not an official tourism or booking service. The original images and marks belong to their respective owners.
