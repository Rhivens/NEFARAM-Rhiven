# Isolated Papyrus diagnostic compilation

## Purpose

Record the build environment used for diagnostic instrumentation, keeping original mod files untouched. This workflow is reusable for ordinary Papyrus logging and state-machine investigation.

## Local layout

    C:\JEUX\NEFARAM\
      Game Root\Papyrus Compiler\
      Game Root\Data\Source\Scripts\
      mods\Rhiven - Papyrus Compile Sources - developper\Source\Scripts\
      PapyrusBuild\IsolatedSources\SkyrimBase\
      PapyrusBuild\IsolatedSources\CompileInterfaces\
      PapyrusBuild\TestOutput\
      mods\TNTR - Rhiven Diagnostic Patch\
        Scripts\Source\Original\
        Scripts\Source\
        Scripts\

Keep an untouched source backup in Scripts\Source\Original. The diagnostic source and resulting PEX remain local; they are not distributed here.

## Compiler invocation template

Use the following generic PowerShell pattern for an independently selected diagnostic script. The source and interface folders must match the installed game and dependencies.

~~~powershell
$Root = "C:\JEUX\NEFARAM"
$Patch = "$Root\mods\TNTR - Rhiven Diagnostic Patch"
$Compiler = "$Root\Game Root\Papyrus Compiler\PapyrusCompiler.exe"
$Flags = "$Root\Game Root\Data\Source\Scripts\TESV_Papyrus_Flags.flg"
$Source = "$Patch\Scripts\Source"
$Library = "$Root\mods\Rhiven - Papyrus Compile Sources - developper\Source\Scripts"
$Base = "$Root\PapyrusBuild\IsolatedSources\SkyrimBase"
$Interfaces = "$Root\PapyrusBuild\IsolatedSources\CompileInterfaces"
$Output = "$Root\PapyrusBuild\TestOutput"
$Imports = "$Source;$Library;$Base;$Interfaces"
# Set $ScriptName to the source file selected for a diagnostic build.
& $Compiler "$Source\$ScriptName" "-f=$Flags" "-i=$Imports" "-o=$Output"
~~~

The baseline compilation of the investigated source completed with zero errors and warnings; its generated PEX was 23,941 bytes. The instrumented version included 59 additional diagnostic lines and compiled to 29,336 bytes. These sizes are historical observations, not checksums or universal expected sizes.

## MO2 and rollback

Use an independent override mod for diagnostic artifacts. Confirm the winning file in MO2 Data before launching. Use disposable saves for instrumented testing. After the test, disable the diagnostic override and restore the original logging configuration. The diagnostic override was disabled at the end of the recorded investigation; final original-PEX validation remains a separate task.

Do not mistake successful compilation for successful runtime validation.