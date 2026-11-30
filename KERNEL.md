# Fixing PCIe corrected errors (`pcie_aspm=off`)

## Symptom
On every boot, `journalctl -b` was flooded with:

```
kernel: pcieport PCIe Bus Error: severity=Corrected, type=Physical Layer
```

The system had no other visible problem, but the log spam made the system
unusable after about a minute of boot. A very similar report:
[Arch Linux forum thread](https://bbs.archlinux.org/viewtopic.php?id=271534).

## Mitigation
Disabling ASPM with a kernel parameter stopped the flood:

```
pcie_aspm=off
```

ASPM (Active State Power Management) puts PCIe links into a low-power state
when idle. Corrected errors in the physical layer can show up when a link
is marginal, and ASPM transitions tend to trigger them. Disabling ASPM hides
the symptom but does not fix the underlying cause.

## Outcome
After I replaced the GPU, the errors did not come back, even without
relying on the parameter.
This points to the old card or its slot as the likely cause, but I did not
test the old card in another machine.
