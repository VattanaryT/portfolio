# Vattanary Tevy: Robotics Portfolio

Source for **[vattanaryt.github.io/portfolio](https://vattanaryt.github.io/portfolio/)**.

Robot Learning Researcher at UW's WEIRD Lab (PI: Abhishek Gupta), Jan 2026 – present.

Contact: [vtevy@uw.edu](mailto:vtevy@uw.edu) ·
[LinkedIn](https://www.linkedin.com/in/vattanary-tevy) ·
[Resume, robot learning (PDF)](resume/Vattanary_Tevy_Resume_Robotics.pdf) ·
[Resume, deployment (PDF)](resume/Vattanary_Tevy_Resume_Deployment.pdf)

## Selected work

| Project | What it is |
| --- | --- |
| **Force-aware diffusion policy for contact-rich manipulation**<br><sub>WEIRD Lab, UW · Jan 2026 – present</sub> | Imitation learning on a UR5e, with composite layup as one testbed. Zero-shot sim coverage about 91% vs. about 66% on 12 held-out molds. Preliminary hardware transfer (n=3). |
| **Production robotic perception failure analysis**<br><sub>Amazon Robotics · Sep – Dec 2025</sub> | High-level description of confidential stereo-camera perception failure analysis. |
| **Prototype PV-cell characterization subsystems**<br><sub>PowerLight Technologies · Jun – Sep 2025</sub> | Basic prototypes of an automated PV-cell test machine: cameras, InGaAs spectrometer, DAQ, PyQt GUI. |
| **Self-driving thin-film deposition lab**<br><sub>UW Sun Lab · 2024 – 2025</sub> | ML pipelines and RGB concentration monitoring. Amazon Robotics Research Fellowship awarded for this work. |

Earlier work is listed on the homepage and documented in [`projects/`](projects/).

## Publication

Kshitiz, Z. Hu, R. Wu, Y. Li, Y. Zhang, **V. Tevy**, et al.
"Building Exploratory Robot VLAs via Adversarial Mid-Training."
Accepted at ICLR 2027.

JASA 2025 and SPIE Photonics West 2025 are listed on the site as conference presentations.

---

## Working on this repo

Static site, no build step. Open `index.html` or serve the directory.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory .
```

`--directory` keeps the server pinned to this repo no matter where it is launched
from, and `--bind 127.0.0.1` keeps it off the local network.

### Layout

- `index.html` : the whole homepage. Hero, selected work, publications, earlier work.
- `projects/*.html` : one technical write-up per project, linked from the homepage.
- `resume/` : current robot-learning and deployment resume PDFs.
- `assets/css/style.css` : single stylesheet. The Google Fonts `@import` must stay on
  line 1, because CSS ignores an `@import` that appears after any rule.
- `assets/js/main.js` : smooth scroll, and pausing off-screen decorative video.

### Cache busting

The stylesheet and resume links carry a `?v=<timestamp>` query string. **Bump it
whenever `style.css` or a resume PDF changes**, otherwise returning visitors get
a stale cached copy from GitHub Pages:

```sh
V=$(date +%Y%m%d%H%M)
sed -i "s|style\.css?v=[0-9]*|style.css?v=$V|g" index.html projects/*.html
sed -i "s|Vattanary_Tevy_Resume[^\"?]*\.pdf?v=[0-9]*|Vattanary_Tevy_Resume_Robotics.pdf?v=$V|g" index.html projects/*.html
```

### Deploying

GitHub Pages serves from `main`. Merging to `main` and pushing publishes the site.

## License

MIT
