[![Test](https://github.com/wasm-fmt/lua_fmt/actions/workflows/test.yml/badge.svg)](https://github.com/wasm-fmt/lua_fmt/actions/workflows/test.yml)

# Lua formatter for WebAssembly

Format Lua with StyLua.
Use the JavaScript API or [load the component](#component-hosts) in a host such as Wasmtime.

## Install

[![npm](https://img.shields.io/npm/v/@wasm-fmt/lua_fmt?color=000080)](https://www.npmjs.com/package/@wasm-fmt/lua_fmt)

```bash
npm install @wasm-fmt/lua_fmt
```

[![jsr.io](https://jsr.io/badges/@fmt/lua-fmt?color=000080)](https://jsr.io/@fmt/lua-fmt)

```bash
npx jsr add @fmt/lua-fmt
```

## Usage

### Node.js, Deno and Bun

```javascript
import { format, formatRanges } from "@wasm-fmt/lua_fmt";

const input = `print "Hello World"`;

const formatted = format(input);
console.log(formatted);

// Ranges use UTF-8 byte offsets and [start, end) semantics.
const source = 'local value="名称"\nlocal y=2\n';
const encoder = new TextEncoder();
const start = encoder.encode('local value="名称"\n').length;
const partiallyFormatted = formatRanges(source, [{ start, end: encoder.encode(source).length }]);
console.log(partiallyFormatted);
```

### Web

Call `init()` once before formatting. It fetches `lua_fmt_bg.wasm` relative to the web module.

```javascript
import init, { format } from "@wasm-fmt/lua_fmt/web";

await init();

const input = `print "Hello World"`;

const formatted = format(input);
console.log(formatted);
```

### Vite

```javascript
import init, { format } from "@wasm-fmt/lua_fmt/vite";

await init();
console.log(format("local x={1,2}"));
```

## npm entry points

- `.` selects `./node` for Node.js and Bun, `./bundler` for Deno and Webpack, and `./esm` by default.
- `./node` loads the core from disk on import.
- `./esm` and `./bundler` require support for Wasm source phase imports (`import source`).
- `./web` and `./vite` expose `init()` and `initSync(bytesOrModule)`.
- `./factory` exports `createFormatter(bytesOrModule)` to create an independent instance from the core Wasm.
- `./wasm` resolves to `lua_fmt_bg.wasm`, the core used by the JavaScript bindings.
- `./component` resolves to `lua_fmt.component.wasm` for Component Model hosts.

JSR exposes `@fmt/lua-fmt` and its `/node`, `/esm`, `/bundler`, `/web` and `/factory` subpaths.

## Component hosts

Choose a [GitHub release](https://github.com/wasm-fmt/lua_fmt/releases) that includes `lua_fmt.component.wasm`
or extract `package/lua_fmt.component.wasm` from the npm tarball.
Load this file directly in Wasmtime. It embeds `lua_fmt_bg.wasm` and runs without Node.js.

The component implements the [Bridge `plugin` world](https://github.com/wasm-fmt/bridge/blob/v0.2.1/wit/bridge.wit)
from `wasm-fmt:bridge@0.2.0` and requires no host imports.

Call `formatter.format` with `ranges` set to `none` for a whole file. Set `config` to `none` for defaults
or encode a JSON object such as `{"indent_width":2}` as UTF-8 bytes for the `inline` variant.

## Range formatting

Pass one half-open UTF-8 byte range to `formatRanges(source, [{ start, end }])`.
An empty list leaves the source unchanged. StyLua rejects requests with multiple ranges.

## Build from source

Install Rust with rustup, Node.js (see `.node-version`) and [just](https://just.systems/).
Run these commands from the repository root to build both Wasm files and the JS bindings in `pkg/`.

```sh
npm install --ignore-scripts --no-package-lock
version=$(node -p 'require("./package.json").devDependencies["@wasm-fmt/bindgen"]')
cargo install wasm-fmt-component --locked --version "$version"
just build
just test-node
```

## Credits

[StyLua](https://github.com/JohnnyMorganz/StyLua) was created by [@JohnnyMorganz](https://github.com/JohnnyMorganz).
