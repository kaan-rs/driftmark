# Trail notes

Compare [before](before/index.html) and [after](after/index.html) as two versions of the same page. Read the files directly. The image paths are identifiers, so no image requests are needed.

| Observation | Before | After |
| --- | --- | --- |
| Title | Trail notes | Trail notes |
| Description | Two short walks along the coast. | Coastal walks and tide times. |
| Heading sequence | H1, H2, H2 | H2, H1, H3 |
| Position of the only H1 | First | Second |
| South bay | H2 | H3 |
| /ridge.webp | A pine on the ridge | Pine tree |
| /bay.webp | Explicit empty alt | Missing alt attribute |

The unchanged title is a negative control. Comparing heading counts alone would miss the H1 moving. Keep an explicit empty alternative distinct from an absent attribute. Changed copy can be intentional. Report evidence before assigning severity.
