# NetObfuscator Studio

**Next-Generation .NET Obfuscator & Code Protection Suite**

> **Need a Pro / Enterprise License or Custom Integration?**  
> Contact on Telegram: **[@GenZDev786](https://t.me/GenZDev786)**

---

## Overview

**NetObfuscator Studio** is a commercial-grade **.NET Obfuscator** engineered for deep IL and metadata protection, supporting **.NET Framework 4.x** and **Modern .NET (.NET 6 / 8 / 9 / 10)** — including WPF, WinForms, Console Apps, Class Libraries, and multi-project `.sln` / `.slnx` solutions.

Unlike traditional obfuscators that break Reflection/MVVM/JSON or rely on static XOR patterns easily unpacked by decompilers, NetObfuscator Studio combines **smart auto-exclusions**, **polymorphic per-build encryption**, **O(1) cached string decryption**, and a **29-opcode IL Virtualization VM** with a modern **WPF Desktop UI**, **Headless CLI**, and **MSBuild NuGet integration**.

---

## Screenshots

### 1. Obfuscator Workspace & Protection Strength Meter
![NetObfuscator Studio - Obfuscator](assets/01_obfuscator_workspace.png)

### 2. Wildcard Exclusion Rules
![NetObfuscator Studio - Exclusion Rules](assets/02_exclusion_rules.png)

### 3. Stack Trace Decoder
![NetObfuscator Studio - Stack Trace Decoder](assets/03_stack_trace_decoder.png)

### 4. License Manager (with Blur Backdrop)
![NetObfuscator Studio - License Manager](assets/04_license_manager.png)

---

## Edition & Feature Matrix

| Feature | Free | Pro | Enterprise |
| :--- | :---: | :---: | :---: |
| **Max Assemblies / Run** | `1` | `5` | `Unlimited` |
| **Symbol Renaming (Smart Auto-Exclusion)** | Yes | Yes | Yes |
| **Metadata Stripping** | Yes | Yes | Yes |
| **Cross-Assembly Reference Sync** | — | Yes | Yes |
| **String Encryption (O(1) Cached, Polymorphic)** | — | Yes | Yes |
| **Constant Mutation (`Int32` / `Int64` / `Double`)** | — | Yes | Yes |
| **Control Flow Flattening (Basic-Block Shuffled)** | — | Yes | Yes |
| **Reference Proxy (Call Indirection)** | — | — | Yes |
| **Anti-Debug & CLR Profiler Detection** | — | — | Yes |
| **Anti-Tamper Integrity + `SuppressIldasm`** | — | — | Yes |
| **Assembly Dependency Packer** | — | — | Yes |
| **IL Virtualization (29-Opcode Bytecode VM)** | — | — | Yes |
| **Stack Trace Mapping (`*.map.json`) & Decoder** | — | — | Yes |

---

## Protection Passes

1. **Symbol Renaming (Smart Auto-Exclusion)**
   - Renames namespaces, types, methods, fields, properties, and events using `ShortAlpha`, `UnreadableUnicode`, or `HexPrefixed` naming schemes.
   - **Zero-Config Safety:** Automatically preserves `Main` entry points, constructors, P/Invoke, `virtual`/`abstract` overrides, `INotifyPropertyChanged` bindable properties (WPF/MVVM), and serialization/ORM/MVC attributes (`JsonPropertyName`, `JsonProperty`, `DataContract`, `DataMember`, `XmlElement`, `Key`, `Table`, `Column`, `ApiController`).
   - **Cross-Assembly Sync:** Automatically updates `TypeReference` and `MemberReference` tokens across all assemblies in a multi-project `.sln` run.

2. **Metadata Stripping**
   - Strips debug data entries (PDB paths), debugger attributes (`DebuggerDisplay`, `DebuggerBrowsable`, `DebuggerStepThrough`, `DebuggerHidden`), and non-public parameter names.

3. **IL Virtualization — Custom Bytecode VM (Enterprise)**
   - Compiles eligible methods (including **`for`/`while` loops, `if/else` conditional branches, comparisons, and bitwise/arithmetic operations**) into custom encrypted bytecode (`29` VM opcodes).
   - Injects a stack-based VM interpreter (`VmExec`) into `<Module>` to execute the encrypted bytecode at runtime.

4. **String Encryption — O(1) Cached & Polymorphic (Pro+)**
   - Encrypts all `ldstr` literals with per-build randomized prime multipliers and stores them in an encrypted embedded resource.
   - Uses an internal O(1) `string[]` cache so repeated calls inside tight loops have **zero decryption overhead**.

5. **Constant Mutation (`Int32` / `Int64` / `Double`) (Pro+)**
   - Obfuscates `ldc.i4`, `ldc.i8`, and `ldc.r8` (via `BitConverter.Int64BitsToDouble`) constants using randomized XOR expressions.

6. **Control Flow Flattening (Pro+)**
   - Splits linear methods at stack-depth-0 boundaries, **shuffles basic blocks**, and dispatches execution via a `switch` state machine (plus opaque-predicate `switch` prologues for branching methods).

7. **Reference Proxy (Enterprise)**
   - Routes static API calls through generated `<Module>` proxy stubs to hide direct call targets.

8. **Anti-Debug & CLR Profiler Anti-Dump (Enterprise)**
   - Checks `Debugger.IsAttached`, `Debugger.IsLogging()`, and environment hooks (`COR_ENABLE_PROFILING`, `CORECLR_ENABLE_PROFILING`, `DOTNET_STARTUP_HOOKS`) used by IL memory dumpers.

9. **Anti-Tamper Integrity (Enterprise)**
   - Embeds a runtime integrity seal verified at module initialization and injects `[SuppressIldasm]`.

10. **Assembly Dependency Packer (Enterprise)**
    - Compresses (`DeflateStream`) and encrypts non-framework dependent `.dll` files into embedded resources and resolves them from memory via `AppDomain.CurrentDomain.AssemblyResolve`.

---

## Key Features & Usability

* **Pre-Flight Safety Analyzer:** Scans assemblies before obfuscation and logs `[SAFETY]` warnings for `Type.GetType`, `Activator.CreateInstance`, `JsonSerializer`, `JsonConvert`, and public library APIs.
* **Full Solution (`.sln` / `.slnx` / `.csproj`) Support:** Drop a solution file to obfuscate all built projects together and copy all dependencies + native subfolders (`x64`/`x86`) into an `Obfuscated/` folder at the solution location.
* **Desktop UI (`NetObfuscator.UI`):**
  - 4 live-switchable themes: `ObsidianCyber`, `StudioMinimal`, `TitaniumViolet`, and `StudioLight`.
  - Live **Protection Strength** meter (`0–100%`), **Exclusion Rules** editor (`*` / `?` wildcards), **Project Save/Load (`*.obfproj`)**, and **Stack Trace Decoder** (`*.map.json`).

---

## CLI & MSBuild Automation

### Headless CLI (`NetObfuscator.Tool`)
```powershell
# Install as .NET global tool
dotnet tool install --global NetObfuscator.Tool

# Obfuscate a solution or assembly
netobfuscator --input MySolution.sln --preset Enterprise --naming HexPrefixed --license-code "YOUR-LICENSE-KEY"

# Obfuscate using a saved .obfproj config
netobfuscator --project myconfig.obfproj --license-code "YOUR-LICENSE-KEY"

# Decode a production crash stack trace
netobfuscator --decode-map ./Obfuscated/MyApp.dll.map.json --stacktrace ./crash.txt
```

### MSBuild Integration (`NetObfuscator.MSBuild`)
Add to your `.csproj` to automatically obfuscate `Release` builds:
```xml
<PackageReference Include="NetObfuscator.MSBuild" Version="1.0.0" PrivateAssets="all" />
<PropertyGroup>
  <NetObfuscatorEnabled>true</NetObfuscatorEnabled>
  <NetObfuscatorPreset>Enterprise</NetObfuscatorPreset>
  <NetObfuscatorLicenseCode>$(NETOBFUSCATOR_LICENSE)</NetObfuscatorLicenseCode>
</PropertyGroup>
```

---

## Licensing & Contact

For **Pro** or **Enterprise** license keys, bulk/team seats, or custom integration support:

* **Telegram:** **[@GenZDev786](https://t.me/GenZDev786)**
