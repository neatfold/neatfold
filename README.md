<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-banner-light.svg" />
    <img src="./assets/profile-banner-light.svg" alt="neatfold — Local-First Document Engines & On-Device AI" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://examslice.cc/en/"><img alt="ExamSlice Studio" src="https://img.shields.io/badge/ExamSlice-examslice.cc-274fee?style=flat-square" /></a>
  <a href="https://oxpage.cc/"><img alt="oxpage Playground" src="https://img.shields.io/badge/oxpage-oxpage.cc-0f766e?style=flat-square" /></a>
  <a href="https://huggingface.co/examslice/examslice-models"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-examslice-ffd21e?style=flat-square&logo=huggingface&logoColor=000" /></a>
  <a href="https://www.modelscope.cn/models/neatfold/examslice-models"><img alt="ModelScope" src="https://img.shields.io/badge/ModelScope-neatfold-624aff?style=flat-square" /></a>
  <a href="https://dev.to/neatfold"><img alt="Dev.to" src="https://img.shields.io/badge/Dev.to-neatfold-0a0a0a?style=flat-square&logo=dev.to&logoColor=fff" /></a>
  <a href="mailto:ooxpage@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ooxpage%40gmail.com-0d9488?style=flat-square&logo=gmail&logoColor=fff" /></a>
</p>

<p align="center">
  Building fast, zero-upload document infrastructure and on-device AI engines.<br/>
  Moving heavy layout parsing, Office rendering, and neural inference out of server queues and directly into the browser via <strong>Rust</strong>, <strong>WebAssembly</strong>, and <strong>WebGPU</strong>.
</p>

---

### Flagship Open-Source Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/examslice/examslice">ExamSlice</a></h3>
      <p>
        <a href="https://github.com/examslice/examslice/stargazers"><img alt="ExamSlice Stars" src="https://img.shields.io/github/stars/examslice/examslice?style=flat-square&color=274fee&logo=github" /></a>
        <a href="https://www.npmjs.com/package/examslice"><img alt="npm examslice" src="https://img.shields.io/npm/v/examslice?style=flat-square&color=cb3837&logo=npm" /></a>
        <img alt="Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-0f172a?style=flat-square" />
      </p>
      <p><strong>Local-first WebGPU &amp; CPU (WASM) exam-paper splitting and multi-level nesting engine</strong> running 100% inside the browser.</p>
      <ul>
        <li><code>3.35 MB</code> Pure-2D Layout-Graph Transformer + Recursive XY-Cut for 1/2/3-column, <code>65/35</code> &amp; mixed layouts</li>
        <li>Structured <code>Section → Question → Sub-Question → Figure</code> tree with cross-column bounding boxes</li>
        <li>Official SDKs for <strong>React</strong>, <strong>Vue 3</strong>, and zero-framework <strong>Web Components</strong> (<code>@examslice/*</code>)</li>
      </ul>
      <p>
        <a href="https://examslice.cc/en/"><strong>Live Studio</strong></a> ·
        <a href="https://github.com/examslice/examslice"><strong>Repository</strong></a> ·
        <a href="https://huggingface.co/examslice/examslice-models"><strong>Weights</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/oxpage/oxpage">oxpage</a></h3>
      <p>
        <a href="https://github.com/oxpage/oxpage/stargazers"><img alt="oxpage Stars" src="https://img.shields.io/github/stars/oxpage/oxpage?style=flat-square&color=0f766e&logo=github" /></a>
        <a href="https://crates.io/crates/oxpage"><img alt="crates.io oxpage" src="https://img.shields.io/crates/v/oxpage?style=flat-square&color=ea580c&logo=rust" /></a>
        <a href="https://www.npmjs.com/package/oxpage"><img alt="npm oxpage" src="https://img.shields.io/npm/v/oxpage?style=flat-square&color=cb3837&logo=npm" /></a>
      </p>
      <p><strong>Pure-Rust, zero-AGPL Office document layout &amp; rendering engine</strong> for native servers, CLIs, and browser WebAssembly.</p>
      <ul>
        <li><code>DOCX / PPTX / XLSX / WPS / Legacy Office</code> → <strong>SVG</strong>, <strong>PNG</strong>, and <strong>Vector PDF 1.7</strong> without LibreOffice or headless Chrome</li>
        <li>Memory-safe (<code>forbid(unsafe_code)</code>), <code>2.7–4.4 ms</code> native rendering, and <code>2.5 MB</code> gzipped browser WASM</li>
        <li>Drop-in SDKs for <strong>React</strong>, <strong>Vue</strong>, <strong>Svelte</strong>, and <strong>Web Components</strong></li>
      </ul>
      <p>
        <a href="https://oxpage.cc/"><strong>Live Playground</strong></a> ·
        <a href="https://github.com/oxpage/oxpage"><strong>Repository</strong></a> ·
        <a href="https://crates.io/crates/oxpage"><strong>crates.io</strong></a>
      </p>
    </td>
  </tr>
</table>

---

### Engineering Focus

| Area | What I Work On |
| :--- | :--- |
| **On-Device AI & WebGPU** | Compact FP16 ONNX vision/graph models, WebGPU → multi-threaded WASM SIMD fallbacks, OPFS weight caching with SHA-256 verification |
| **Pure-Rust Document Engines** | Zero-daemon Office parsing, text shaping, pagination, formula evaluation, and vector PDF 1.7 / SVG / PNG rendering |
| **Framework-Agnostic SDKs** | Strict TypeScript cores, off-thread Web Workers, cooperative `AbortSignal` lifecycles, and interactive SVG editors for React, Vue 3 & Web Components |

---

### Core Stack

<p>
  <img alt="Rust" src="https://img.shields.io/badge/Rust-0f172a?style=flat-square&logo=rust&logoColor=f97316" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=3178c6" />
  <img alt="WebAssembly" src="https://img.shields.io/badge/WebAssembly-0f172a?style=flat-square&logo=webassembly&logoColor=8b5cf6" />
  <img alt="WebGPU" src="https://img.shields.io/badge/WebGPU-0f172a?style=flat-square&logo=webgl&logoColor=38bdf8" />
  <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX_Runtime-0f172a?style=flat-square&logo=onnx&logoColor=2dd4bf" />
  <img alt="Python" src="https://img.shields.io/badge/Python-0f172a?style=flat-square&logo=python&logoColor=fbbf24" />
  <img alt="React" src="https://img.shields.io/badge/React-0f172a?style=flat-square&logo=react&logoColor=61dafb" />
  <img alt="Vue 3" src="https://img.shields.io/badge/Vue_3-0f172a?style=flat-square&logo=vuedotjs&logoColor=42b883" />
  <img alt="Web Components" src="https://img.shields.io/badge/Web_Components-0f172a?style=flat-square&logo=webcomponentsdotorg&logoColor=2dd4bf" />
</p>

---

### Writing & Organizations

- **Article**: [How to Split Multi-Column Exam Papers 100% Locally in the Browser with WebGPU, WASM & a 3.35 MB ONNX Grouper](https://dev.to/neatfold/how-to-split-multi-column-exam-papers-100-locally-in-the-browser-with-webgpu-wasm-a-335-mb-4hfd) *(Dev.to)*
- **Organizations**: [`@examslice`](https://github.com/examslice) · [`@oxpage`](https://github.com/oxpage)
- **Contact**: [`ooxpage@gmail.com`](mailto:ooxpage@gmail.com)

<p align="right">
  <img src="./assets/avatar.png" alt="neatfold mascot" width="38" />
</p>
