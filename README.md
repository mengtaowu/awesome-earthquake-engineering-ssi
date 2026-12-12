<div align="center">

# Awesome Earthquake Engineering, Wave-Mechanics & Soil–Structure Interaction (SSI)

**工程地震、跨尺度波场模拟与土–结构相互作用（SSI）开源数据库与科研工具精选导航（中英双语）**

Curated by **[Dr. Mengtao Wu (`吴孟桃`)](https://mengtaowu.com)** · Sichuan University (`mtwu@scu.edu.cn`)  
**[Academic Homepage](https://mengtaowu.com)** · **[Interactive 9-in-1 Calculators](https://mengtaowu.com/resources.html)** · **[`seismic-design-spectra` (Python)](https://github.com/mengtaowu/seismic-design-spectra)**

</div>

<p align="center">
  <img src="./earthquake-ssi-roadmap-banner.png" alt="Physical roadmap from finite-fault rupture (Stage I) through complex topography/basin/liquefaction (Stage II) to urban, underground, periodic-pile & offshore wind-turbine SSI (Stage III)" width="98%" /><br/>
  <sub><b>Source-to-Structure Physical Chain:</b> <b>I.</b> Finite-fault rupture &amp; strong-motion databases &rarr; <b>II.</b> Canyon/basin wave scattering &amp; Biot liquefaction &rarr; <b>III.</b> Underground metro, periodic pile barriers, urban building clusters &amp; offshore monopile wind-turbine SSI.</sub>
</p>

---

## Quick Navigation | 目录导航

| Section | Focus Area |中文导览 |
| :--- | :--- | :--- |
| **[1. Strong-Motion & Waveform Centers](#1-strong-motion-databases--broadband-waveform-centers--强震动数据库与宽频地震波形中心)** | `PEER NGA-West2`, `K-NET / KiK-net`, `CESMD`, `ESM`, `EarthScope IRIS` | 强震动数据库与宽频地震波形中心 |
| **[2. Source Inversion & 3D Wavefield Solvers](#2-source-inversion--3d-wavefield-modeling-solvers--震源反演与三维地震波场模拟开源程序)** | `SPECFEM3D`, `CPS (FK)`, `gCAP3D`, `SW4`, `SeisSol`, `ObsPy & PyGMT` | 震源反演与三维地震波场模拟程序 |
| **[3. Site Response, SSI & Geotech Isolation](#3-site-response-ssi--geotechnical-seismic-isolation--场地地震反应土结构相互作用与岩土隔震)** | `OpenSees`, `DEEPSOIL`, `seismic-design-spectra`, `GSI Global`, `gmprocess`, `JDCUI` | 场地反应、土–结相互作用与岩土隔震 |
| **[4. Wind-Turbine Multi-Physics & SSI](#4-wind-turbine-multi-physics--offshoreonshore-ssi--风电结构多物理场仿真与标准基准风机)** | `OpenFAST`, `IEA / NREL 5–15 MW`, `QBlade`, `DNV-ST-0126 / IEC 61400` | 海陆风电多物理场仿真与基准风机 |
| **[5. Physics-Guided AI & Regional Resilience](#5-physics-guided-ai--regional-urban-hazard-platforms--物理引导人工智能与区域城市防灾平台)** | `NHERI SimCenter`, `DeepXDE / PhysicsNeMo`, `SeisBench`, `DesignSafe-CI` | 物理引导 AI 与城市群防灾韧性平台 |
| **[6. Manuals, DEM/Bathymetry & Zonation](#6-seismology-manuals-digital-elevationbathymetry--zonation--地震学开源手册高精度地形水深与抗震区划)** | `Seismo-Learn`, `GB 18306`, `OpenTopography / GEBCO`, `Global CMT`, `OpenQuake` | 地震学开源手册、地形水深与区划 |

---

## 1. Strong-Motion Databases & Broadband Waveform Centers | 强震动数据库与宽频地震波形中心

| Resource | Core Capabilities & Access |
| :--- | :--- |
| **[PEER NGA-West2 / NGA-Sub](https://ngawest2.berkeley.edu/)** | Shallow crustal & subduction-zone strong-motion flatfiles and target-spectrum record scaling (`太平洋地震工程研究中心浅源地壳与俯冲带强震记录库及目标谱选波`). |
| **[NIED K-NET & KiK-net](https://www.kyoshin.bosai.go.jp/)** | Surface (`K-NET`) and paired surface/borehole vertical-array (`KiK-net`) strong-motion records across Japan (`日本防灾科研所高密度地表与井下配对台阵强震数据库`). |
| **[CESMD](https://www.strongmotioncenter.org/)** | USGS & CGS free-field stations plus instrumented buildings, bridges, dams, and geotechnical arrays (`美国工程强震动数据中心，含自由场及结构/岩土台阵实测波形`). |
| **[ESM Database](https://esm-db.eu/)** | Pan-European & Mediterranean strong-motion waveforms and engineering intensity metadata (`欧洲–地中海强震动波形与工程强度指标平台`). |
| **[EarthScope (IRIS) Wilber 3](https://ds.iris.edu/wilber3/)** | Global broadband event waveform retrieval in `SAC` / `MiniSEED` formats (`全球宽频带地震事件波形在线检索与 SAC/MiniSEED 下载`). |

---

## 2. Source Inversion & 3D Wavefield Modeling Solvers | 震源反演与三维地震波场模拟开源程序

| Solver / Toolkit | Method & Primary Applications |
| :--- | :--- |
| **[SPECFEM3D Cartesian / Globe](https://specfem.org/)** | High-order spectral-element method (SEM) for 3D wave propagation in topography, basins, and fluid–solid media (`复杂三维地形、沉积盆地与流固耦合介质高阶谱元法并行求解器`). |
| **[CPS — Prof. R. B. Herrmann](https://www.eas.slu.edu/eqc/eqc_cps/CPS/index.html)** | Frequency–wavenumber (`FK`) synthetic seismograms, Rayleigh/Love dispersion, and crustal wave modeling (`圣路易斯大学 Herrmann 教授 FK 理论地震图与面波频散经典程序集`). |
| **[gCAP / gCAP3D & H–κ — Prof. Lupei Zhu](http://www.eas.slu.edu/People/LZhu/home.html)** | Generalized Cut-and-Paste moment-tensor inversion, FK Green's functions, and receiver-function $H\text{–}\kappa$ stacking (`朱露培教授广义截断粘贴法震源机制反演与 FK 格林函数程序包`). |
| **[SW4 (LLNL)](https://github.com/geodynamics/sw4)** | 4th-order summation-by-parts finite-difference 3D seismic wave solver with curvilinear topography (`劳伦斯利弗莫尔国家实验室四阶曲线网格三维有限差分波场程序`). |
| **[SeisSol](https://github.com/SeisSol/SeisSol)** | High-order ADER-DG solver on tetrahedral meshes for coupled dynamic fault rupture and 3D wave propagation (`基于非结构四面体网格的动态断层破裂与地震波传播间断伽辽金程序`). |
| **[ObsPy](https://docs.obspy.org/) & [PyGMT](https://www.pygmt.org/)** | Python ecosystem for broadband waveform processing, instrument deconvolution, and focal-sphere cartography (`Python 宽频地震信号处理与出版级震源机制制图标准库`). |

---

## 3. Site Response, SSI & Geotechnical Seismic Isolation | 场地地震反应、土–结构相互作用与岩土隔震

| Platform / Package | Physical Scope |
| :--- | :--- |
| **[OpenSees / OpenSeesPy](https://opensees.berkeley.edu/)** | Nonlinear SSI, liquefiable sand constitutive models (`PDMY02`, `PM4Sand`), underground metro stations, and structural fragility (`非线性土–结相互作用、砂土液化本构与地下/地上结构易损性有限元框架`). |
| **[DEEPSOIL (UIUC)](https://deepsoil.cee.illinois.edu/)** | 1D equivalent-linear and time-domain nonlinear pore-pressure effective-stress site response (`一维等效线性化与时域非线性孔压有效应力场地反应分析平台`). |
| **[`seismic-design-spectra`](https://github.com/mengtaowu/seismic-design-spectra)** | Pure-Python Nigam–Jennings spectra, GB 50011 / ASCE 7-22 / EC8 design spectra, 1D SH transfer matrix ($V_{S30}$ & GB class), Ricker $-2\rho c v$ boundary tractions & wind-turbine SSI (`工程抗震规范反应谱、一维场地传递矩阵与风电 SSI 模态内核`). |
| **[`pile-barrier-bragg-calculator`](https://github.com/mengtaowu/pile-barrier-bragg-calculator)** | Classical Bragg & 1D Kronig–Penney / Bloch–Floquet stopband and multi-row insertion-loss sizing tool for periodic wave barriers (`周期排桩/隔振沟屏障布拉格带隙与多排衰减初选速算脚本`). |
| **[GSI Global Network (`gsi-global.org`)](https://www.gsi-global.org/)** | Geotechnical Seismic Isolation (GSI) research network on rubber–soil mixtures (RSM) and foundation dissipation (`H.-H. Tsang 教授发起：国际岩土隔震与橡胶–砂混合料 RSM 减隔震网络`). |
| **[USGS `gmprocess`](https://github.com/usgs/gmprocess)** | Automated strong-motion waveform filtering, baseline correction, and intensity metrics (`USGS 强震记录自动化滤波、基线校正与强度指标计算库`). |
| **[JDCUI Suite (`jdcui.com`)](https://www.jdcui.com/)** | Ground-motion parameters (`GMP`), design spectra (`SPECTR`), record selection, and pulse synthesis (`工程抗震选波调幅、反应谱与近断层脉冲合成实用工具集`). |

---

## 4. Wind-Turbine Multi-Physics & Offshore/Onshore SSI | 风电结构多物理场仿真与标准基准风机

| Resource | Description |
| :--- | :--- |
| **[OpenFAST (NREL)](https://github.com/OpenFAST/openfast)** | Aero-hydro-servo-elastic coupled wind-turbine simulator including `SubDyn` and `Seismic` modules (`美国国家可再生能源实验室气动–水动–伺服–弹性全耦合风电开源仿真器`). |
| **[IEA / NREL 5-MW, 10-MW & 15-MW Turbines](https://github.com/IEAWindTask37/IEA-15-240-RWT)** | Official tapered steel tower, monopile, and rotor–nacelle assembly (RNA) structural definitions (`国际能源署与 NREL 标准 5MW / 10MW / 15MW 基准风机塔筒、单桩与机舱模型库`). |
| **[QBlade CE (TU Berlin)](https://qblade.org/)** | Aero-structural modal/time-domain FEM wind-turbine dynamics and offshore wave excitation (`柏林工业大学风力机气动–结构有限元模态与波浪激励平台`). |
| **[DNV-ST-0126 & IEC 61400](https://www.dnv.com/energy/standards-guidelines/)** | Design standards for wind-turbine support structures, soil–pile springs, and `1P / 3P` resonance avoidance (`风电支撑结构设计、桩–土相互作用及 1P/3P 共振避让国际规范`). |
| **[`wind-turbine-ssi-impedance`](https://github.com/mengtaowu/wind-turbine-ssi-impedance)** | Zero-dependency calculator for Gazetas (1991) dynamic foundation impedance, Arany (2017) monopile coupled stiffness, and public NREL 5-MW DNV `1P / 3P` SSI shift (`基于公开手册与规范的风电基础动力阻抗及单桩 SSI 自振频率折减速算工具`). |

---

## 5. Physics-Guided AI & Regional Urban Hazard Platforms | 物理引导人工智能与区域城市防灾平台

| Platform | Description |
| :--- | :--- |
| **[NHERI SimCenter (`EE-UQ` / `R2D`)](https://simcenter.designsafe-ci.org/)** | Regional seismic hazard, surrogate modeling, and city-scale building/lifeline resilience simulation (`区域地震危险性、代理模型与城市群建筑生命线韧性评估套件`). |
| **[DeepXDE](https://github.com/lululxvi/deepxde) & [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo)** | Physics-Informed Neural Networks (PINNs) and neural operators (`DeepONet`, `FNO`) for PDEs and wavefields (`物理信息神经网络与神经算子波场正反演开源框架`). |
| **[SeisBench](https://github.com/seisbench/seisbench)** | Deep-learning waveform datasets and pretrained phase-picking / early-warning models (`地震波形深度学习基准库与震相拾取/预警预训练模型集`). |
| **[DesignSafe-CI Data Depot](https://www.designsafe-ci.org/)** | Open experimental archive of geotechnical centrifuge liquefaction and large shake-table SSI tests (`岩土离心机液化试验与大型振动台土–结相互作用开放试验库`). |

---

## 6. Seismology Manuals, Digital Elevation/Bathymetry & Zonation | 地震学开源手册、高精度地形水深与抗震区划

| Resource | Description |
| :--- | :--- |
| **[Seismo-Learn & SeisMan Manuals](https://seismo-learn.org/)** | Open-source Chinese tutorials (`Seismology 101`, SAC Manual, `GMT` guides) by Prof. Dongdong Tian (`田冬冬教授主创地震“学”科研入门、SAC 手册与 GMT 绘图指南`). |
| **[China GB 18306 Zonation Lookup](https://www.gb18306.net/)** | Fifth-generation *Seismic Ground-Motion Parameter Zonation Map of China* PGA & $T_g$ coordinate query (`第五代〈中国地震动参数区划图〉峰值加速度与特征周期查询`). |
| **[OpenTopography](https://opentopography.org/) & [GEBCO Bathymetry](https://www.gebco.net/)** | High-resolution DEM and global seabed bathymetry for 3D canyon, basin, and offshore wind-farm meshing (`高精度数字高程 DEM 与全球海底水深数据库`). |
| **[Global CMT](https://www.globalcmt.org/) & [GEM OpenQuake](https://github.com/gem/oq-engine)** | Global centroid-moment-tensor catalog (1976–present) and open-source PSHA / seismic risk engine (`全球地震矩张量目录与开源概率地震危险性评估引擎`). |

---

## Contributing & License

Suggestions of peer-reviewed open-source packages or benchmark datasets in computational seismology, geotechnical earthquake engineering, and soil–structure interaction are welcome via Issues or Pull Requests. Released under [MIT / CC0-1.0](./LICENSE).
