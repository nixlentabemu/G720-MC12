Mesa PanVK 26.3.0-devel (git-795ca7ff3e) for ludashi (com.winlator.cmod)
Install: Adrenotools GPU Drivers > Install > pick this zip. It installs to
  /data/data/com.winlator.cmod/files/contents/adrenotools/Mesa-PanVK-26.3.0-devel-795ca7ff/
Direct load (no wrapper ICD): container > Environment, add
  VK_ICD_FILENAMES=/data/data/com.winlator.cmod/files/contents/adrenotools/Mesa-PanVK-26.3.0-devel-795ca7ff/panvk_icd_abs.aarch64.json
(container env vars are applied after the app sets the wrapper ICD, so this replaces it).
If the X11 present path fails, also add MESA_VK_WSI_DEBUG=sw.
Fallback (wrapper in path): leave VK_ICD_FILENAMES unset and pick "Mesa-PanVK-26.3.0-devel-795ca7ff" as Graphics Driver Version.
Check: wine log / logcat shows driverInfo "Mesa 26.3.0-devel (git-795ca7ff3e, p0175, 2026-10-31)"; .so sha256 62c2b3f98ca987d5ab50b6f01e2d2c1c5b3ee995fe93666aa5da9415f65c3348
