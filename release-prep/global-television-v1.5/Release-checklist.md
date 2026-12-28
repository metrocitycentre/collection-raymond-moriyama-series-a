# Global Television Network — v1.5 release checklist

METROCITYCENTRE • Raymond Moriyama Collection — Series A

**Release date:** December 28, 2026. DAT-packed GitHub release published by Donald; DarkNite packed edition passed his in-game check. MaxisNite passed technical validation but has not received a separate packed in-game test. STEX publication and sc4pac indexing are pending.

## Frozen release
- 11 × 11, ploppable commercial landmark, 240 CO$$ jobs, Landmarks menu; item order 0.
- §68,000 plop; §4,200 bulldoze; §0/month; power 95; water 32; flammability 35.
- 37 compiled models, 37 vehicle placements, three independent flagpoles.
- Approved MCC Global Query v0.5, IID 0xB8D66F00; live statistics and static §§.
- Each edition: 2,918 DBPF resources, 2,706 references, zero unresolved required resources, zero external building asset dependencies and zero collisions; ZIP integrity met.
- Standard SC4 views approved. Arbitrary 3D Camera DLL angles unsupported. Driveways decorative; no custom through-transit paths.
- Original GitHub release: https://github.com/metrocitycentre/collection-raymond-moriyama-series-a/releases/tag/global-television-v1.5
- Original release ZIPs remain unchanged; retain their verified checksums and do not add metadata to those archives.

## STEX and sc4pac
- Use [MCC-Global-Television-STEX.html](MCC-Global-Television-STEX.html) as the rendered rich-text description; manually insert existing branded header and footer.
- On one STEX file page titled Global Television Network, version 1.5, commercial descriptor, upload both separate editions with exact variant markers:
  - MCC-Global-Television-Network-v1.5 (MN).zip: original MaxisNite DAT plus [metadata.yaml](metadata.yaml) at the archive root.
  - MCC-Global-Television-Network-v1.5 (DN).zip: original DarkNite DAT only.
- Neither archive should include any other assets, readme, images, scripts or nested ZIPs. STEX metadata is not a game file.
- Upload selected screenshots to the STEX screenshot gallery so sc4pac can discover them.
- The Simtropolis channel importer generates group, assets, description, gallery and night-mode variants. Expected package: metrocitycentre:global-television-network; subfolder: 300-commercial. Do not manually list simfox:day-and-nite-mod, which is handled by the importer for DarkNite.
- Follow https://github.com/Simtropolis-Community/simtropolis-channel/blob/main/docs/adding-via-stex.md. After publication, check the Simtropolis channel at https://sc4pac.simtropolis.com/ and confirm the two variants install exclusively. If indexing fails, inspect the channel's automation/maintainer guidance rather than duplicating the listing.
- Confirm website deployment and STEX link after publication.

## Reusable toolchain records
Archive query v0.5 editable artwork, UI definition, resource-ID manifest, exact generator and field map for title, address, building image, history, collection, version and live statistics. Keep query IDs unique for future buildings. Preserve the reference lot, orientation corrections, split terrain/overlay and prop architecture, LOD policy, and resumable rendering workflow. Treat alternate camera compatibility as a future separate engineering task.
