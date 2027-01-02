# Vattanary Tevy, Robotics Portfolio

Source for [vattanaryt.github.io/portfolio](https://vattanaryt.github.io/portfolio/).

Robot-learning engineer (MS ME, UW). Teaching robots to handle contact-rich tasks and taking them from simulation onto real hardware.

Contact: [vtevy@uw.edu](mailto:vtevy@uw.edu), [LinkedIn](https://www.linkedin.com/in/vattanary-tevy), [GitHub](https://github.com/VattanaryT), [Resume (PDF)](resume/Vattanary_Tevy_Resume_Robotics.pdf), [Deployment resume (PDF)](resume/Vattanary_Tevy_Resume_Deployment.pdf)

## Experience

| Role | Work |
| --- | --- |
| WEIRD Lab, Robot Learning Researcher, Jan 2026 to Present | Surface-frame diffusion policy on a UR5e. 90.7% versus 65.5% coverage on 12 held-out sim molds. |
| Amazon Robotics, Robotics Data Scientist Intern, Sep 2025 to Dec 2025 | Root-caused month-long stereo-camera perception failures in under two weeks. |
| UW Sun Lab, ML Engineer and Researcher, 2024 to 2025 | Automated pipelines and an RGB concentration monitor for a self-driving thin-film lab. |
| PowerLight Technologies, Mechanical Engineering Intern, Jun 2025 to Sep 2025 | Basic prototypes of a PV-cell test rig. |

## Publication

Kshitiz, Z. Hu, R. Wu, Y. Li, Y. Zhang, V. Tevy, K. Tayal, S. Yin, A. Onol, K. Arora, D. Shah, A. Gupta, Z. Erickson, A. Kumar. "Building Exploratory Robot VLAs via Adversarial Mid-Training." Accepted at ICLR 2027.

JASA 2025 and SPIE Photonics West 2025 are listed on the site as conference presentations.

## Working on this repo

Static site, no build step. Open `index.html` or serve the directory.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory .
```

GitHub Pages serves from `main`.
