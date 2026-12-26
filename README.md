# HatchIslandBerth

[配布ZIPをダウンロード](./HatchIslandBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline CAD-to-GIS authoring preflight for a strict family of **solid DXF HATCH
island styles**. A hatch may contain deeply nested loops or an Outer/Ignore
style that disables some inner loops. A downstream geometry importer can
retain all paths regardless of style and misinterpret nested islands as holes.
This tool exposes the effective painted area and emits each connected painted
component as its own Normal solid HATCH, with one exterior and only its
immediate holes.

日本語（配布ZIP内: `README.ja.md`） · Overview PDF（配布ZIP内: `overview.pdf`） · Primary references（配布ZIP内: `SOURCES.md`）

## Start

Python 3.10+ and locally available ezdxf 1.4.5 (not bundled). No network,
account, paid API or remote services. Extract the project and run:

```sh
python3 hatchisland.py release-data/examples/case-00.json my-output
```

Four files in a **new** directory:

- source.dxf — authored representation, specified styles and orientations.
- normalized.dxf — removes inactive paths and uses style Normal, keeping
  each original hatch as one entity. Useful for comparison, not assured
  GIS-valid if nested islands/multiple roots remain.
- split.dxf — only active boundaries, one independent HATCH for each
  even-depth exterior and its direct odd-depth holes, style Normal. Same
  layer and ACI color as that source hatch. This is the recommended
  import candidate for the tested GIS workflow.
- report.json — every path's rectangle, parent/depth, original orientation,
  path flag, active/discarded status, protected state, components and exact
  area; SHA-256 and byte size of each DXF.

Exit 0 means the bounded geometry profile passes; 2 means HOLD. No arbitrary
existing DXF import. Original recipes and output directories are never
overwritten. I/O failure can leave a partial output folder; don't use it.

### Actual drawing review

With local ezdxf, Pillow, NumPy and Inkscape installed:

```sh
python3 review_render.py my-output my-render
```

Checks the DXF hashes, reads the actual files using ezdxf, renders the solid
hatches to SVG via ezdxf's drawing backend and rasterizes with actual
Inkscape into a common 512×512 canvas. Compares candidate RGB against source
and the independent ideal point-coverage image. Exit 0 means both candidates
match the rendered source, 3 means visual differences, 2 means incomplete.
This is an explicit DXF→ezdxf SVG→Inkscape adapter, not direct Inkscape DXF
import. Only run on trusted generated DXFs; no untrusted-file sandbox.

### Actual GIS review

With a Python interpreter that imports both osgeo and qgis (e.g. system Python
in tested Linux QGIS installation), run:

```sh
QT_QPA_PLATFORM=offscreen /usr/bin/python3 review_gis.py release-data/examples/case-00.json my-output
```

On Linux, a private writable QGIS_CUSTOM_CONFIG_PATH and XDG_RUNTIME_DIR
may be needed in headless use; see tests/verify_release.sh. On desktop use
the compatible QGIS Python interpreter. Direct DXF reads through GDAL/OGR and
QGIS OGR provider measure validity, area, and independent elementary-cell
membership. The checker verifies split validity, exact area and membership;
it also exposes the earlier representations' deficiencies. Invalid feature
areas are only reported as raw importer values (not valid physical areas);
invalid layers are not used for point-membership testing. QGIS uses the same
OGR driver family, so those two reads are not independent GIS engine
implementations. It still verifies the actual QGIS consumer workflow.
Exit 0 = split approved, 3 = split mismatch, 2 = unable to verify.

## Recipe limits

Root: exactly {"profile":"hatchisland-1","hatches":[...]}.
1–8 hatches; each {key,color,style,loops}; color is ACI 1..6;
style 0 (Normal), 1 (Outer), or 2 (Ignore). Each hatch has 1–64 loops;
at most 160 total. Each loop has exactly {key, rect, orientation, protected}.
rect = [xmin,ymin,xmax,ymax] with integer points in [0,256] mm, strictly
positive dimensions. orientation is "cw" or "ccw"; protected is Boolean.
All keys are ASCII letter followed by up to 31 ASCII alphanumeric,
underscore or hyphen characters, distinct within their scopes. Loops must
be strictly nested with clearance or strictly separated; no touches,
coincidence, partial overlaps, crossing, or curved paths. Disjoint roots
across hatches are required. The source is generated in parent-before-child
order with canonical boundary flags: External for depth 0, Outermost for
depth 1, Default for deeper loops, plus the polyline bit. The prescribed
source orientation is retained. Source handles are not meaningful IDs
across the generated variants; layer H_<hatch-key> identifies each group.
A protected loop that the chosen style would ignore causes whole-job HOLD,
rather than silently deleting user protection.

Example case-00 shows three identical depth-5 ring stacks with Normal,
Outer and Ignore. Case-01 branches into multiple holes and islands.
Case-02 has multiple disjoint roots. Case-03 has protected active loops.
Held cases include touching/crossing and requested protection of an ignored
boundary.

## Mathematical profile and implementation

Containment depth is the number of strict containing rectangles. The
generated, canonical-flag source follows the documented island semantics:
Normal selects all loops (odd coverage), Outer selects root plus immediate
holes (outer ring only), Ignore selects roots (entire exterior). Active
even-depth loops become component exteriors; active direct children become
holes. This yields an exact nonoverlapping partition of the painted open
set for the strictly laminar family. All original active rectangle
boundaries are retained precisely, normalized outer CCW/hole CW orientation.
The source retains its authored orientation; inactive loops are recorded in
the report and the source file, not added to the split file. Geometric set
and layer color are preserved, not entity count, handles, associative data,
or exact original file bytes. New DXF R2000, units mm, non-associative
solid fills, default OCS, z=0.

Existing CAD hatch creation and GIS importers perform useful tasks. This
helper addresses their demonstrated semantic mismatch; no general DXF
repair or existing-app superiority claimed.

## Evidence

- 31 direct CLI cases, 28 accepted and 3 HOLD. 66 source hatch entities,
  363 boundaries, 217 active retained and 146 ignored by style; 62 protected
  boundaries kept. 132 split filled components, aggregate exact area
  476,704 mm² across synthetic documents.
- Independent 671 generated plan cases: 1,676 hatches, 3,165 components,
  154,786 elementary-cell comparisons, 5,315 active and 3,893 ignored
  loops, 1,805 protected loops. Additional 13 invalid actual CLI cases.
  Independent DXF readback of 84 files / 264 entities / 797 paths and
  17,916 exact elementary-cell membership checks.
- Actual GDAL 3.10.3 and QGIS 3.40.6: source 58 invalid features out of 66,
  only 6/66 hatch layers passing the complete check. Normalized still
  32 invalid features, 34/66 passing. Split **132 valid polygon features**,
  all 66 layers' exact areas correct, 5,972 tested cell centers correct;
  both readers agree. Faulty split omitting an active hole produces an
  8,464 mm² area error and 9 incorrect sample memberships, detected by both.
- Actual ezdxf 1.4.5 SVG backend + Inkscape 1.4 rendering:
  28 × 512×512 = 7,340,032 RGB pixel positions per variant.
  Source, normalized, split and independent ideal point coverage each match
  exactly for these fixtures. Intentional missing hole changes 33,856 positions.
- Files: release-data/oracle.json, gis.json, native-render/summary.json,
  native-render/native-contact.png, demo-gis.json and demo-render/
  plus generated DXFs, SVGs and PNGs. See SOURCES.md for the official GDAL
  HATCH fill-style limitation.

```sh
bash tests/verify_release.sh fresh-verification
```

Runs authoring, independent oracle, exact DXF readback, both actual GIS readers,
actual Inkscape adapter, negative controls and user-facing CLIs. Compares
re-generated deliverable bytes under the tested environment. No downloads.
Requires QGIS-compatible system Python plus the separately installed author's
Python ezdxf/Pillow/NumPy and Inkscape. QGIS offscreen may emit harmless
environment-specific diagnostic text.

## Non-goals

No arbitrary existing DXF import, arbitrary polygon, arcs, splines, touching,
overlapping or coincident loops, raw flag combinations, associativity, nested
fill objects, gradients or hatch patterns, varying extrusion, 3D, floating
tolerance healing, coordinate transforms, AutoCAD native verification,
printing, production drawing certification or other CAD/GIS versions.
Do not infer validation outside this family. No claim that the split has fewer
entities (it can increase count); it makes effective fill semantically explicit.
Original source/docs/synthetic assets MIT; external tools keep their licenses.
