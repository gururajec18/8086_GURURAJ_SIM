# 8086 Microprocessor Simulator

An educational, browser-based 8086 instruction-subset simulator. The project is built with plain HTML, CSS, and JavaScript and requires no build tools or external dependencies.

**Developed by Gururaj Surampalli**

## Features

- Execute supported 8086-style assembly instructions step by step or continuously.
- Inspect 16-bit general-purpose registers and the instruction pointer.
- Observe condition flags (CF, ZF, SF, OF, PF, AF).
- View and navigate a 256-byte memory region.
- Review execution history.
- Reset CPU state and clear memory.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

No installation, server, or internet connection is required.

## Deploy with GitHub Pages

1. Create a new repository on GitHub, for example `8086-microprocessor-simulator`.
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait for GitHub Pages to publish the site. The URL will be shown in the Pages settings, usually:
   `https://YOUR-USERNAME.github.io/8086-microprocessor-simulator/`

## Supported instruction subset

`MOV`, `ADD`, `SUB`, `INC`, `DEC`, `AND`, `OR`, `XOR`, `CMP`, `PUSH`, `POP`, `JMP`, `JZ`, `JNZ`, and `HLT`.

## Educational scope

This is a teaching simulator, not a complete or cycle-accurate Intel 8086 emulator. It models a limited instruction subset and a 256-byte memory window. See the on-page note for operand and addressing limitations.

## License

Choose a license before distributing or accepting contributions. For example, add an MIT `LICENSE` file if you want to permit reuse with attribution.
