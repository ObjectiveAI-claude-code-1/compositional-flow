# compositional-flow

Evaluates whether the visual structure of a cat photograph guides the viewer's eye toward the cat. This function measures compositional flow — the sense that an image has a current, and that current leads to the subject.

## Input

The function accepts a single input:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | image | Yes | The cat photograph to evaluate. |

## Output

A scalar score between **0** and **1**.

- **Scores near 1.0** indicate strong compositional flow — the viewer's eye arrives at the cat almost without effort, as though the visual architecture of the image was built to deliver them there.
- **Scores near 0.5** indicate moderate or mixed flow — some compositional elements guide the eye toward the cat, but others scatter or compete, leaving the path partial.
- **Scores near 0.0** indicate weak or absent flow — the eye wanders without direction, distracted by competing elements, confused by chaotic geometry, or simply left without a path to the subject.

## What It Evaluates

The function assesses three distinct qualities, each representing a different mechanism by which an image can guide the eye toward the cat.

### 1. Leading Lines and Geometric Direction

Identifies the dominant lines, edges, and structural shapes in the photograph — sidewalks, staircases, fences, shadows, diagonals, furniture edges, the seams where surfaces meet — and assesses whether they converge toward the cat or scatter away from it.

Lines that point toward the subject create vectors of attention that the eye follows naturally. A hallway narrowing toward a cat at the far end, a row of fence posts receding to a vanishing point where the cat sits, the diagonal of a staircase rail aiming at the subject — these geometries give the eye a map. What matters is not the boldness of the lines but their direction: do they end at the cat?

### 2. Light Placement and Tonal Guidance

Assesses whether the distribution of brightness and shadow creates a pull toward the cat. The human eye gravitates toward the lightest areas in any visual field, so when light gathers around the subject — a pool of sunlight, a soft glow against a darker surround, a tonal gradient that brightens toward the cat — it acts as a directional guide.

This quality evaluates light not for beauty or technical correctness, but as a steering force. A photograph where the cat sits in the brightest region of the frame has strong tonal guidance. A photograph where the brightest element is a window in the background and the cat sits in undifferentiated midtones has light leading away from the subject.

### 3. Natural Framing and Spatial Convergence

Assesses whether environmental elements — doorways, windows, archways, branches, furniture edges, or any frame-within-a-frame — enclose or border the cat in a way that narrows the viewer's attention inward.

Natural framing works by simplifying: it tells the eye where not to look so that it naturally arrives where it should. A cat glimpsed through an archway of overhanging branches, seen through a doorframe, or sitting in the opening of a cardboard box benefits from spatial convergence. This quality also considers broader spatial tightening — furniture angling inward, walls converging, objects parting to reveal the cat at the center — any arrangement where the visual space is organized around the subject as a focal point.

## Use Cases

- **Portfolio curation**: Surface the cat photographs where composition does the most work — the images where the viewer's eye lands on the cat without conscious effort.
- **Photo contests**: Distinguish images that merely contain a cat from images that present one, using compositional flow as one dimension of judging.
- **Social media and content ranking**: Identify the most visually compelling cat photographs — the ones likely to stop a scrolling thumb because the eye is caught and guided before the mind registers what it is seeing.
- **Photography education**: Provide structured feedback on how well a photograph's composition guides the viewer toward the subject, broken down by geometric, tonal, and spatial factors.
- **Automated image selection**: When choosing a single hero image from many cat photographs, prioritize the one with the strongest compositional pull toward the subject.

## Scoring Philosophy

A photograph can achieve strong compositional flow through any combination of the three qualities. A dramatic image might feature bold leading lines, a spotlight of natural light, and a doorframe all working in concert. A quieter image might rely on nothing more than a gentle gradient of light and a slight diagonal. Both can score well, because what matters is not the volume of the flow but its coherence — whether the image moves toward the cat.

The function recognizes that the best cat photographs are not accidents of proximity. They are acts of composition — whether deliberate or serendipitous — in which the visual world conspires to present the cat as a destination.