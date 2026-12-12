# Awesome Earthquake Engineering, Wave-Mechanics & Soil–Structure Interaction (SSI)

**工程地震、多尺度波场模拟与土–结构相互作用（SSI）开源数据库与科研工具精选导航（中英双语）**

Curated by **[Dr. Mengtao Wu (`吴孟桃`)](https://mengtaowu.com)**, Associate Research Fellow at the Department of Civil Engineering and MOE Key Laboratory of Deep Earth Science and Engineering, Sichuan University (`mtwu@scu.edu.cn`).

> Interactive browser-based calculators (Nigam–Jennings response spectra, GB 50011 / ASCE 7-22 / Eurocode 8 design spectra, 1D SH-wave site transfer matrix, Ricker boundary traction, focal-mechanism beachballs & wind-turbine SSI Campbell check): **[https://mengtaowu.com/resources.html](https://mengtaowu.com/resources.html)**

---

## Contents | 目录

1. [Strong-Motion Databases & Broadband Waveform Centers | 强震动数据库与宽频地震波形中心](#1-strong-motion-databases--broadband-waveform-centers--强震动数据库与宽频地震波形中心)
2. [Source Inversion & 3D Wavefield Modeling Solvers | 震源反演与三维地震波场模拟开源程序](#2-source-inversion--3d-wavefield-modeling-solvers--震源反演与三维地震波场模拟开源程序)
3. [Site Response, SSI & Geotechnical Seismic Isolation | 场地地震反应、土–结构相互作用与岩土隔震](#3-site-response-ssi--geotechnical-seismic-isolation--场地地震反应土结构相互作用与岩土隔震)
4. [Wind-Turbine Multi-Physics & Offshore/Onshore SSI | 风电结构多物理场仿真与标准基准风机](#4-wind-turbine-multi-physics--offshoreonshore-ssi--风电结构多物理场仿真与标准基准风机)
5. [Physics-Guided AI & Regional Urban Hazard Platforms | 物理引导人工智能与区域城市防灾平台](#5-physics-guided-ai--regional-urban-hazard-platforms--物理引导人工智能与区域城市防灾平台)
6. [Seismology Manuals, Digital Elevation/Bathymetry & Zonation | 地震学开源手册、高精度地形水深与抗震区划](#6-seismology-manuals-digital-elevationbathymetry--zonation--地震学开源手册高精度地形水深与抗震区划)

---

## 1. Strong-Motion Databases & Broadband Waveform Centers | 强震动数据库与宽频地震波形中心

- **[PEER NGA-West2 / NGA-Sub](https://ngawest2.berkeley.edu/)** — Shallow crustal & subduction-zone strong-motion flatfiles and target-spectrum record selection (`太平洋地震工程研究中心浅源地壳与俯冲带强震动记录数据库及目标谱选波平台`).
- **[NIED K-NET & KiK-net (Japan)](https://www.kyoshin.bosai.go.jp/)** — High-density surface (`K-NET`) and borehole surface/downhole paired vertical-array (`KiK-net`) strong-motion networks across Japan (`日本防灾科研所高密度地表与井下配对台阵强震动观测数据库`).
- **[CESMD Center for Engineering Strong Motion Data](https://www.strongmotioncenter.org/)** — USGS & CGS free-field stations plus instrumented buildings, bridges, dams, and geotechnical arrays (`美国工程强震动数据中心，含自由场及建筑、桥梁、岩土台阵实测波形`).
- **[ESM Engineering Strong-Motion Database](https://esm-db.eu/)** — Pan-European & Mediterranean strong-motion waveforms and engineering ground-motion intensity parameters (`欧洲–地中海强震动数据库与工程强度指标平台`).
- **[EarthScope (IRIS) Wilber 3](https://ds.iris.edu/wilber3/)** — Global broadband teleseismic and regional event waveform retrieval in SAC / MiniSEED formats (`全球宽频带地震事件台站波形在线检索与 SAC/MiniSEED 下载`).

---

## 2. Source Inversion & 3D Wavefield Modeling Solvers | 震源反演与三维地震波场模拟开源程序

- **[SPECFEM3D Cartesian / Globe](https://specfem.org/)** — Flagship high-order spectral-element method (SEM) solver for 3D seismic wave propagation in complex topography, sedimentary basins, and fluid–solid media (`复杂三维地形、沉积盆地与流固耦合介质高阶谱元法大规模并行波场求解器`).
- **[Computer Programs in Seismology (CPS) — Prof. R. B. Herrmann (SLU)](https://www.eas.slu.edu/eqc/eqc_cps/CPS/index.html)** — Classic frequency–wavenumber (FK) synthetic seismograms, Rayleigh/Love surface-wave dispersion, and crustal wave propagation (`圣路易斯大学 Herrmann 教授 FK 理论地震图、瑞雷/勒夫面波频散与地壳波传播经典程序集`).
- **[gCAP / gCAP3D & H–κ — Prof. Lupei Zhu (SLU)](http://www.eas.slu.edu/People/LZhu/home.html)** — Generalized Cut-and-Paste (`gCAP`/`gCAP3D`) waveform moment-tensor inversion, FK Green's function code, teleseismic receiver-function $H\text{–}\kappa$ stacking, and `pssac` plotting (`朱露培教授开发：广义截断粘贴法震源机制反演、FK 格林函数与接收函数叠加程序包`).
- **[SW4 (Seismic Waves, 4th Order) — LLNL](https://github.com/geodynamics/sw4)** — Summation-by-parts 4th-order finite-difference 3D seismic wavefield code supporting curvilinear topography and attenuation (`劳伦斯利弗莫尔国家实验室四阶曲线网格三维有限差分地震波模拟程序`).
- **[SeisSol](https://github.com/SeisSol/SeisSol)** — High-order ADER-DG solver on tetrahedral meshes for dynamic fault rupture and seismic wave propagation (`基于非结构四面体网格的动态断层破裂与三维地震波传播高阶间断伽辽金开源程序`).
- **[ObsPy](https://docs.obspy.org/) & [PyGMT](https://www.pygmt.org/)** — Standard Python ecosystem for broadband seismological signal processing, instrument response deconvolution, and publication-grade focal-mechanism cartography (`Python 宽频地震信号处理与出版级地球物理制图标准库`).

---

## 3. Site Response, SSI & Geotechnical Seismic Isolation | 场地地震反应、土–结构相互作用与岩土隔震

- **[OpenSees / OpenSeesPy](https://opensees.berkeley.edu/)** — UC Berkeley finite-element framework for nonlinear soil–structure interaction (SSI), liquefiable sand plasticity (`PDMY02` / `PM4Sand`), underground tunnels/stations, and structural fragility (`加州大学伯克利分校非线性土–结构相互作用、砂土液化本构与地下/地上结构易损性开源有限元框架`).
- **[DEEPSOIL (UIUC)](https://deepsoil.cee.illinois.edu/)** — 1D frequency-domain equivalent-linear and time-domain nonlinear pore-water pressure effective-stress site response platform (`伊利诺伊大学香槟分校一维等效线性化与时域非线性有效应力场地地震反应分析平台`).
- **[`seismic-design-spectra` (Sichuan Univ.)](https://github.com/mengtaowu/seismic-design-spectra)** — Pure-Python exact Nigam–Jennings response spectra, GB 50011 / ASCE 7-22 / Eurocode 8 design spectra, 1D viscoelastic SH-wave transfer matrix ($V_{S30}$ & GB site class), Ricker $-2\rho c v$ boundary tractions, and wind-turbine SSI modal solver (`零依赖工程抗震规范反应谱、一维层状场地传递矩阵与风电 SSI 模态开源内核`).
- **[GSI Global Network — Prof. H.-H. Tsang (`gsi-global.org`)](https://www.gsi-global.org/)** — International Geotechnical Seismic Isolation (GSI) research network covering rubber–soil mixtures (RSM), foundation rocking/sliding dissipation, and low-cost resilient isolation (`H.-H. Tsang 教授发起：国际岩土隔震专题网络，涵盖橡胶–砂混合料 RSM 与韧性基础减隔震`).
- **[USGS Ground-Motion Processing (`gmprocess`)](https://github.com/usgs/gmprocess)** — Automated strong-motion waveform baseline correction, filtering, and intensity measure computation (`美国地质调查局强震记录自动化滤波、基线校正与强度指标计算库`).
- **[JDCUI Earthquake Engineering Suite (`jdcui.com`)](https://www.jdcui.com/)** — Practical earthquake engineering tools for ground-motion parameters (`GMP`), design spectra (`SPECTR` / `GB-SPECT`), record scaling, and near-fault pulse synthesis (`工程抗震选波调幅、反应谱与近断层脉冲合成实用工具集`).

---

## 4. Wind-Turbine Multi-Physics & Offshore/Onshore SSI | 风电结构多物理场仿真与标准基准风机

- **[OpenFAST (NREL)](https://github.com/OpenFAST/openfast)** — NREL flagship open-source aero-hydro-servo-elastic coupled wind-turbine simulator including `SubDyn` and `Seismic` base-excitation modules (`美国国家可再生能源实验室气动–水动–伺服–弹性全耦合风电开源仿真器`).
- **[IEA Wind & NREL 5-MW / 10-MW / 15-MW Reference Turbines](https://github.com/IEAWindTask37/IEA-15-240-RWT)** — Official structural, tapered steel tower, monopile, and rotor–nacelle assembly (RNA) benchmark definitions (`国际能源署与 NREL 发布的 5MW / 10MW / 15MW 标准基准风机塔筒、单桩与机舱开源模型库`).
- **[QBlade CE (TU Berlin)](https://qblade.org/)** — Aero-structural modal/time-domain FEM wind-turbine dynamics and offshore wave-excitation platform (`柏林工业大学风力机气动–结构有限元模态与海上波浪激励开源平台`).
- **[DNV-ST-0126 & IEC 61400 Design Standards](https://www.dnv.com/energy/standards-guidelines/)** — Authoritative design standards for onshore/offshore wind-turbine support structures, monopile soil–pile springs, and `1P / 3P` resonance exclusion (`风电机组支撑结构设计、单桩桩–土相互作用及 1P/3P 共振避让国际规范指南`).

---

## 5. Physics-Guided AI & Regional Urban Hazard Platforms | 物理引导人工智能与区域城市防灾平台

- **[NHERI SimCenter (`EE-UQ` / `R2D` / `quoFEM`)](https://simcenter.designsafe-ci.org/)** — NSF NHERI open-source regional earthquake hazard, surrogate modeling, city-scale building/lifeline fragility, and resilience workflow (`美国自然灾害工程研究基础设施中心区域地震危险性、代理模型与城市群韧性评估开源套件`).
- **[DeepXDE](https://github.com/lululxvi/deepxde) & [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo)** — Mainstream frameworks for Physics-Informed Neural Networks (PINNs) and neural operators (`DeepONet` / `FNO`) in wavefield forward/inverse modeling (`面向偏微分方程与波场正反演的物理信息神经网络与神经算子开源框架`).
- **[SeisBench](https://github.com/seisbench/seisbench)** — Deep-learning benchmark datasets and pretrained models (`PhaseNet`, `EQTransformer`) for seismic phase picking, denoising, and earthquake early warning (`地震波形深度学习基准库与震相拾取/地震预警预训练模型集`).
- **[DesignSafe-CI Geotechnical & Shake-Table Data Depot](https://www.designsafe-ci.org/)** — Open experimental repository for geotechnical centrifuge liquefaction tests, large-scale shake-table SSI experiments, and post-earthquake reconnaissance (`岩土离心机液化试验、大型振动台土–结构相互作用试验与震害科考开放数据仓库`).

---

## 6. Seismology Manuals, Digital Elevation/Bathymetry & Zonation | 地震学开源手册、高精度地形水深与抗震区划

- **[Seismo-Learn & SeisMan Manuals — Prof. Dongdong Tian](https://seismo-learn.org/)** — Open-source Chinese seismology tutorials (`Seismology 101`, SAC Reference Manual, `HinetPy`, and `GMT` cartography guides) (`田冬冬教授主创地震“学”开源社区：科研入门、SAC 中文手册与 GMT 绘图指南`).
- **[China GB 18306 Ground-Motion Parameter Zonation Query](https://www.gb18306.net/)** — Fifth-generation *Seismic Ground-Motion Parameter Zonation Map of China* (`GB 18306`) coordinate lookup for PGA and characteristic period $T_g$ (`第五代〈中国地震动参数区划图〉峰值加速度与特征周期经纬度查询`).
- **[OpenTopography](https://opentopography.org/) & [GEBCO Global Bathymetry](https://www.gebco.net/)** — High-resolution DEM (`SRTM` / `Copernicus 30 m`) and global seabed bathymetry essential for 3D alpine canyon, sedimentary basin, and offshore wind-farm mesh generation (`高精度数字高程 DEM 与全球海底水深数据库，三维峡谷盆地及海上风电场建模必备`).
- **[Global CMT Catalog](https://www.globalcmt.org/) & [GEM OpenQuake Engine](https://github.com/gem/oq-engine)** — Global centroid-moment-tensor solutions since 1976 and open-source probabilistic seismic hazard and risk engine (`1976 年至今全球地震矩张量权威目录与开源概率地震危险性评估引擎`).

---

## Contributing & License

Contributions or suggestions of peer-reviewed open-source packages in computational seismology, earthquake engineering, and soil–structure interaction are welcome via Issues or Pull Requests. Released under [CC0-1.0 / MIT](./LICENSE).
