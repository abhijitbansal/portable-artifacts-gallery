# portable-artifacts gallery

Real outputs of [portable-artifacts](https://github.com/abhijitbansal/portable-artifacts): MP4 films, explainer pages,
diagrams, dashboards, 3D scenes and web product demos, each next to the JSON spec that made it.

**[Browse the gallery](https://abhijitbansal.github.io/portable-artifacts/gallery.html)**

This repository holds only the files, so that the main repository stays small enough for the Claude plugin directory. To make your own,
install from [the main repository](https://github.com/abhijitbansal/portable-artifacts#install). Issues and pull requests
belong there too.

## Layout

One folder per output. `https://abhijitbansal.github.io/portable-artifacts-gallery/<folder>/` serves it.

| Folders | Made by |
|---|---|
| `showreel/`, `looks/`, `motion-how-it-works/` | make-motion (`film.json`, `video.mp4`) |
| `demo-*/` | make-demo (`demo.json`, film and guide) |
| `explainer-*/`, `how-it-works/`, `features-explainer/`, `plan-page/` | make-explainer (`explainer.json`, `index.html`) |
| `cloud-architecture/`, `delivery-diagram/`, `incident-flow/`, `oauth-sequence/`, `pipeline-diagram/` | make-diagram (`diagram.json`, `index.html`) |
| `growth-overview/`, `product-performance/`, `support-ops/`, `traffic-deep-dive/` | make-dashboard (`dashboard.json`, `index.html`, `source.zip` with the sample data) |
| `scene-*/` | make-scene (`scene.json`, `index.html`) |

The numbers in the dashboards are made-up sample data.

## Changing a file

The main repository's tests read this one: they check that every gallery link resolves, that film specs match the
make-motion examples and that each `source.zip` is current. Push here first, then run
`python3 -m pytest tests/pytest` in a clone of the main repository that sits beside this one. The ZIPs come from
`scripts/build_dashboard_gallery.py` in the main repository.

`main` is served by GitHub Pages as it is. Keep `.nojekyll`: without it the linked `README.md` specs stop being served.

## Licence

MIT, see [LICENSE](LICENSE). Product names and logos in the demos and diagrams belong to their owners.
