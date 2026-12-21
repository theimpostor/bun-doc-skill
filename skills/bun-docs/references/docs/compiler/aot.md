# Ahead-of-time compilation
Source: https://bun.com/docs/compiler/aot

Compile TypeScript and JavaScript to machine code at build time, with bun compile


> Warning: Ahead-of-time compilation is experimental.

`bun compile` compiles your program to machine code at build time and writes one executable. It runs on machines that don't have Bun installed. You can build on Linux, macOS and Windows, on x64 and arm64.

```bash
bun compile ./server.ts
./server
```

There's no new syntax and nothing to annotate. TypeScript, JavaScript and npm packages all compile. Where your code has types, the compiler [uses them](/compiler/types) to generate faster code.

## What to expect

With `bun run` or [`bun build --compile`](/compiler/executables), your code starts in an interpreter, and a JIT compiles the hot functions while the program runs. `bun compile` does that work at build time:

1. It follows the imports from your entry point and type checks your TypeScript.
2. It works out which objects reach each variable and which function each call reaches.
3. It generates machine code for every function your program can reach, npm packages included, and adds it to a copy of the Bun runtime.

The executable runs without a JIT.

What you get:

- Your program starts faster. There's no source to parse and nothing to warm up.
- A large application uses less memory, because the process has no bytecode, JIT-compiled code or profiling data. A tiny program uses about the same as before.
- Typed code runs faster. A property access is one load from a fixed offset, like a struct field in Go or Rust.
- A small program gets a smaller file, because the executable leaves out the `bun` CLI and the JIT. In a large program, the machine code can outweigh that. [`--trim`](/compiler/size) removes the Bun APIs you don't use.

What it costs:

- The build takes longer, and nothing is cached between builds.
- Untyped code can run slower than under the JIT. A JIT learns the shape of your objects by watching the program run, but the compiler has to prove it at build time. Where it can't, the code looks properties up at runtime. [`bun compile --explain`](/compiler/explain) lists those lines, worst first, with a fix for each.
- [A few things differ from `bun run`](/compiler/compatibility).

## When to stay with the JIT

- Your hot code is untyped JavaScript from npm.
- You build on one platform and deploy to another. `bun compile` only builds for the platform it runs on, so run it in CI or in a container.
- A library generates its hot code with `new Function`, as some validators and serializers do. [That code is interpreted](/compiler/compatibility#code-from-strings).
- A dependency replaces methods of [built-in objects](/compiler/compatibility#built-in-objects-are-read-only). Assigning to `Array.prototype.push` throws a `TypeError`.
- Your program spends its time in [WebAssembly](/compiler/compatibility#webassembly) that it downloads or generates at runtime.
- You need [breakpoints](/compiler/debugging) in the executable.

If you aren't sure, build both ways and put both under the same load. With `--no-aot`, the executable contains your JavaScript and runs it with the JIT.

```bash
bun compile --no-aot ./server.ts --outfile server-jit
bun compile ./server.ts --outfile server-aot
```

## Build an executable

### CLI
```bash
bun compile ./server.ts --outfile server
```
### JavaScript
**File:** `build.ts`
```ts
await Bun.build({
  entrypoints: ["./server.ts"],
  compile: { outfile: "./server", aot: true },
});
```

`bun compile` is short for `bun build --compile --aot` and takes the same flags. Without an entry point, it uses the first of `"bin"`, `"module"` and `"main"` that `package.json` sets, or `index.ts` if there are none.

### Compile a CLI from npm

Pass the name of a command-line tool that an installed package provides:

```bash
bun compile rollup
```

Bun compiles the `"bin"` entry named `rollup` in `node_modules/rollup/package.json`, or else the file that `node_modules/.bin/rollup` points to. The build prints which file it picked. If the working directory has a source file with that name, like `rollup.ts`, Bun compiles that file instead.

If the package has no such tool, Bun prints a note and compiles the library that `import "rollup"` loads. `bun build --compile rollup` always compiles the library.

### Type errors stop the build

**File:** `wrong.ts`
```ts
const port: number = "3000";
console.log(port);
```

```bash
bun compile ./wrong.ts
```

```txt
1 | const port: number = "3000";
          ^
error: TS2322: Type 'string' is not assignable to type 'number'.
    at /path/to/wrong.ts:1:7
```

`bun run` removes your types and never checks them. `bun compile` relies on them, so it type checks the program first. If there's a type error, it writes no executable and exits with code `1`.

[`bun check --aot`](/runtime/check) reports the same errors and builds nothing. If you can't fix an error yet, you can [suppress it](/compiler/troubleshooting#the-build-stops-at-a-type-error).

The build only stops where `tsc` reports an error under your own `tsconfig.json`. Without a `tsconfig.json`, it uses [the options of `bun check`](/runtime/check#without-a-tsconfigjson).

| Code                                                                                               | Is it type checked?                                                             |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| A function that nothing calls                                                                      | No, it isn't compiled. `bun compile --check` and `bun check --aot` check it too |
| JavaScript files                                                                                   | No, even with `checkJs` or `// @ts-check`. A syntax error still stops the build |
| An entry point that `exclude` in `tsconfig.json` rules out, and what only it imports               | No                                                                              |
| A folder whose `tsconfig.json` sets `strictNullChecks` or `lib` differently from the entry point's | No. The `check` line of the build counts its files as compiled without types    |
| A file that only an `import()` of a computed path can load, and that `bun check` doesn't reach     | Yes, but its type errors are warnings                                           |

During development, [`bun run --aot`](/compiler/debugging) runs the same checks and then runs your program from its source. [`bun test --aot`](/compiler/debugging#run-your-tests-compiled) compiles your tests and runs the compiled code.

### Harden the compiled code

The compiler removes every check that it can prove isn't needed. A bug in such a proof could make your program read or write the wrong memory. As a safeguard, every build checks a value's type when it enters a parameter, field or variable whose type the compiler has proven.

For programs that handle untrusted input, `--aot-harden` adds more checks:

```bash
bun compile ./server.ts --aot-harden=proof-checks,bounds-checks
```

| Name            | What it does                                                                                                            | A tight loop over typed objects |
| --------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `proof-checks`  | Checks types again at every read, re-checks facts from earlier code, and keeps objects on the heap instead of the stack | Runs about 5 times slower       |
| `bounds-checks` | Checks every index against the length where it's used                                                                   | Runs about 1.7 times slower     |

Both are off by default, and neither changes what a correct program does. They don't catch every compiler bug.

When a check fails, the process prints `internal AOT error` with the location in your code and a crash report, then aborts. Your program can't catch it.

In `Bun.build`, pass `compile: { aot: true, aotHarden: ["proof-checks"] }`.

### Order the executable by a recorded start

`--aot-order` is profile-guided optimization (PGO) for the layout of the executable. Record which functions run at startup, then build again with that profile. Bun places their machine code and data next to each other, so a cold start reads less of the file from disk.

In one large CLI application, cold start went from 1.67s to 0.69s and memory at startup dropped by 66 MB.

```sh
# 1. Build an executable that records
bun compile ./cli.ts --aot-record-order --outfile myapp-recording

# 2. Run it the way your users do
BUN_AOT_ORDER_OUT=myapp.order ./myapp-recording --help

# 3. Build again with the profile
bun compile ./cli.ts --aot-order=myapp.order --outfile myapp
```

With `Bun.build`:

**File:** `build.ts`
```ts
await Bun.build({
  entrypoints: ["./cli.ts"],
  compile: { aot: true, outfile: "./myapp", aotOrder: "./myapp.order" },
});
```

- **Record the startup you want to speed up.** Other ways of starting the program gain less.
- **Several profiles** cover several ways of starting the app: `--aot-order=interactive.order,oneshot.order`. List the most important one first.
- **Profiles keep working as your code changes.** Bun skips functions that you removed or renamed, and puts new code after the recorded code. Moving or renaming files is fine.
- **Only the layout changes.** The program behaves the same, and builds stay reproducible. The profile contains module paths and function names, not source code.
- Recording works on Linux, in executables built with `--aot-record-order`. A recording run is several times slower.
- `%p` in `BUN_AOT_ORDER_OUT` becomes the process id. `Worker` threads are recorded too.

### Share one runtime between programs

Every executable has its own copy of the Bun runtime. With `--no-compile-runtime`, the build writes only your compiled program, and `bun` runs it. Programs on the same machine then share one runtime, on disk and in memory.

**File:** `greet.ts`
```ts
console.log("hello", process.argv[2]);
```

```bash
bun compile --no-compile-runtime ./greet.ts
bun --aot-program-file ./greet.aot world
```

```txt
hello world
```

`--aot-program-file` has to be the first argument, and everything after the path goes to your program. In `Bun.build`, pass `compile: { aot: true, runtime: false }`.

- **Build and run with the same `bun`.** Another version or platform refuses the file, so build again after `bun upgrade`.
- **`process.execPath` is `bun`**, not your program. Start a copy of your program with `fork(process.argv[1])`. Pass the paths of files on disk in an argument or an environment variable.
- **Flags for Bun**, like `--smol`, go in `--compile-exec-argv` or `BUN_OPTIONS`.
- **Replace the file with `mv` while a program runs from it.** `cp` and `scp` write over the code that is running, which breaks the program. On Windows, stop the program first.
- **There is no executable**, so `--trim`, `--compile-executable-path` and the `--windows-*` flags are errors.

## Read next

- [Types](/compiler/types): how your types change the compiled program.
- [Compatibility](/compiler/compatibility): what differs from `bun run`.
- [Testing and debugging](/compiler/debugging): stack traces, source maps and profilers.
- [Troubleshooting](/compiler/troubleshooting): the errors you're most likely to hit first.

## CLI Usage

```bash
bun compile [flags] [entry point]
```

`bun compile` takes the flags of [`bun build --compile`](/bundler#cli-usage), and these. Any other flag is an error. If `package.json` has a `"compile"` script, it runs that script instead.

The entry point is a file, or the name of a command-line tool of an installed package, such as `rollup`.

### Output

### `--outfile`

Type: `string`
Write the executable to this path

### `--target`

Type: `string`
The platform to build for, such as `bun-linux-x64`. `bun compile` only builds for the platform
it runs on. Add `--no-aot` to build for another one

### `--development`

Type: `boolean`
Set `NODE_ENV=development`. The default is `production`

### `--asset`

Type: `string`
Embed a file or directory into the executable, preserving its relative path. Can be repeated

### `--compile-exec-argv`

Type: `string`
Prepend arguments to the executable's `process.execArgv`

### Compiling ahead of time

### `--no-aot`

Type: `boolean`
Bundle the JavaScript into the executable instead of compiling it to machine code, like bun build --compile

### `--explain`

Type: `string`
List the code that compiled to a slow path, worst first, with a fix for each. `--explain=json` prints one
object per line. Other reports: `guards`, `guards-json`, `trim`

### `--no-compile-function-source`

Type: `boolean`
Don't embed function source code. `fn.toString()` returns `[native code]`

### `--no-compile-runtime`

Type: `boolean`
Write the compiled program without the Bun runtime. The same `bun` runs it with
`--aot-program-file`

### `--obfuscate`

Type: `boolean`
Strip function names and source locations from the executable and write them to `<outfile>.map`. The
`name` of every function and class is empty

### `--compile-inspector`

Type: `boolean`
Let a debugger attach to the executable. Makes it larger and slower

### `--aot-allow-code-from-disk`

Type: `boolean`
Let `import()`, `require()` and `new Worker()` load code that isn't in the executable
from disk at runtime. Makes it larger and slower

### `--aot-order`

Type: `string`
Lay out the executable by a profile that `--aot-record-order` recorded, so it starts faster from a cold
disk. Takes a list of files, most important first

### `--aot-record-order`

Type: `boolean`
Build an executable that records a profile to the path in `BUN_AOT_ORDER_OUT`

### `--aot-harden`

Type: `string`
Add runtime checks that guard against compiler bugs. Takes a list of `proof-checks` and
`bounds-checks`. The executable runs slower

### `--compile-in-place`

Type: `boolean`
Keep modules at their paths on disk and load anything that wasn't compiled from there. The executable only runs on the
machine that built it, and reads `.env` and `bunfig.toml`

### `--aot-huge-heap`

Type: `boolean`
Remove the 32 GB heap limit per thread. The executable uses more memory and runs slower

### `--disallow-code-generation-from-strings`

Type: `string`
In the executable, `eval()` and `new Function()` throw an `EvalError`.
`=strict` also blocks every other way to run code from a string

### Size

### `--trim`

Type: `boolean`
Remove the Bun and Node.js APIs your code never calls

### `--trim-locales`

Type: `string`
Keep only these locales, such as `en,de-AT`. Implies `--trim`

### Libraries

To build [a package to publish](/compiler/libraries#publish-a-package-with-its-types), run [`bun build --library`](/bundler#cli-usage). `bun compile --library` is always an error. To pass the flag to a `"compile"` script, use `bun run compile --library`, or `bun --filter <pattern> compile --library` in a workspace.

### Scripts

### `--no-script`

Type: `boolean`
Run this command even if `package.json` has a `"compile"` script
