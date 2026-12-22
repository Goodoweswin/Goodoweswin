# Titan — From Experimental Data to Traceable Scientific Results

**Jie Dai | Scientific software product case study**

**Status:** Stable release v0.6.1 · December 17, 2026  
**Platforms:** macOS 14+ (Apple Silicon) · Windows 10/11 (x64)  
**Product:** Local desktop workspace for experimental research  
**Links:** [Website](https://www.titanlab.work/) · [GitHub repository](https://github.com/Goodoweswin/Titan) · [v0.6.1 release](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.1)

![Titan Western blot workspace, synthetic demonstration data](https://raw.githubusercontent.com/Goodoweswin/Titan/main/assets/screenshots/wb-0.6.1.jpg)

*Titan 0.6.1 product preview. The displayed synthetic lanes are for demonstration, not biological results.*

## 1. Context and problem

In wet-lab research, image measurements, sample identities, statistical tests, figure preparation, and source files are often managed in separate tools. A researcher has to preserve the connection between an image, its measurements, the experimental design, and the final figure. Mistakes in lane matching, background correction, missing values, replicate definitions, or manual data transfers can undermine the interpretation of an experiment.

My training in clinical medicine and experimental research informs my work on Titan. The project translates these practical scientific constraints into a desktop product: make routine tasks easier to complete without hiding scientific decisions from the researcher.

## 2. Product design

The core workflow connects five steps:

**Source data → human-reviewed measurement → sample-aware analysis → scientific figures → saved evidence**

| Module | Released capabilities | Why it matters |
| --- | --- | --- |
| Western blot | Assisted lane preview and peak suggestion; local background correction; manually reviewed regions; target/reference normalization; continuous-source band figure assembly. | Reduces opportunities for sample misalignment and helps preserve the connection between measurement and image. |
| Immunofluorescence | ND2, TIFF and OME-TIFF; channel and plane selection; 2D ROI/intensity measurement; background correction; figure templates with crop and channel provenance. | Separates raw-pixel quantification from image display and figure preparation. |
| Statistics and plotting | Excel/CSV/TSV or pasted tables; Welch and paired t-tests, one-way ANOVA and Welch ANOVA; multiple-comparison options; plot configuration and figure snapshots. | Makes sample identity, missingness, test choice and figure state more explicit. |
| Project management | Local projects, linked WB/IF results, versioned data/figure snapshots, project packages and exports. | Connects downstream outputs to their originating analysis and helps users revisit previous work. |
| Scientific figures | Figure assembly and scientific illustration workspace; export options vary by module. | Supports research communication alongside quantitative analysis. |

Core local analysis and project saving are free and do not require sign-in. AI agents and associated AI data-organization functions are marked as pending release; the stable version does not execute them.

## 3. Case study: a safety-oriented Western blot workflow

**Problem:** When target and reference images are quantified separately, a missing or incorrectly detected band can shift lane identity and lead to invalid normalization. Fully automatic output would obscure this uncertainty.

**Design response in v0.6.1:**

1. A selected image region produces an immediate lane preview.
2. The target inherits the reference lane positions by default. Independent recognition is available when necessary.
3. The application suggests peaks based on background-corrected integrated area, but users can review and adjust the peak and background regions.
4. When independent detection is used, the target and reference must be explicitly matched before a normalized ratio is produced. Invalid or missing measurements are not silently converted to zero.
5. The project and export retain relevant source metadata, lane/sample mappings and measurement information.

**Product reasoning:** Automate candidate generation, not scientific judgment. Make the conditions for displaying a quantitative result visible in the workflow rather than relying on a warning after calculation.

**Evidence:** [v0.6.1 release notes](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.1) · [WB user guide](https://github.com/Goodoweswin/Titan/blob/main/docs/USER_GUIDE.md)

## 4. Case study: carrying quantitative results into statistics

An image-derived number is not necessarily an independent biological replicate. Titan's documented statistics workflow differentiates biological units from repeated measurements, supports explicit pair IDs, and keeps missing values distinct from zero. Compatible WB/IF results can be loaded as linked source snapshots, with provenance and explicit refresh rather than silent replacement.

The statistical workspace allows users to configure tests and graphical output and to save a figure snapshot that retains the associated data, analysis and style. Exports include applicable PNG/SVG/PDF, spreadsheet, analysis and provenance records.

**Product reasoning:** Avoid transferring anonymous values into a chart. Preserve what each value represents, where it originated, and which analysis produced the result.

**Evidence:** [Statistics and plotting guide](https://github.com/Goodoweswin/Titan/blob/main/docs/STATS_USER_GUIDE.md) · [IF guide](https://github.com/Goodoweswin/Titan/blob/main/docs/IF_USER_GUIDE.md)

## 5. Engineering evidence

The historical MIT-licensed source is publicly inspectable at [v0.4.5-beta.1](https://github.com/Goodoweswin/Titan/tree/v0.4.5-beta.1). It documents a React/TypeScript UI, a Tauri/Rust desktop layer, and a Python image-analysis and statistics engine. The public historical manifests also contain Vite, Vitest and Playwright tooling.

```mermaid
flowchart TB
    A["React / TypeScript<br/>Research workspace"] --> B["Tauri / Rust<br/>Desktop application layer"]
    B --> C["Python engine<br/>Image quantification & statistics"]
    B --> D["Local projects<br/>Sources, metadata & snapshots"]
    C --> E["Reviewable results<br/>Tables and figures"]
    E --> D
```

*High-level architecture of the public historical implementation; not a code-level audit of the private v0.6.1 application.*

The current public repository is primarily a distribution and documentation repository. The v0.6.1 release contains downloadable installers and public metadata rather than the complete application source. The architecture above describes the publicly documented historical implementation; it does not claim that every current internal subsystem has been publicly verified.

**Historical source evidence:** [package.json](https://github.com/Goodoweswin/Titan/blob/v0.4.5-beta.1/package.json) · [Cargo.toml](https://github.com/Goodoweswin/Titan/blob/v0.4.5-beta.1/src-tauri/Cargo.toml) · [historical README](https://github.com/Goodoweswin/Titan/blob/v0.4.5-beta.1/README.md)

## 6. Release and quality evidence

| Deliverable | Public evidence |
| --- | --- |
| Stable v0.6.1 | Published December 17, 2026; release is not marked as prerelease. |
| Two desktop platforms | DMG for Apple Silicon macOS and EXE for Windows x64; Mac ZIP and updater assets also provided. |
| Distribution integrity | SHA-256 checksum manifests and third-party notices; Mac update signature asset. |
| Upgrade checks | Release notes report isolated upgrade tests from Mac Beta 0.5.1 and stable 0.6.0; Windows Beta 0.5.1, 0.5.2 and stable 0.6.0 were checked for in-place installation, reopening and data retention. |
| Documentation | Installation, quick-start, WB, IF and statistics guides are publicly available; WB tutorial uses explicitly synthetic data. |

Release evidence demonstrates an installable product, documented workflows, and a defined test scope. It does not establish clinical performance, regulated medical-device status, user adoption, commercial results, or complete analytical accuracy. The upgrade tests used synthetic local content, not comprehensive real-account or real-sample acceptance. The Mac installer has not completed Apple notarization; Windows updates are manual. The current IF workspace provides 2D intensity analysis, not an active nuclear-segmentation or 3D analysis workflow. The statistics guide notes that full cross-platform acceptance and detailed Prism comparison remain outstanding.

**Source:** [Release notes](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.1) · [Installation guide](https://github.com/Goodoweswin/Titan/blob/main/docs/INSTALL.md) · [Statistics guide](https://github.com/Goodoweswin/Titan/blob/main/docs/STATS_USER_GUIDE.md)

## 7. My professional focus

I am developing Titan at the intersection of scientific needs, product design, and software delivery. My focus is making experimental workflows operational: structuring user-facing tasks, making scientific constraints explicit, connecting results to their source, and iterating toward a downloadable desktop product.

The project gives me a practical case for:

- **Healthcare AI / biomedical AI:** understanding domain requirements, biological units, measurement uncertainty and human oversight.
- **AI product development:** converting a domain problem into a product workflow, choosing a safe level of automation, and distinguishing released capabilities from roadmap items. My published model-API work is separately demonstrated in [Bio-Tools](https://github.com/Goodoweswin/bio-tools) and [sc-chat-api](https://github.com/Goodoweswin/sc-chat-api).
- **Scientific software:** connecting a desktop interface, computational engine, structured projects, scientific visualization and cross-platform distribution.
- **Bioinformatics / research data:** treating data identity, metadata, analysis choices and reproducibility as first-class requirements.

I view AI-assisted research as a future extension of Titan, not a capability already available in v0.6.1.

---

# 中文作品集摘要

## Titan｜实验科研桌面工作台

**项目状态：**2026 年 12 月 17 日发布 v0.6.1 正式版，提供 Apple Silicon macOS 与 Windows x64 安装包。

**项目背景：**实验科研过程中，原始图像、定量、样本分组、统计分析、论文组图与项目资料经常分散在不同工具。结合临床医学八年制、外科学博士阶段的研究经历，我参与 Titan 的开发与产品迭代，尝试将这些操作串联为可复核、可追溯的本地分析工作流。

**代表性设计：**

- WB：利用泳道与候选条带识别辅助人工定量，设置内参、目标和样本的显式映射；独立识别未配对时不计算归一化比值。
- IF：支持 ND2/TIFF/OME-TIFF 的二维视野及通道分析，区分显示调整和原始像素定量，支持 ROI、背景校正与组图。
- 统计与绘图：支持常用 t 检验及单因素 ANOVA 类方法、图形样式设置、WB/IF 来源关联与快照；强调独立生物学单位、明确配对 ID 和缺失值处理。
- 项目与软件交付：本地项目、历史结果与导出记录组织；正式安装包、校验清单、升级路径和使用指南公开可查。

**技术证据：**历史公开版本展示了 React/TypeScript、Tauri/Rust、Python 计算引擎及自动化测试工具链。0.6.1 的完整应用源码未公开，当前正式版功能以用户指南和发布记录为证据，不推定私有代码细节。

**差异化竞争力：**能够理解科研人员在真实实验中的测量、重复、归一化与复核问题，并将其转化成产品流程与软件约束；具备从科研场景定义到可验证软件交付的项目经验证据。

**当前边界：**Titan 智能体尚未正式开放；升级测试不能替代科研准确性验证；无已核实的用户数、营收或临床应用效果，不以此作为业绩。

**体验入口：**[官网](https://www.titanlab.work/) · [正式版下载](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.1) · [公开指南](https://github.com/Goodoweswin/Titan/blob/main/docs/QUICKSTART.md)
