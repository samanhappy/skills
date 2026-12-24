# Editorial visual language

The approved visual reference is [reference-cover.webp](../assets/reference-cover.webp), originally developed for the article "Beyond Tool Calls: Rethinking MCP in 2026". Its progression from a simple path to a connected network is a metaphor for the article, not a literal protocol topology or a product UI.

![Approved editorial-cover reference](../assets/reference-cover.webp)

## Stable visual identity

| Dimension | Direction |
| --- | --- |
| Background | Warm off-white or ivory paper, with subtle, nearly imperceptible texture |
| Primary | Deep ink navy, fine and deliberate linework |
| Secondary | Muted slate blue or cool gray for supporting elements |
| Accent | Restrained teal to emphasize the central transformation or key subject |
| Form | Flat, lightly geometric editorial illustration; simple outlines, deliberate connectors, restrained filled shapes |
| Composition | One dominant idea, clear visual hierarchy, broad negative space, generous margins |
| Mood | Calm, thoughtful, precise, mature technical publishing |
| Typography | None by default; if necessary, use minimal exact words without competing with the illustration |

Approximate palette (not a strict color-matching requirement): ivory `#F6F7F4`, ink navy `#172E48`, slate `#8195A8`, teal `#116B70`. Favor readability and balance over mechanically enforcing every color.

## What changes with the article

Preserve the visual grammar, not the illustration template. Adjust the metaphor, subject, structure, and direction to the thesis.

- **Protocol evolution:** a single route develops into an organized network of capabilities.
- **Feedback loops:** a trajectory returns through a clear corrective cycle.
- **Shared infrastructure:** independent paths converge into a common, stable connection.
- **Event-driven systems:** a signal branches along purposeful routes instead of a generic web of nodes.

These are starting points, not mandatory symbols. Choose the smallest number of objects that makes the idea legible. Use a metaphor compatible with the article's actual claims.

## Composition and exports

- Default to a wide editorial composition around 2.35:1 only when no target ratio is specified.
- Keep the primary metaphor inside roughly the central 70–75% of the frame, with breathing room around it. Inspect actual target crops; a centered subject alone does not guarantee every crop works.
- Let the background and peripheral details absorb cropping. Prefer a separately composed variant over squeezing or stretching the artwork.
- Check small thumbnails for a recognizable silhouette and good contrast.
- Preserve the original generated image. Export a separate WebP, PNG, or JPEG appropriate for the destination.

## Generation prompt template

Adapt the bracketed fields to the actual article and destination:

> Create a refined, minimalist editorial illustration for a technical article about [topic]. The central insight is [thesis]. Express it through [specific visual metaphor and relationships], with [one dominant subject] and [direction or spatial hierarchy]. Use a warm ivory paper background, fine deep-navy linework, muted slate secondary details, and a small amount of teal emphasis. Flat geometric forms, elegant negative space, calm and precise editorial character. Wide [aspect ratio] composition, main elements safely inset for [destination or crop]. No text unless explicitly provided, no logos, no watermarks. Avoid glossy 3D objects, robots, glowing brains, circuitry wallpaper, gratuitous icons, and slide-like diagrams. Use the attached image as a style reference only, not a composition to reproduce.

## Reject and refine

Reject a candidate when it looks like a generic AI stock illustration, repeats the headline visually without conveying an idea, relies on dense labels, resembles a slide diagram, copies the reference metaphor despite a different topic, or loses its meaning in a thumbnail. Prefer fewer elements and clearer relationships over additional ornament. When precision matters, use an explanatory figure inside the article rather than forcing an entire architecture into the cover.
