<div align="center">
  <img src="./assets/reftools-badge.png" alt="reftools organization logo" width="110" />
  <h1><code>reftools</code></h1>
  <p>
    <strong>Offline-first, reproducible tools for academic research and thesis workflows.</strong><br />
    Keep your PDF library reproducible, map how literature supports your research objectives, and check document originality privately.
  </p>
</div>

---

## Research Tools

<table>
  <tr>
    <td width="110" align="center" valign="middle">
      <a href="https://github.com/reftools/refman">
        <img src="./assets/refman-icon.png" alt="refman app icon" width="84" />
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/reftools/refman"><strong><code>refman</code></strong></a>
      &nbsp;<img src="https://img.shields.io/badge/Status-Ready-1E60B8?style=flat-square" alt="Ready" />
      <br />
      <strong>Reproducible academic PDF manager</strong> — declare references in <code>refman.toml</code>, pin hashes and DOIs in <code>references.lock.json</code>, and restore PDFs across machines via Open Access APIs or private mirrors.
    </td>
  </tr>
  <tr>
    <td width="110" align="center" valign="middle">
      <a href="https://github.com/reftools/refgraph">
        <img src="./assets/refgraph-icon.png" alt="refgraph app icon" width="84" />
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/reftools/refgraph"><strong><code>refgraph</code></strong></a>
      &nbsp;<img src="https://img.shields.io/badge/Status-Ready-1E60B8?style=flat-square" alt="Ready" />
      <br />
      <strong>Literature-to-objectives alignment graph</strong> — turn BibTeX files, reading notes, and synthesis matrices into a self-contained offline alignment graph, paper similarity network, and orphan-reference dashboard.
    </td>
  </tr>
  <tr>
    <td width="110" align="center" valign="middle">
      <a href="https://github.com/reftools/refspace">
        <img src="./assets/refspace-icon.png" alt="refspace app icon" width="84" />
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/reftools/refspace"><strong><code>refspace</code></strong></a>
      &nbsp;<img src="https://img.shields.io/badge/Status-Ready-1E60B8?style=flat-square" alt="Ready" />
      <br />
      <strong>Evidence-driven thesis &amp; research workspace template</strong> — pre-wired for <code>refman</code> and <code>refgraph</code>, connecting raw PDFs, reading notes, problem alignment (<em>Gap → RQ → RO</em>), and LaTeX writing.
    </td>
  </tr>
  <tr>
    <td width="110" align="center" valign="middle">
      <a href="https://github.com/reftools/reflint">
        <img src="./assets/reflint-icon.png" alt="reflint app icon" width="84" />
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/reftools/reflint"><strong><code>reflint</code></strong></a>
      &nbsp;<img src="https://img.shields.io/badge/Status-Ready-1E60B8?style=flat-square" alt="Ready" />
      <br />
      <strong>Linter, integrity checker, &amp; formatter for LaTeX research documents</strong> — verifies citations against BibTeX and reading notes, checks cross-references and academic prose, auto-fixes issues, and formats <code>.tex</code> files.
    </td>
  </tr>
  <tr>
    <td width="110" align="center" valign="middle">
      <a href="https://github.com/reftools/refcheck">
        <img src="./assets/refcheck-icon.png" alt="refcheck app icon" width="84" />
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/reftools/refcheck"><strong><code>refcheck</code></strong></a>
      &nbsp;<img src="https://img.shields.io/badge/Status-In%20Development-FACC3B?style=flat-square&labelColor=0B1F3A" alt="In Development" />
      <br />
      <strong>Privacy-first document similarity &amp; reference checker</strong> — runs 100% client-side in your browser using a Web Worker engine and local IndexedDB storage so drafts never leave your device.
    </td>
  </tr>
</table>

---

## How They Fit Together

```mermaid
flowchart LR
    A["refspace\n(Workspace Template)"] --> B["refman\n(PDFs & Lockfile)"]
    B --> C["refgraph\n(Alignment Graph)"]
    C --> D["reflint\n(Document Linter & Formatter)"]
    D --> E["refcheck\n(Originality Check)"]
```

---

<p align="center">
  <sub>Open-source research tooling under the MIT License · <a href="https://github.com/reftools">github.com/reftools</a></sub>
</p>
