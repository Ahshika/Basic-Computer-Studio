# Third-party HDL tools bundled with Basic Computer Studio

The Hardware tab runs these programs. They are **unmodified** copies, installed in `tools\` next to the IDE,
and are used only as separate programs (the IDE starts them as processes; it does not link to them).

| Component | Version bundled | License | License text included | Source code |
|---|---|---|---|---|
| Yosys (`yosys.exe`) | 0.71+140 (git 0aea618d4) | ISC | yes: `oss-cad-suite\license\LICENSE.yosys` | https://github.com/YosysHQ/yosys |
| Icarus Verilog (`iverilog.exe`, `vvp.exe`, `libvvp-1.dll`, `lib\ivl\*`) | 14.0 (devel) s20260301-1296-ga2f4a3ac1 | GPL-2.0-or-later | yes: `oss-cad-suite\license\LICENSE.iverilog` | https://github.com/steveicarus/iverilog |
| Build of the two above | OSS CAD Suite 2026-11-29 (`VERSION` 20261129) | — | — | https://github.com/YosysHQ/oss-cad-suite-build |
| GHDL (`ghdl.exe`, `libghdl-6_1_0.dll`, VHDL libraries in `ghdl\lib\ghdl`) | 6.1.0 (mcode, UCRT64) | GPL-2.0-or-later | no (not shipped in the GHDL package) | https://github.com/ghdl/ghdl |
| GCC runtime (`libgcc_s_seh-1.dll`, `libstdc++-6.dll`, `libgnat-16.dll`) | as shipped by the packages above | GPL-3.0 with the GCC Runtime Library Exception | no | https://gcc.gnu.org |
| mingw-w64 winpthreads (`libwinpthread-1.dll`) | as shipped | MIT-style (mingw-w64) | no | https://www.mingw-w64.org |
| GNU Readline (`libreadline8.dll`) | as shipped | GPL-3.0-or-later | no | https://tiswww.case.edu/php/chet/readline/rltop.html |
| termcap (`libtermcap-0.dll`) | as shipped | not verified from the package | no | built by OSS CAD Suite (see its build repository) |
| Tcl (`tcl86.dll`) | 8.6 | Tcl/Tk license (BSD-style) | no | https://www.tcl-lang.org |
| zlib (`zlib1.dll`, `libz-1.dll`) | as shipped | zlib license | no | https://zlib.net |
| bzip2 (`libbz2-1.dll`) | as shipped | bzip2 license (BSD-style) | no | https://sourceware.org/bzip2/ |
| libffi (`libffi-8.dll`) | as shipped | MIT | no | https://github.com/libffi/libffi |

"License text included: no" means the upstream package that provided the file did not ship the text; the license
named in the table is the one published by that project. The complete source code of every component is
available at the links above. Basic Computer Studio itself does not modify, patch or embed these programs.
