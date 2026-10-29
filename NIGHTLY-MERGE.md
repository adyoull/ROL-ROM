# Merging RISC OS Open's nightly into the Linux port (work in progress)

Upstream: RISC OS Open's IOMDHALDev source tarball, 5.31, built 2026-10-29 00:32
(src-iomd-dev.5.31.tar.bz2). Port: Timothy Baldwin's Linux2 (1234a4b, Dec 2022).

How: for each file that differs, the upstream version the port started from
(the base) was rebuilt by reverse-applying Baldwin's own commits to it
(his "Merge with RISC OS Open"/CVS import commits excluded), then a three-way
merge (git merge-file) of port, base and upstream.

- theirs: 1014
- merged-clean: 112
- added-upstream: 173
- conflict: 40
- nobase: 73

theirs = the port hadn't changed the file: upstream's version taken.
merged-clean = both changed it, merged without conflicts.
conflict = still has <<<<<<< port / ======= / >>>>>>> rool markers.
nobase = the base couldn't be rebuilt; the port's version is left as it was.
Files only in the port are all kept.

## Still to do
1. The conflicts (mostly the Kernel), keeping the port's PVOps (SEI/CLI,
   pvMSR/pvMRS) where upstream now writes MSR/MRS directly.
2. The files without a base.
3. Upstream code merged cleanly that now uses MSR CPSR_c/MRS SPSR directly
   in the Kernel and modules: it needs the PVOps macros for Linux.
4. Build on a Raspberry Pi with the DDE (BuildROM), test.

## Conflicting files
RiscOS/BuildSys/GNUmakefiles/CModule
RiscOS/Env/!Common,feb
RiscOS/Sources/Desktop/Pinboard/VersionASM
RiscOS/Sources/Desktop/Pinboard/VersionNum
RiscOS/Sources/Desktop/Wimp/s/Wimp03
RiscOS/Sources/FileSys/FSLock/Makefile
RiscOS/Sources/FileSys/FileSwitch/hdr/LowFSI
RiscOS/Sources/FileSys/FileSwitch/s/OSFind
RiscOS/Sources/Internat/IntKey/Makefile
RiscOS/Sources/Internat/Messages/Utils/c/ScanRes
RiscOS/Sources/Kernel/Makefile
RiscOS/Sources/Kernel/hdr/PublicWS
RiscOS/Sources/Kernel/s/Arthur3
RiscOS/Sources/Kernel/s/GetAll
RiscOS/Sources/Kernel/s/HeapMan
RiscOS/Sources/Kernel/s/Kernel
RiscOS/Sources/Kernel/s/LongDesc
RiscOS/Sources/Kernel/s/Middle
RiscOS/Sources/Kernel/s/ModHand
RiscOS/Sources/Kernel/s/NewIRQs
RiscOS/Sources/Kernel/s/NewReset
RiscOS/Sources/Kernel/s/PMF/i2cutils
RiscOS/Sources/Kernel/s/PMF/key
RiscOS/Sources/Kernel/s/PMF/osbyte
RiscOS/Sources/Kernel/s/PMF/oseven
RiscOS/Sources/Kernel/s/PMF/osinit
RiscOS/Sources/Kernel/s/TickEvents
RiscOS/Sources/Kernel/s/VMSAv6Long
RiscOS/Sources/Kernel/s/vdu/vducursoft
RiscOS/Sources/Kernel/s/vdu/vduswis
RiscOS/Sources/Kernel/s/vdu/vduwrch
RiscOS/Sources/Lib/UnicodeLib/Makefile
RiscOS/Sources/Programmer/BASIC/s/Basic
RiscOS/Sources/Programmer/HdrSrc/hdr/CPU/Generic32
RiscOS/Sources/Toolbox/ToolboxLib/Makefile
RiscOS/Sources/Toolbox/ToolboxLib/toolboxlib/!Mk,fd7
RiscOS/Sources/Toolbox/ToolboxLib/toolboxlib/Makefile
RiscOS/Sources/Toolbox/tboxlib/Makefile
RiscOS/Sources/Video/Render/Colours/Makefile
RiscOS/Sources/Video/Render/Super/Makefile

## Files without a base
RiscOS/BuildSys/Components/ROOL/IOMD32
RiscOS/BuildSys/GNUmakefiles/AAsmModule
RiscOS/BuildSys/GNUmakefiles/AppLibs
RiscOS/BuildSys/GNUmakefiles/CApp
RiscOS/BuildSys/GNUmakefiles/ModuleLibs
RiscOS/BuildSys/GNUmakefiles/StdRules
RiscOS/BuildSys/GNUmakefiles/StdTools
RiscOS/BuildSys/Makefiles/AAsmModule
RiscOS/BuildSys/Makefiles/AppLibs
RiscOS/BuildSys/Makefiles/CApp
RiscOS/BuildSys/Makefiles/CModule
RiscOS/BuildSys/Makefiles/ModuleLibs
RiscOS/BuildSys/Makefiles/StdRules
RiscOS/BuildSys/VersionNum
RiscOS/Library/InstallTools,fd7
RiscOS/Sources/Apps/Draw/Test/FontTest3,fd1
RiscOS/Sources/Apps/Draw/Test/TestPDriv+,fd1
RiscOS/Sources/Apps/Draw/Test/fonttest,fd1
RiscOS/Sources/Apps/Draw/Test/fonttest2,fd1
RiscOS/Sources/Apps/EditApp/Makefile
RiscOS/Sources/Apps/Paint/Test/CTransTest,fd1
RiscOS/Sources/Apps/Paint/Test/FloodTest,fd1
RiscOS/Sources/Apps/Paint/Test/GenTab,fd1
RiscOS/Sources/Apps/Paint/Test/InsColTest,fd1
RiscOS/Sources/Apps/Paint/Test/InsertTest,fd1
RiscOS/Sources/Apps/Paint/Test/SelTab2,fd1
RiscOS/Sources/Apps/Paint/Test/SelTab3,fd1
RiscOS/Sources/Apps/Paint/Test/SelTab4,fd1
RiscOS/Sources/Apps/Paint/Test/TSumner/SizeChTes2,fd1
RiscOS/Sources/Apps/Paint/Test/TSumner/SizeChTest,fd1
RiscOS/Sources/Apps/Paint/Test/TestInsCol,fd1
RiscOS/Sources/Desktop/Filer/VersionASM
RiscOS/Sources/Desktop/Filer/VersionNum
RiscOS/Sources/Desktop/FilerAct/Makefile
RiscOS/Sources/Desktop/ShellCLI/Makefile
RiscOS/Sources/Desktop/Wimp/VersionASM
RiscOS/Sources/Desktop/Wimp/VersionNum
RiscOS/Sources/Desktop/WindowScroll/Makefile
RiscOS/Sources/Desktop/WindowScroll/Resources/UK/Messages
RiscOS/Sources/Desktop/WindowScroll/VersionNum
RiscOS/Sources/Desktop/WindowScroll/c/cmodule
RiscOS/Sources/FileSys/FSLock/scrambler.mk
RiscOS/Sources/FileSys/FileSwitch/Makefile
RiscOS/Sources/FileSys/FileSwitch/VersionASM
RiscOS/Sources/FileSys/FileSwitch/VersionNum
RiscOS/Sources/HWSupport/ATA/SATADriver/Makefile
RiscOS/Sources/HWSupport/FPASC/VersionASM
RiscOS/Sources/HWSupport/FPASC/VersionNum
RiscOS/Sources/Internat/IntKey/keygen.mk
RiscOS/Sources/Kernel/VersionASM
RiscOS/Sources/Kernel/VersionNum
RiscOS/Sources/Kernel/hdr/KernelWS
RiscOS/Sources/Kernel/hdr/OSMem
RiscOS/Sources/Kernel/hdr/Options
RiscOS/Sources/Kernel/s/ChangeDyn
RiscOS/Sources/Kernel/s/HAL
RiscOS/Sources/Kernel/s/MemInfo
RiscOS/Sources/Kernel/s/SysComms
RiscOS/Sources/Lib/OSLib/Makefile
RiscOS/Sources/Lib/RISC_OSLib/Makefile
RiscOS/Sources/Lib/RISC_OSLib/clib/s/cl_stub
RiscOS/Sources/Lib/UnicodeLib/mkunictype.mk
RiscOS/Sources/Programmer/BASIC/s/ModHead
RiscOS/Sources/Programmer/BootCmds/VersionNum
RiscOS/Sources/Programmer/HdrSrc/VersionNum
RiscOS/Sources/Programmer/HdrSrc/hdr/Macros
RiscOS/Sources/SystemRes/InetRes/Makefile
RiscOS/Sources/SystemRes/InetRes/Sources/utils/Makefile
RiscOS/Sources/Video/Render/Colours/MkTables/maketables.mk
RiscOS/Sources/Video/Render/CompressPNG/Makefile
RiscOS/Sources/Video/Render/CompressPNG/VersionNum
RiscOS/Sources/Video/Render/SprExtend/util.mk
RiscOS/Sources/Video/Render/Super/matrix.mk
