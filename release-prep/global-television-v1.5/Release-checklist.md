# Global Television Network — v1.5 final release preparation

METROCITYCENTRE • Raymond Moriyama Collection — Series A

**Status:** RC5 v1.5 approved in game; final DAT packaging pending. This is a preparation document, not a released build.

## Frozen acceptance baseline
- 11 × 11; commercial landmark; 240 CO$$ jobs; Landmarks menu.
- §68,000 plop; §4,200 bulldoze; §0/month; power 95; water 32; flammability 35.
- 37 compiled models and 37 vehicle placements per edition; three independent flagpoles.
- Approved MCC Global Query v0.5, IID 0xB8D66F00; dynamic statistics and static §§.
- Reported audit per edition: 2,918 DBPF resources, 2,706 references, zero unresolved required resources, zero external asset dependencies, zero collisions; ZIP integrity passed. Reported gameplay approval by Donald.
- Standard SC4 views approved. 3D Camera DLL custom viewing angles unsupported. Driveways decorative; no custom through-transit paths. Do not advertise functioning transit-enabled driveways.

## Release gate
- Promote RC5 v1.5 to public v1.5; omit 1986 from public name and packages. Query footer release metadata only, if needed; do not redesign.
- Pack each lighting edition independently into a self-contained DAT (retain separate game files only if proven necessary). Do not merge MN and DN.
- Compare decoded resources before and after packing; preserve TGIs and payloads except explicitly approved metadata and regenerated DBPF bookkeeping. Verify all references again, including query resources. No copied base-game data, third-party dependency bundles or unrelated resources.
- Deliver exactly two separate ZIPs:
  - MCC-Global-Television-Network-v1.5-MaxisNite.zip
  - MCC-Global-Television-Network-v1.5-DarkNite.zip
- Only installable game data in ZIPs. No screenshots, readmes, scripts, nested archives or metadata files.
- Audit and report size, SHA-256, resource counts, exact package members, actual release date, and complete exemplar stats (including pollution, radii and garbage if defined). Report any explicit crime-related values, or note absence.
- Perform a clean in-game smoke test of the packed edition(s), including menu, night view, query and employment. Confirm no legacy files remain installed. Do not claim an unperformed test.
- Preserve approved sources, checkpoints, query template and toolchain locally; sync permitted project artifacts to GitHub without overwriting unrelated collection material or committing private paths, secrets, or unlicensed third-party content.
- Stage a draft GitHub Release with the tag global-television-v1.5 and both verified ZIP assets. Await publication authorization.
- After publication, populate and validate actual sc4pac download URLs and metadata; submit the channel entry. Confirm the two lighting selections install exclusively.
- Update website draft PR #11 with exact final download URLs, sizes, remaining stats and actual release date. Merge only when downloads are publicly reachable.
- Publish STEX listing and website announcement, using approved screenshots, when authorized.

## Reusable toolchain records
Archive query v0.5 editable artwork, UI definition, resource-ID manifest, exact generator and field map for title, address, building image, history, collection, version and live statistics. Keep query IDs unique for future buildings. Preserve the reference lot, orientation corrections, split terrain/overlay and prop architecture, LOD policy, and resumable rendering workflow. Treat alternate camera compatibility as a future separate engineering task.
