## Sublime Text LSP-typescript rename path behavior reproduction

### Steps to reproduce

1. Clone repository
1. Open whole diretory in editor
1. Open each file in `./local/internal` directory (1 dependancy, 2 JS/TS files, 2 Vue components)
1. Rename `./local/internal/dep/index.js` to `./local/internal/dep/index2.js` with `LSP: Rename Path` command
	* Observe that LSP-typescript suggests 4 files to change
1. Rename `./local/internal/dep/index.js` to `./local/internal/dep/index.jsx` with `LSP: Rename Path` command
	* Observe that LSP-typescript suggests 4 files to change
1. Rename `./local/internal/dep/index.js` to `./local/internal/dep/index.ts` with `LSP: Rename Path` command
	* **Observe that LSP-typescript suggests 2 files to change, only non-Vue files**
1. Rename `./local/internal/dep/index.js` to `./local/internal/dep/index.tsx` with `LSP: Rename Path` command
	* Observe that LSP-typescript suggests 4 files to change
