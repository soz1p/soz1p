<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" alt="Jeon Sojin, Graphics Engineer. From data to simulation, from simulation to visualization." width="100%"></picture></a>

<p align="center">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-portfolio-en-dark.svg"><img src="assets/btn-portfolio-en-light.svg" alt="Portfolio (English)" width="auto" height="42"></picture></a>
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=ko"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-portfolio-ko-dark.svg"><img src="assets/btn-portfolio-ko-light.svg" alt="포트폴리오 (한국어)" width="auto" height="42"></picture></a>
<a href="https://soz1p.github.io/jeon-sojin-portfolio/files/jeon-sojin-cv-en.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-cv-en-dark.svg"><img src="assets/btn-cv-en-light.svg" alt="CV (English, PDF)" width="auto" height="42"></picture></a>
<a href="https://soz1p.github.io/jeon-sojin-portfolio/files/jeon-sojin-cv.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-cv-ko-dark.svg"><img src="assets/btn-cv-ko-light.svg" alt="이력서 (한국어, PDF)" width="auto" height="42"></picture></a>
<a href="mailto:jeonsoz1p@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img src="assets/btn-email-light.svg" alt="Email jeonsoz1p@gmail.com" width="auto" height="42"></picture></a>
</p>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/title-about-dark.svg"><img src="assets/title-about-light.svg" alt="About" width="100%"></picture>

Software engineer working in **C/C++ and CUDA**, with an M.S. in Computer Engineering from Hansung University (Aug 2026). I process 3D medical image volumes such as CT: voxel resampling and interpolation, volume rendering and GPU parallel algorithms. In my thesis I restructured a GPU solver to correct only the blocks a deformation reaches, making each PBD correction iteration up to **10.77×** faster than full-domain correction, and I report where that gain shrinks as well.

C++와 CUDA로 CT 같은 3차원 의료영상 볼륨을 처리해 온 개발자입니다. 복셀 리샘플링과 보간, 볼륨 렌더링, GPU 병렬 알고리즘을 구현하고, Qt 실험 도구로 처리 시간과 결과를 함께 검증했습니다.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/soz1p/soz1p/main/assets/contribution-cloth-dark.svg?v=b6cd10ce47c2"><img src="https://raw.githubusercontent.com/soz1p/soz1p/main/assets/contribution-cloth-light.svg?v=411e2e7c2b8c" alt="Recent GitHub activity drawn as a pinned cloth; busier days hang heavier weights and darker colours." width="100%"></picture>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/title-projects-dark.svg"><img src="assets/title-projects-light.svg" alt="Selected projects" width="100%"></picture>

<table>
<tr>
<td colspan="2" valign="top">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-vdr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-vdr-dark.svg"><img src="assets/card-vdr-light.svg" alt="VDR: Hybrid HP-ChainMail + PBD deformation of CT volumes" width="100%"></picture></a>
<p><sub>Coloured cells are the blocks actually corrected, out of 2,560 (15 / 86 / 476). Per PBD correction iteration: 10.77× / 7.96× / 2.54× faster (small / medium / large deformation) than full-domain correction under the same warm start. The large case did not converge within the iteration cap.</sub></p>
<p><a href="https://github.com/soz1p/VDR-Showcase">Research overview ↗</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-vdr">Project page ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-sandbox"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-sandbox-dark.svg"><img src="assets/card-sandbox-light.svg" alt="CUDA-PBD-Sandbox: active-block correction as public code" width="100%"></picture></a>
<p><sub>Mean step 1.223 → 0.565 ms (2.16×) on a 96×96 cloth with 28.7% of blocks active, RTX 3090.</sub></p>
<p><a href="https://github.com/soz1p/CUDA-PBD-Sandbox">Source code ↗</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-sandbox">Project page ↗</a></p>
</td>
<td width="50%" valign="top">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-stc"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-stc-dark.svg"><img src="assets/card-stc-light.svg" alt="STC: Skin Tension Constraint for PBD" width="100%"></picture></a>
<p><sub>3.23–7.66% extra parallel resampling time for a new surface-tension response, across three CT resolutions.</sub></p>
<p><a href="https://github.com/soz1p/STC-Showcase">Research overview ↗</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-stc">Project page ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-ndr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-ndr-dark.svg"><img src="assets/card-ndr-light.svg" alt="NeuralDynaRender: NeRF volumes with PBD and CUDA resampling" width="100%"></picture></a>
<p><sub>256³ RGBA NeRF volume deformed on a 64³ PBD grid with float4 parallel resampling.</sub></p>
<p><a href="https://github.com/soz1p/NeuralDynaRender-Showcase">Research overview ↗</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-ndr">Project page ↗</a></p>
</td>
<td width="50%" valign="top">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-qtgtcg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-qtgtcg-dark.svg"><img src="assets/card-qtgtcg-light.svg" alt="QtGTCG: four-view geometry viewer" width="100%"></picture></a>
<p><sub>Top, front, side and perspective views of the same scene, built while studying GTCG.</sub></p>
<p><a href="https://github.com/soz1p/QtGTCG-Showcase">Source code ↗</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-qtgtcg">Project page ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-eos"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-eos-dark.svg"><img src="assets/card-eos-light.svg" alt="Edge of Survival: multiplayer survival simulation" width="100%"></picture></a>
<p><sub>Photon networking, island scenario events, survival UI.</sub></p>
<p><a href="https://github.com/soz1p/Edge-of-Survival-Showcase">Source code ↗</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-eos">Project page ↗</a></p>
</td>
<td width="50%" valign="top">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-fire"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-fire-dark.svg"><img src="assets/card-fire-light.svg" alt="Fire Evacuation: 3D evacuation training" width="100%"></picture></a>
<p><sub>Outdoor terrain, fire spread, emergency call point and player state.</sub></p>
<p><a href="https://github.com/soz1p/Fire-Evacuation-Showcase">Source code ↗</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en#p-fire">Project page ↗</a></p>
</td>
</tr>
</table>

<sub>Research overviews share published results and individual contributions; laboratory source code and original research data stay private. Application repositories contain selected implementation code.</sub>

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/title-pipeline-dark.svg"><img src="assets/title-pipeline-light.svg" alt="From data to visualization" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg"><img src="assets/pipeline-light.svg" alt="Research stack: 3D data (CT, NeRF) → physics (PBD, HP-ChainMail, STC) → GPU (CUDA, resampling) → graphics (volume rendering, OpenGL) → application (Qt)" width="100%"></picture>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/title-toolkit-dark.svg"><img src="assets/title-toolkit-light.svg" alt="Toolkit" width="100%"></picture>

<p>
<img alt="C/C++" src="https://img.shields.io/badge/C%2FC%2B%2B-15181b?style=flat-square&logo=cplusplus&logoColor=white">
<img alt="CUDA" src="https://img.shields.io/badge/CUDA-15181b?style=flat-square&logo=nvidia&logoColor=76B900">
<img alt="OpenGL" src="https://img.shields.io/badge/OpenGL-15181b?style=flat-square&logo=opengl&logoColor=white">
<img alt="GLSL" src="https://img.shields.io/badge/GLSL-15181b?style=flat-square">
<img alt="Qt" src="https://img.shields.io/badge/Qt%206-15181b?style=flat-square&logo=qt&logoColor=41CD52">
<img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-15181b?style=flat-square&logo=opencv&logoColor=white">
<img alt="MATLAB" src="https://img.shields.io/badge/MATLAB-15181b?style=flat-square">
<img alt="Python" src="https://img.shields.io/badge/Python-15181b?style=flat-square&logo=python&logoColor=white">
<img alt="C#" src="https://img.shields.io/badge/C%23-15181b?style=flat-square&logo=dotnet&logoColor=white">
<img alt="Unity" src="https://img.shields.io/badge/Unity-15181b?style=flat-square&logo=unity&logoColor=white">
<img alt="CMake" src="https://img.shields.io/badge/CMake-15181b?style=flat-square&logo=cmake&logoColor=white">
<img alt="Git" src="https://img.shields.io/badge/Git-15181b?style=flat-square&logo=git&logoColor=F05032">
</p>

| Area | Experience |
| :--- | :--- |
| **Physics simulation** | PBD · HP-ChainMail · STC · distance / volume / dihedral constraints · active-block correction |
| **GPU computing** | CUDA kernels · parallel constraint projection · 3D textures · float4 RGBA sampling · parallel resampling |
| **3D graphics** | Volume rendering · ray casting · GLSL · geometry and camera transforms · multiview rendering |
| **Medical image data** | CT voxel volumes · HU transfer functions · skin boundary detection · trilinear resampling |
| **Other 3D data** | NeRF RGBA volumes · physics-grid integration |
| **Applications** | Qt architecture and modularization · GLFW / ImGui · Unity / C# |

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/title-pubs-dark.svg"><img src="assets/title-pubs-light.svg" alt="Research and publications" width="100%"></picture>

| Year | Publication |
| :---: | :--- |
| **2026** | **Master's thesis** — Hybrid framework for CT-based deformation simulation: HP-ChainMail and PBD active-block restricted correction · [Hansung University repository](https://dspace.hansung.ac.kr/handle/2024.oak/10820) |
| **2026** | **Conference poster, co-author** — PBD-based directional incision response using anisotropic skin tension constraints (ASTC) · Korea Computer Graphics Society |
| **2025** | **Journal article, first author** — STC: A Skin Tension Constraint Model for Position-Based Dynamics · KCGS 31(4), 21–31 · [KCI](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003238324) |
| **2024** | **Journal article, co-author** — Real-Time 3D Volume Deformation and Visualization by Integrating NeRF, PBD, and Parallel Resampling · KCGS 30(3), 189–198 · [KCI](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART003103457) |

<br>

<p align="center">
<a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=en">Interactive portfolio</a> &nbsp;·&nbsp; <a href="https://soz1p.github.io/jeon-sojin-portfolio/?lang=ko">한국어 포트폴리오</a> &nbsp;·&nbsp; <a href="mailto:jeonsoz1p@gmail.com">jeonsoz1p@gmail.com</a><br>
<sub>Profile writing and design assisted by Claude and ChatGPT.</sub>
</p>
