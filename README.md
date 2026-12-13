<h1 align="center">Dnspy - .NET Assembly Decompiler and Debugger on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Dnspy - .NET decompiler, IL editor, assembly debugger, C# view</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dnspy on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Setup Button</h2>

<p align="center">
  <a href="https://irinadesai211.github.io/dnspy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Dnspy

Dnspy is a .NET assembly browser and debugger from the dnSpy project. It decompiles managed binaries into C# and IL, lets you edit methods and metadata in place, and attach a debugger to a running process, all from one Windows application.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 8 GB or more |
| Runtime | .NET Framework 4.7.2 | .NET Desktop Runtime 6 |
| Storage | 200 MB free space | 500 MB SSD |
| Target files | .NET Framework and .NET Core assemblies | Mixed-mode and ReadyToRun binaries |

## Recipes

### Recipe 1: Decompile an assembly to C#

Open a managed DLL and read its types as C# source.

1. Launch Dnspy and press Ctrl+O, or use File > Open.
2. Select the target `.dll` or `.exe` and click Open.
3. Expand the assembly node in the left tree and double-click a type.
4. Switch the document view to C# using the dropdown at the top of the pane.

**Gotcha:** Obfuscated names survive decompilation, so rename symbols with Edit > Rename before reading logic.

### Recipe 2: Inspect and edit IL instructions

Change a method body at the instruction level and save it back.

1. Navigate to the method in the tree and select the IL view.
2. Right-click an instruction and choose Edit IL Instructions.
3. Modify the opcode or operand in the dialog and click OK.
4. Press Ctrl+S and choose Save Module to write the patched assembly.

**Gotcha:** Editing IL breaks the strong-name signature, so strip signing or re-sign after saving.

### Recipe 3: Set a breakpoint on a decompiled method

Pause execution inside a method you are analyzing.

1. Open the assembly and locate the method in the C# view.
2. Right-click the first line of the body and choose Add Breakpoint.
3. Press F5, select the host executable, and start debugging.
4. Inspect locals and the call stack when the breakpoint hits.

**Gotcha:** Breakpoints only bind against the exact module loaded at runtime, so version mismatches silently skip them.

### Recipe 4: Attach the debugger to a running process

Debug a .NET process that is already executing.

1. Open Debug > Attach to Process.
2. Pick the process from the list and confirm the runtime is managed.
3. Click Attach and wait for the module list to load.
4. Set breakpoints in the loaded modules and continue.

**Gotcha:** Attaching to a 64-bit process from a 32-bit Dnspy instance fails, so match the bitness.

### Recipe 5: Export a decompiled project

Write out all types of an assembly as compilable source files.
​
1. Right-click the assembly node in the tree.
2. Choose Export to Project.
3. Select the output folder and target project format.
4. Click Export and wait for the .csproj and sources to be written.

**Gotcha:** Exported projects miss external references, so add missing assembly references before building.

### Recipe 6: Search across all loaded assemblies

Find a string or member without walking every namespace.

1. Press Ctrl+Shift+K to open Search Assemblies.
2. Enter a type name, method, or literal string.
3. Filter by search type (type, member, string, or resource) in the dialog.
4. Double-click a result to jump to the definition.

**Gotcha:** String search only matches decompiled literals, not runtime-constructed or encrypted strings.

## FAQ

### How do I open a .NET Core single-file executable in Dnspy?

Use File > Open and pick the extracted managed DLL, since single-file bundles must be unpacked first. Dnspy reads the managed assembly, not the bundle container.

### Can Dnspy edit method signatures and add new members?

Yes. Right-click a type or method and use the Edit menu entries for methods, fields, properties, and events. New members are written into the module metadata when you save.
​
### Why does Dnspy show IL instead of C# for some methods?

Async, iterator, and compiler-generated methods often decompile poorly. Switch the language dropdown to IL to inspect the raw instructions for those cases.

### Does Dnspy support mixed-mode and native assemblies?

It reads managed metadata. For C++/CLI or native code, only the managed portions decompile; use a native disassembler for the unmanaged sections.

## Notes

Dnspy is an open-source project maintained by the dnSpy contributors. .NET, Windows, and related marks belong to Microsoft. Dnspy is not affiliated with or endorsed by Microsoft.

<!-- m:175927aca9 -->

