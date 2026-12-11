# M.2 NGFF to SATA Adapter: Quick Compatibility Guide

An M.2 NGFF to SATA adapter passes a **SATA** signal through a different connector.
It does **not** translate protocols, so NVMe/PCIe SSDs will not work in SATA-only adapters.

## Checklist
- [ ] SSD model number confirms **SATA** (not NVMe/PCIe)
- [ ] Key type matches the adapter's spec (B-key vs B+M-key)
- [ ] Length matches (2230 / 2242 / 2260 / 2280)
- [ ] Adapter type fits your goal (2.5" replacement, open-frame bench board, USB enclosure)
- [ ] Backup plan before initialising or formatting any drive

## Speed
SATA III is 6 Gbit/s, roughly a 600 MB/s ceiling. Many SATA SSDs reach about
500-560 MB/s sequential (typical, not guaranteed). The adapter adds no speed boost.

## Not detected?
Verify SATA compatibility, reseat connections and power, check Disk Management,
and confirm the host's SATA generation. Don't format a drive that holds needed data.

Full guide: https://ssdguides.com/m-2-ngff-to-sata-adapter/
