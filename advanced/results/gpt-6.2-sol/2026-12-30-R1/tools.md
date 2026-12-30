## Installed pose reference links have no local target

- **I was trying to:** Confirm the exact retarget map schema and leg solver before choosing flags.
- **The tool gave me:** The README linked `docs/REFERENCE.md#the-map-rig-pose-map1`, while the installed package returned `No such file or directory` when I looked for that file.
- **What would have helped:** Ship the versioned reference beside the README or point installed links to the version tag.
- **Cost:** About one minute of lookup. I recovered the v1.7.0 reference from the package's public repository.

## Fixed viewport plus max-size refusal

- **I was trying to:** Render the second candidate over the baseline pixel grid.
- **The tool gave me:** `--viewport-from takes no --max`.
- **What would have helped:** Show the fixed-grid example next to the `--max` and `--viewport-from` flags in brief help, with no `--max` on the fixed-grid invocation.
- **Cost:** One refused invocation and a short retry; the next render reused the grid.

## Render total includes a held endpoint

- **I was trying to:** Align the rig render with a 224-frame source at 30 fps.
- **The tool gave me:** Retarget reported `224 frame(s), 7.467s`; render reported `225 frame(s), 7.467s`.
- **What would have helped:** Print the number of source samples and the inclusive endpoint separately where the retarget motion records an endpoint.
- **Cost:** A short check of the frame ledger and grader. The sample-aligned and full-render counts were both usable.
