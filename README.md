# Raimundo González · `exo273`

Software engineer building **native, resource-efficient, open-standards-first desktop software** for Linux.  
Creator of **[Helion](https://gethelion.app)** — a lightweight office suite written in **Rust** designed to advance **digital sovereignty**, reduce e-waste by extending legacy hardware lifecycles, and deliver instant performance for public institutions, SMEs, and everyday users.

---

### Flagship Project · Helion

A modular office suite (users install only the applications they need) engineered to replace resource-heavy proprietary suites without sacrificing familiarity or document integrity.

* **Helion Docs** — Word processor featuring an incremental Rust composition engine, native `.docx` support, read-only protection for original files, and auto-save.
* **Helion Slides** — Presentation editor with custom styles, table editing, and familiar keyboard shortcuts for zero-friction migration.
* **Helion Notes** — Fast, lightweight note-taking app with local-first storage and non-blocking auto-save.
* **Helion Sheets** *(in development)* — Spreadsheet engine with a planned sandboxed **VBScript (`.vbs`) interpreter in Rust** to securely preserve legacy enterprise and public-sector automations.

---

### Measured Performance & Efficiency

Real-world benchmarks achieved through granular invalidation, layout caching, and viewport culling (smooth operation even on decade-old hardware such as 3rd-gen Intel Core i5 / 8 GB RAM):

| Operation | Before | After | Improvement |
| :--- | :---: | :---: | :---: |
| Per-character edit (300-page document) | 362.81 ms | **2.48 ms** | **~146× faster** |
| Text edit (400+ page document) | 56.2 ms | **6.2 ms** | **~9× faster** |
| Prepare draw on scroll (400+ pages) | 12.7 ms | **1.7 ms** | **~7.5× faster** |
| Redraw without scrolling | 12.8 ms | **0.005 ms** | **~2,560× faster** |

---

### Why It Matters (Public Sector & Sustainability)

Having previously worked inside a **government ministry**, I build Helion around real institutional pain points:
* **Digital Sovereignty & Control:** Native Linux distribution (AppImage, Flathub, AUR, and signed Debian/Arch repositories) with zero vendor lock-in.
* **Hardware Longevity (Green IT):** Minimal CPU and RAM footprint enables organizations to keep existing workstations productive for years instead of forcing premature upgrades.
* **Interoperability & Security:** Memory-safe **Rust** core, strict preservation of original documents, and a roadmap for **self-hosted collaborative tables** with granular role-based access control (RBAC) and audit logs.

---

### Technical Stack & Roadmap

* **Core Language:** Rust (95%+)
* **UI & Graphics:** GTK4, Pango, Cairo
* **Target Platforms:** Linux (primary), Windows (planned)
* **Next Milestones:** Native **CUPS printing assistant** with community-verified printer profiles, full **Helion Docs v0.5** table layout engine, and a Rust backend for secure enterprise collaboration.
