# JavaScript Build Tools, Electron, and Desktop App Architecture

A concise reference covering **esbuild, Electron, Electron Builder, the
main process, renderer processes, packaging, and execution flow**.

------------------------------------------------------------------------

## 1. The big picture

A desktop app built with React, Next.js, and Electron has two broad
stages:

1.  **Build and package:** turn source code and assets into a
    distributable desktop application.
2.  **Run:** Windows starts the native Electron executable; Electron
    starts its JavaScript and browser runtimes and loads the app.

``` text
React + Next.js + Electron source
             |
             v
       Next.js build
             |
             +----> standalone Next.js server + web assets
             |
             v
       esbuild (Electron main code)
             |
             v
       Electron Builder
             |
             v
       Windows installer (.exe)
             |
             v
       Installed desktop app (.exe)
             |
             v
       Windows loader -> Electron -> app processes
```

**Important:** Next.js, esbuild, Electron, and Electron Builder have
different jobs. They are not interchangeable.

------------------------------------------------------------------------

## 2. What is esbuild?

**esbuild is a fast JavaScript/TypeScript build tool**, written in Go.
It can:

-   Bundle a dependency graph into one or more output files.
-   Transform TypeScript and JSX into JavaScript.
-   Convert between module formats such as ESM and CommonJS.
-   Minify code.
-   Target a platform such as Node.js or the browser.

It is a **build-time tool**, not a JavaScript runtime. It does not
execute the resulting application.

### Example

``` js
// esbuild.config.mjs
import { build } from "esbuild";

await build({
  entryPoints: ["electron/main.cjs"],
  bundle: true,
  platform: "node",
  format: "cjs",
  external: ["electron"],
  outfile: "dist-electron/main.cjs"
});
```

-   `bundle: true`: bundles the reachable dependencies where possible.
-   `platform: "node"`: builds for a Node.js environment.
-   `format: "cjs"`: emits CommonJS output.
-   `external: ["electron"]`: leaves Electron's built-in module
    external.
-   `outfile`: chooses the output file.

**esbuild does not bundle the Node.js or Electron runtime.** It
bundles/transforms application code.

------------------------------------------------------------------------

## 3. Compiler, transpiler, bundler, and runtime

  -----------------------------------------------------------------------
  Term                    What it does            Example
  ----------------------- ----------------------- -----------------------
  Compiler                Transforms code into    CPython source to
                          another representation  bytecode

  Transpiler              Transforms source code  TypeScript to
                          to another source form  JavaScript
                          at a similar            
                          abstraction level       

  Bundler                 Follows dependencies    esbuild
                          and combines            
                          modules/assets into     
                          output bundles          

  Runtime                 Provides the            Node.js, browser
                          environment and         
                          services needed to      
                          execute a program       
  -----------------------------------------------------------------------

A tool can perform more than one build-time job. For example, esbuild
can both **transpile and bundle**.

------------------------------------------------------------------------

## 4. ESM and CommonJS

These are JavaScript module systems.

### ESM

``` js
import { build } from "esbuild";
export default buildConfig;
```

### CommonJS

``` js
const esbuild = require("esbuild");
module.exports = buildConfig;
```

Typical Node.js file conventions:

  -----------------------------------------------------------------------
  Extension                           Meaning
  ----------------------------------- -----------------------------------
  `.mjs`                              Explicit ES module

  `.cjs`                              Explicit CommonJS module

  `.js`                               Interpretation depends on package
                                      configuration and Node.js context
  -----------------------------------------------------------------------

A build script can be `build.mjs` and produce a CommonJS bundle such as
`main.cjs`. The script's module format and the output's module format
are independent choices.

**ES modules are not a packaging system.** They define how JavaScript
modules import and export code.

------------------------------------------------------------------------

## 5. What is Electron?

**Electron is a desktop application framework/runtime** for building
desktop apps with web technologies.

An Electron distribution includes major components such as:

-   **Chromium** --- browser engine that renders the user interface.
-   **Node.js** --- JavaScript runtime and Node APIs, primarily used by
    the main process.
-   **V8** --- JavaScript engine used by Chromium and Node.js.
-   **Electron APIs/native components** --- connect the app to desktop
    capabilities.

Electron is not merely a React library. It includes a substantial native
runtime.

When developers install Electron through npm, the package normally
downloads a prebuilt Electron distribution. The end user's computer does
not need to compile Electron's C++ source code.

------------------------------------------------------------------------

## 6. Electron's main process and renderer process

An Electron app commonly has two important process types.

### Main process

-   Runs in a Node.js environment using V8.
-   Manages the application lifecycle and creates windows.
-   Can use Electron and Node.js APIs for permitted operating-system
    tasks.
-   Can start or manage other processes, such as a local web server.

### Renderer process

-   Runs the UI inside Chromium, using V8.
-   Displays HTML, CSS, and JavaScript --- for example, a React app.
-   Has browser APIs such as `window` and `document`.
-   Should not have unrestricted access to Node.js or operating-system
    capabilities.

The main process and each renderer are separate operating-system
processes with separate memory spaces and JavaScript contexts. They can
all use V8, but they do not share one JavaScript environment.

Other Electron/Chromium processes may also exist, such as GPU, network,
and utility processes.

### Simplified structure

``` text
Windows
  |
  v
Electron application
  |
  +--> Main process: Node.js + V8 + Electron APIs
  |       |
  |       +--> Creates windows
  |       +--> Manages app lifecycle
  |       +--> Can start a local Next.js server
  |
  +--> Renderer process: Chromium + V8
          |
          +--> React UI
          +--> HTML / CSS / browser APIs
```

------------------------------------------------------------------------

## 7. How the renderer safely talks to the main process

Use **IPC (Inter-Process Communication)** for communication between
renderer and main.

A common secure pattern is:

1.  The main process registers an IPC handler.
2.  A preload script exposes a small, controlled API using
    `contextBridge`.
3.  The renderer calls that exposed API.
4.  The main process validates the request and performs the privileged
    operation.
5.  The result is returned to the renderer.

Typical security settings:

``` js
webPreferences: {
  nodeIntegration: false,
  contextIsolation: true,
  sandbox: true,
  preload: preloadPath
}
```

-   `nodeIntegration: false`: renderer code does not get direct Node.js
    integration.
-   `contextIsolation: true`: isolates the preload context from the page
    context.
-   `sandbox: true`: enables renderer sandboxing.
-   `preload`: loads the controlled bridge script.

Do not expose all of `ipcRenderer` or arbitrary Node.js functionality to
the page. Expose only the specific operations the UI needs, and validate
IPC inputs.

If the renderer only loads a trusted HTTPS website and calls its web
APIs, it may not need a preload bridge at all.

------------------------------------------------------------------------

## 8. What is Electron Builder?

**Electron Builder packages an Electron application for distribution.**

It can:

-   Package application files and assets.
-   Include the Electron runtime.
-   Create platform-specific distributables.
-   Build Windows installers, such as NSIS installers.
-   Configure application icons, metadata, resources, and installer
    options.

It does **not** replace esbuild or Next.js.

  Tool               Responsibility
  ------------------ --------------------------------------------------------
  Next.js build      Builds the Next.js application
  esbuild            Bundles/transforms selected JavaScript/TypeScript code
  Electron           Provides the desktop runtime and application framework
  Electron Builder   Packages the app and creates installers

The **installer** installs the app. The installed app's executable
launches it. They are different files with different purposes.

------------------------------------------------------------------------

## 9. What is inside a packaged Electron app?

A packaged desktop app may contain:

-   The Electron runtime.
-   Chromium, Node.js, and V8 components.
-   Electron's native libraries and supporting files.
-   Your Electron main-process code.
-   Preload scripts, if used.
-   Your React/Next.js output and static assets.
-   Application metadata and icons.

The application JavaScript usually remains JavaScript. Electron Builder
does not turn your React or Next.js code into C++.

### What is `app.asar`?

`app.asar` is an archive format commonly used to package application
files.

-   It groups files into one archive.
-   Electron can read files from it.
-   It is not encryption.
-   It is not native compilation.
-   It does not convert JavaScript into machine code.

Some files, especially native binaries or resources that need direct
filesystem access, may be kept outside the archive.

------------------------------------------------------------------------

## 10. What happens when a user launches the Windows app?

A simplified execution flow:

1.  The user double-clicks the installed app's `.exe`.
2.  Windows recognizes it as a native executable in PE format.
3.  The Windows loader creates a process and its initial thread.
4.  Windows maps executable sections and loads required dependencies.
5.  The CPU executes the native machine instructions in the Electron
    executable and its native libraries.
6.  Electron initializes its runtime components, including Node.js and
    Chromium.
7.  The main process starts and runs the app's JavaScript through V8.
8.  The main process creates a browser window.
9.  Chromium starts or uses a renderer process.
10. The renderer loads the React UI and V8 executes its JavaScript.

The CPU ultimately executes **native machine instructions**. V8 is
involved when JavaScript is executed; it is not required to execute the
native Electron code itself.

Windows does not load only `.exe` files. The PE format is also used by
files such as DLLs and drivers. Files such as `.js`, `.cjs`, and `.py`
are not native Windows executables by themselves; they need an
appropriate runtime or host.

The loader maps executable sections into virtual memory. It does not
necessarily copy the entire executable into physical RAM all at once;
pages can be brought into memory as needed.

------------------------------------------------------------------------

## 11. How does JavaScript execution relate to Python?

A useful comparison:

### Python with CPython

``` text
python main.py
    |
    v
OS starts CPython process
    |
    v
CPython parses source and compiles it to bytecode
    |
    v
CPython virtual machine executes bytecode
```

CPython generally executes Python bytecode in its virtual machine; it
does not normally compile an entire Python program directly into native
machine code.

### JavaScript with Node.js and V8

``` text
node app.js
    |
    v
OS starts Node.js process
    |
    v
Node.js initializes V8 and Node APIs
    |
    v
V8 parses JavaScript and generates bytecode
    |
    v
V8 executes it and may optimize frequently used code
```

V8 can optimize hot code into native machine code. Node.js also provides
APIs and runtime infrastructure, including its event loop and
asynchronous I/O facilities.

**Node.js is the runtime; V8 is the JavaScript engine inside it.**

------------------------------------------------------------------------

## 12. Next.js and Electron: two different deployment architectures

There are two common ways to use Electron with a Next.js app. Choose one
intentionally.

### Option A --- Electron loads a hosted app

``` text
Electron desktop app
    |
    v
Chromium renderer
    |
    v
https://your-hosted-app.example
    |
    v
Next.js app/backend hosted remotely (for example, AKS)
```

-   Electron is a desktop wrapper around the hosted web app.
-   The user's computer needs network access.
-   The Next.js app and backend remain deployed on your servers.
-   Web app updates can be deployed centrally without rebuilding the
    desktop wrapper, provided the Electron-side code/runtime has not
    changed.
-   Electron runtime or main-process changes still require distributing
    an updated desktop app.

This is often the simplest approach when the web app is already deployed
and users are expected to be online.

### Option B --- Package a local Next.js server with Electron

``` text
Installed Electron app
    |
    +--> Main process
    |       |
    |       +--> Starts local Next.js server
    |
    +--> Renderer (Chromium)
            |
            +--> http://127.0.0.1:3210
                    |
                    +--> Local Next.js app and API
```

-   The Next.js standalone output and required static assets are
    packaged with the desktop app.
-   Electron starts the local server on the user's machine.
-   The renderer loads the local app through localhost.
-   The local server can handle requests without a remote web server,
    subject to the app's own dependencies and network needs.
-   Updates to the packaged Next.js app generally require a new desktop
    app distribution.

These architectures are alternatives. Do not accidentally mix a
remote-hosted frontend with assumptions that a local Next.js server is
packaged.

------------------------------------------------------------------------

## 13. A practical local project build flow

For a small exercise where Electron starts a local Next.js server:

``` text
1. Develop
   React page + Next.js API route + Electron main code

2. Test in browser
   Start Next.js development server
   Open http://localhost:3000

3. Build Next.js
   Run next build with output: "standalone"

4. Build Electron main code
   Run esbuild to produce dist-electron/main.cjs

5. Prepare packaged resources
   Copy Next standalone output
   Copy .next/static into the standalone app
   Copy public assets if the app uses them

6. Package
   Run Electron Builder for Windows

7. Install and test
   Run the generated installer
   Launch the installed desktop app
```

### Example package configuration idea

``` js
// next.config.js
module.exports = {
  output: "standalone"
};
```

The standalone server output is typically accompanied by static assets
that must also be made available in the expected locations. In
particular, copy `.next/static` into the standalone app's `.next/static`
folder and include `public` when your app uses it.

An Electron Builder configuration can package the Electron main bundle
as application files and the Next.js standalone server as extra
resources. The main process can locate packaged resources through
`process.resourcesPath`.

**Important:** Treat this as a build outline, not a complete
production-ready configuration. Check paths, environment variables,
process startup, server readiness, port conflicts, shutdown behavior,
and the exact Electron API behavior for the versions in use.

------------------------------------------------------------------------

## 14. Example request flow in the local desktop app

Suppose the React page accepts a string and the Next.js API converts it
to uppercase.

``` text
User enters text in React UI
        |
        v
Renderer sends HTTP request
POST /api/uppercase
        |
        v
Local Next.js server
        |
        v
Route handler validates input
        |
        v
Converts string to uppercase
        |
        v
Returns JSON response
        |
        v
React displays the result
```

The renderer can call a relative URL such as `/api/uppercase` when it is
loaded from the same local Next.js server. The main process is
responsible for starting and managing that server; the renderer does not
need to start it.

------------------------------------------------------------------------

## 15. Security and reliability checklist

Before distributing a real desktop app:

-   Keep `nodeIntegration` disabled in renderer windows.
-   Enable `contextIsolation`; keep renderer sandboxing enabled where
    compatible.
-   Expose only narrow, validated APIs through preload/IPC when needed.
-   Restrict navigation and new-window creation to trusted destinations.
-   Do not embed passwords, API secrets, or private credentials in
    renderer code or packaged frontend assets.
-   Validate data received by API routes and IPC handlers.
-   Handle local server startup failures, early exits, and port
    conflicts.
-   Wait for a reliable server-ready signal before loading the UI.
-   Shut down child processes cleanly when the app exits.
-   Test the installed app on a clean Windows machine.
-   Consider code signing, update strategy, logging, and crash reporting
    for production.

------------------------------------------------------------------------

## 16. Quick glossary

  -----------------------------------------------------------------------
  Term                                Remember it as
  ----------------------------------- -----------------------------------
  React                               UI library

  Next.js                             React framework with routing and
                                      server capabilities

  Node.js                             JavaScript runtime outside the
                                      browser

  V8                                  JavaScript engine

  Chromium                            Browser engine used by Electron
                                      renderers

  Electron                            Desktop app framework/runtime

  Main process                        App lifecycle and privileged
                                      desktop coordination

  Renderer process                    Chromium-based UI process

  Preload                             Controlled bridge between renderer
                                      and Electron capabilities

  IPC                                 Communication between processes

  esbuild                             Fast bundler and transformer

  Electron Builder                    Desktop packaging and installer
                                      tool

  `app.asar`                          Archive containing packaged app
                                      files

  NSIS installer                      Windows installer generated by
                                      Electron Builder

  PE                                  Windows executable file format
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 17. The key points to remember

1.  **esbuild builds JavaScript; it does not run it.**
2.  **Electron provides the desktop runtime**, including Chromium and
    Node.js components.
3.  **V8 executes JavaScript** in Node.js and Chromium contexts.
4.  **Main and renderer are separate processes** with different
    responsibilities.
5.  **Use preload + contextBridge + validated IPC** when the renderer
    needs controlled desktop capabilities.
6.  **Electron Builder packages the app** and can create the Windows
    installer.
7.  **Your JavaScript is not automatically converted into C++** during
    packaging.
8.  **A hosted Next.js app and a locally packaged Next.js server are
    different deployment designs.**
9.  **The Windows loader starts the native Electron executable; Electron
    then initializes the JavaScript and browser runtimes.**
