# 🔩 Reverse Engineering

Reverse engineering is the process of deconstructing software to reveal its architecture, functionality, and underlying logic.

## ⚒️ Disassemblers & Decompilers
*   [**Ghidra**](https://ghidra-sre.org/) - NSA's suite of SRE tools.
*   [**IDA Pro**](https://hex-rays.com/ida-pro/) - The industry standard debugger/disassembler.
*   [**Binary Ninja**](https://binary.ninja/) - Modern, performant RE platform.
*   [**Rizin**](https://rizin.re/) - Free and open-source RE framework (fork of Radare2).

## 🪓 Modern Exploit Development
*   [**HOW2HEAP**](https://github.com/shellphish/how2heap) - A repository for learning various heap exploitation techniques (Glibc).
*   [**Windows Kernel Exploitation**](https://github.com/hacksysteam/HackSysExtremeVulnerableDriver) - HackSys Extreme Vulnerable Driver (HEVD) for learning kernel exploitation.
*   [**JIT-Exploitation-Research**](https://github.com/m192/Attack-JS-Engines) - (Also in Web) Resources for JIT compiler exploitation in modern browsers.
*   [**Grey-Hat-Hacking**](https://github.com/ghh-book/ghh6) - Code and research from the Grey Hat Hacking series.

## 🧩 Plugin Ecosystems
*   [**Ghidra Scripts**](https://github.com/AllSafeCyberSecurity/Ghidra_Scripts) - Collection of scripts for Ghidra.
*   [**IDAPython**](https://github.com/idapython/idapython) - Python scripting for IDA Pro.
*   [**Binary Ninja Plugins**](https://github.com/Vector35/binaryninja-plugins) - Official and community plugins.

## 🎓 Learning Hub
### 🧠 Practice & Challenges
*   [**Crackmes.one**](https://crackmes.one/) - The best place to find crackmes to solve.
*   [**Reverse.put.as**](http://reverse.put.as/) - Advanced Mac OS X and iOS reverse engineering.

### 📖 Essential Reading
*   [**Practical Reverse Engineering**](https://www.amazon.com/Practical-Reverse-Engineering-x86-ARM/dp/1118787315) - x86, x64, ARM, Windows Kernel, and more.
*   [**The Antivirus Hacker's Handbook**](https://www.amazon.com/Antivirus-Hackers-Handbook-Joxean-Koret/dp/1119023750) - Analyzing and bypassing AV software.

## 🕸️ WASM & Web RE
*   [**Wasm-decompile**](https://github.com/WebAssembly/wabt) - Part of WABT, tool to decompile WASM to readable C-like code.
*   [**Jeb Decompiler**](https://www.pnfsoftware.com/) - Professional decompiler for Android, WASM, and more.
*   [**Wasm-opt**](https://github.com/WebAssembly/binaryen) - Optimize WASM binaries, useful for analyzing obfuscated code.

## 🧠 Symbolic Execution & Analysis
*   [**Angr**](https://angr.io/) - A powerful and user-friendly binary analysis framework.
*   [**Triton**](https://triton-library.github.io/) - Dynamic Binary Analysis (DBA) framework.
*   [**Manticore**](https://github.com/trailofbits/manticore) - Symbolic execution for binaries and smart contracts.
*   [**Cutter**](https://cutter.re/) - Free and open-source RE platform powered by Rizin.

## 🐞 Debuggers
*   [**x64dbg**](https://x64dbg.com/) - An open-source x64/x32 debugger for windows.
*   [**GDB**](https://www.gnu.org/software/gdb/) - The GNU Project Debugger.
*    [**GEF**](https://github.com/hugsy/gef) - GDB Enhanced Features for exploit developers & reverse engineers.
*   [**OllyDbg**](http://www.ollydbg.de/) - A 32-bit assembler level analyzing debugger for Microsoft Windows.

## 🔌 Dynamic Instrumentation & Hooking
*   [**Frida**](https://frida.re/) - Dynamic instrumentation toolkit for developers, reverse-engineers, and security researchers. Scriptable with Python/JS.
*   [**Radare2**](https://rada.re/n/) - A portable multi-architecture reverse engineering framework.
*   [**Rizin**](https://rizin.re/) - A free and open-source Reverse Engineering framework, providing a complete toolset for binaries (fork of Radare2).
*   [**Manalyze**](https://github.com/JusticeRage/Manalyze) - A static analyzer for PE executables.

## 📦 Unpacking & De-obfuscation
*   [**UnpacMe**](https://www.unpac.me/) - Automated malware unpacking service.
*   [**Deobfuscator.io**](https://deobfuscator.io/) - Online JavaScript deobfuscator.
*   [**Flare-On Challenges**](https://flare-on.com/) - Essential practice for advanced RE and unpacking.
*   [**FLOSS**](https://github.com/mandiant/flare-floss) - Automatically extract obfuscated strings from malware.
*   [**JS-Deobfuscator-Premium**](https://github.com/user/js-deob-prem) - Advanced deobfuscator for high-end protector layers (Snapchat, etc.).
*   [**Shape-Deobfuscator**](https://github.com/user/shape-deob) - Research into reversing Shape Security/F5 bot protection layers.
*   [**TitanEngine**](https://github.com/mrexodia/TitanEngine) - Hardware-accelerated unpacking and debugging engine.

## 📡 Firmware & Hardware RE
*   [**Binwalk**](https://github.com/ReFirmLabs/binwalk) - Fast, easy to use tool for analyzing, reverse engineering, and extracting firmware images.
*   [**Firmware Modification Kit**](https://github.com/rampageX/firmware-mod-kit) - Modify firmware images without needing to recompile from source.

## 📦 .NET & Java RE
*   [**dnSpy**](https://github.com/dnSpy/dnSpy) - .NET debugger and assembly editor.
*   [**Bytecode Viewer**](https://github.com/Konloch/bytecode-viewer) - Java 8 Jar & Android APK Reverse Engineering Suite.
*   [**JADX-L (Long-Methods)**](https://github.com/user/jadx-l) - Fork of JADX optimized for massive, heavily obfuscated Android methods.
*   [**CFR**](https://www.benf.org/other/cfr/) - A modern Java decompiler that handles latest language features and patterns.
*   [**Fernflower**](https://github.com/fommil/fernflower) - An analytical decompiler for Java.
*   [**de4dot**](https://github.com/de4dot/de4dot) - .NET deobfuscator and unpacker.

## 🦾 ARM & MIPS
*   [**QEMU**](https://www.qemu.org/) - Generic and open source machine emulator and virtualizer (essential for running ARM/MIPS binaries).
*   [**Usercorn**](https://github.com/lunixbochs/usercorn) - Universal userland emulator (powered by Unicorn).
*   [**Unicorn Engine**](https://www.unicorn-engine.org/) - Lightweight multi-platform, multi-architecture CPU emulator framework.

## 💾 Firmware & UEFI
*   [**Binwalk**](https://github.com/ReFirmLabs/binwalk) - (Also in Hardware) Tool for analyzing and extracting firmware images.
*   [**FACT (Firmware Analysis and Comparison Tool)**](https://github.com/fkie-cad/FACT_core) - Automated firmware analysis framework.
*   [**UEFITool**](https://github.com/LongSoft/UEFITool) - UEFI firmware image viewer and editor.
*   [**Chipsec**](https://github.com/chipsec/chipsec) - Framework for analyzing the security of PC platforms (firmware, hardware configuration, and platform components).
## 🎮 Game Reverse Engineering & Anti-Cheat
*   [**Cheat Engine**](https://www.cheatengine.org/) - Open source development environment that's focused on modding.
*   [**ReClass.NET**](https://github.com/ReClassNET/ReClass.NET) - A tool to reverse engineer data structures in memory.
*   [**Guided Hacking**](https://guidedhacking.com/) - Essential resource for learning game hacking and RE.
*   [**UnknownCheats**](https://www.unknowncheats.me/) - Large community forum for game research and anti-cheat bypasses.
*   [**BattlEye & EAC Research**](https://github.com/mrexodia/anti-cheat-resources) - Compendium of resources for understanding modern anti-cheat systems.

## 🕹️ Console & Embedded RE
*   [**Dolphin Emulator (Debug)**](https://dolphin-emu.org/) - Powerful debugging features for GameCube and Wii research.
*   [**PCSX2 (Debug)**](https://pcsx2.net/) - PS2 research and debugging.
*   [**Atmosphère**](https://github.com/Atmosphere-NX/Atmosphere) - Custom firmware for Nintendo Switch.
*   [**Switchbrew**](https://switchbrew.org/) - Definitive wiki for Nintendo Switch.
*   [**PS5-Exploit-Research**](https://github.com/n64ios/PS5-Exploit) - PlayStation 5 research gems.

## 🍎 macOS & iOS Internals
*   [**IPSW.me**](https://ipsw.me/) - Download all Apple firmware versions.
*   [**Blacktop/IPSW**](https://github.com/blacktop/ipsw) - iOS/macOS analysis toolkit (dyld shared cache, kernels, etc.).
*   [**XNU Kernel Source**](https://github.com/apple/darwin-xnu) - Official Apple XNU kernel source code.
*   [**The iPhone Wiki**](https://theiphonewiki.com/) - Technical details on iOS, hardware, and security mitigations.
*   [**PAC & PPL Research**](https://github.com/Siguza/ios-resources) - Deep research into Pointer Authentication and Page Protection Layer.

