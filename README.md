# RingWindingReceipt v1.0

[配布ZIPをダウンロード](./RingWindingReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Free, offline CLI to review and repair the ring winding of explicitly paired classic 2-D Polygon shapefile records while preserving every candidate byte outside the approved ring reversal ranges. No topology inference beyond simple disjoint/nested planar rings, no attribute editing, no coordinate transformation.

## Why

Shapefile and GeoJSON use opposite exterior/interior ring winding conventions. The ESRI Shapefile technical description requires clockwise exterior rings and counterclockwise holes. RFC 7946 GeoJSON specifies counterclockwise exterior and clockwise holes. The GDAL Shapefile reader's usual mode assumes correct winding; its OGR_ORGANIZE_POLYGONS=DEFAULT option instead performs a fuller geometric analysis.

A conversion that preserves all coordinate positions but reverses a hole can change area, polygon membership or validity for an orientation-dependent reader. In a synthetic 12 x 10 rectangle with a 6 x 5 hole, the native GDAL 3.10.3 usual reader reported 150 instead of 90 when the two rings had inconsistent winding, and the geometry was invalid. Corrected winding restored area 90 and expected shell/hole geometry. The fuller DEFAULT analysis also recovered the intended topology in these tested cases. See verification/oracle.json. This is a reproducible interoperability observation, not a claim that all readers fail or that orientation is a proxy for semantic validity.

RingWindingReceipt differs from generic topology repair by requiring explicit old/candidate record pairing, valid old nested/disjoint topology and old winding, exact orientation- and rotation-invariant numeric ring cycles, and only reversing interior candidate point wires where necessary. It preserves ring ordering, starting and closing point bytes, record ordering, part indices, bboxes, record headers and SHX exactly. It does not reserialize the file or repair overlaps/self-intersections. The reverse receipt can recover the exact candidate SHP/SHX bytes.

Official sources:
- ESRI Shapefile Technical Description, Polygon parts/rings and file/index format: https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf
- RFC 7946 section 3.1.6, GeoJSON winding: https://www.rfc-editor.org/rfc/rfc7946
- GDAL Shapefile driver read and write behavior: https://gdal.org/en/stable/drivers/vector/shapefile.html
- OGR organizePolygons methods: https://gdal.org/en/stable/api/ogrgeometry_cpp.html

## Run

Python 3.12+ standard library only. Main app does not require GIS libraries or network.

    python ringwinding.py inspect examples/hole_flipped/old.shp examples/hole_flipped/old.shx
    python ringwinding.py inspect examples/hole_flipped/candidate.shp examples/hole_flipped/candidate.shx
    python ringwinding.py plan examples/hole_flipped/old.shp examples/hole_flipped/old.shx examples/hole_flipped/candidate.shp examples/hole_flipped/candidate.shx examples/hole_flipped/contract.json
    python ringwinding.py apply examples/hole_flipped/old.shp examples/hole_flipped/old.shx examples/hole_flipped/candidate.shp examples/hole_flipped/candidate.shx examples/hole_flipped/contract.json reviewed
    python ringwinding.py undo examples/hole_flipped/old.shp examples/hole_flipped/old.shx reviewed/repaired.shp reviewed/repaired.shx reviewed/receipt.json recovered
    cmp recovered/candidate.shp examples/hole_flipped/candidate.shp
    cmp recovered/candidate.shx examples/hole_flipped/candidate.shx

For the fictional geometry-only sample, try native GDAL:

    ogrinfo -ro -al -geom=SUMMARY reviewed/repaired.shp

For a real shapefile dataset, work on a separate controlled copy. Only the explicitly given SHP and SHX are read. DBF, PRJ and other sidecars are not inspected or edited by this application. If the original candidate's DBF and PRJ are the correct ones for that unchanged record order/coordinate reference, retain them unchanged alongside the new geometry files with a matching stem. Review any external spatial index or auxiliary data separately, and do not overwrite original datasets. The app does not establish attribute identity or CRS correctness. Native tests manually copied the unchanged synthetic DBF of 12 real OGR-written fixture datasets and verified attribute values with GDAL after repair.

Inspect validates 100-byte headers, fixed Polygon shape type, file lengths, SHX offsets and record lengths, consecutive physical record numbers, XY extents, part and point counts, finite closed coordinates, and supported bounds. It reports records with full wire hashes and topology status: conforming, winding_drift, unsupported_topology or null. For supported rings it records exact cyclic identity hash, nesting depth, shell/hole role, actual and expected winding, point count and byte span. Signed zero is numerically equal in identity comparisons; actual candidate point bytes are preserved.

Example contract (digests are placeholders):

    {
      "format":"ringwinding.contract",
      "version":1,
      "old_shp_sha256":"<old shp digest>",
      "old_shx_sha256":"<old shx digest>",
      "candidate_shp_sha256":"<candidate shp digest>",
      "candidate_shx_sha256":"<candidate shx digest>",
      "pairs":[{"old_record":1,"candidate_record":1,
                "old_record_sha256":"<old physical record digest>",
                "candidate_record_sha256":"<candidate physical record digest>"}]
    }

All record numbers are 1-based. They are physical ordinals, not attribute IDs. You must supply the intended old/candidate mapping, even when records were reordered; no automatic pairing based on coordinates, names or attributes. Each old and candidate ordinal can occur only once. Full file and individual record SHA hashes bind the actual inputs. Empty pairs explicitly means no requested edits.

For each selected pair: old geometry must be non-null, topologically supported and correctly wound. Candidate must have the same exact cyclic numeric point sequences up to reversal/rotation and ring ordering. Every ring is converted to exact scaled integers from binary64 dyadic ratios; signed area, segment intersection and containment determine orientation and role. Depth even means exterior shell, odd interior hole. Rings must be simple, nonzero-area, mutually disjoint or strictly contained, with no boundary touching. No approximate tolerance or floating-point near-match snapping. This is planar coordinate topology only.

If any selected pair cannot satisfy all constraints, hold the entire repair. Unselected records are never changed; a supported structural record with unsupported topology may remain as-is in the new file and is visibly reported in inventory. No whole-layer validity guarantee. For each selected ring needing change, reverse only its interior 16-byte XY point blocks, keep the two endpoint wires, and leave every other byte unchanged. A rotation of the candidate starting vertex is not attempted. The original SHX is returned unchanged. Identical winding needs no edit.

Plan exits 0 on ready, 2 on a valid hold report (JSON stdout); malformed/unsupported input or I/O failure exits 2 with stderr refusal. Apply creates only a new output directory: repaired.shp, repaired.shx, plan.json, receipt.json. Undo checks old and result digests, exact reversal ranges, candidate reconstruction digest, recomputes the contract and checks exact output and receipt; writes candidate.shp and candidate.shx into a separate new directory. Existing paths are never overwritten. Abrupt termination during output can leave partial new files. SHA hashes are integrity consistency evidence, not authenticity or legal proof. No private records are included in this bundle.

## Scope

Classic little-endian 2-D shape type 5 Polygon records with associated SHX; shapefile file code 9994, version 1000. Null records structurally allowed but cannot be selected. Strict exact XY bbox agreement and matching SHP/SHX headers other than file lengths. Input file bound 16 MiB each, 256 physical records, 16,000 vertices total, <=512 points per record, <=32 rings per record, <=128 points per ring (including repeated closure), JSON controls 8 MiB. Binary64 finite XY only. No Z/M, MultiPatch, polylines, deleted DBF rows or DBF consistency checks, unknown external spatial indexes, invalid file/index repair, tolerance, general topology repair, ring boundary contacts, self intersection or overlapping rings, editing coordinates, CRS conversion, spherical/antimeridian processing or unsupported custom formats. Coordinate systems are interpreted as planar raw XY. Native GDAL/GEOS tests use controlled small dyadic coordinates; no claim of all real-world numerical robustness or GIS interoperability.

## Verification

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

Move existing examples aside before regenerating. Core oracle/guards run in Python 3.12.16 and 3.13.5. The native oracle calls system Python with installed GDAL 3.10.3 / GEOS 3.13.1 (explicit executable /usr/bin/python3), and ogrinfo. Main app has no dependency on them. Independent synthetic writer, full-cycle comparison and independent native GEOS pair containment/boundary validity and OGR winding checks; native usual and DEFAULT geometry reads compared. Per runtime: 134 contracts, 321 old/342 candidate records, 227 pair requests, 112 ready/22 held, 505 selected rings/357 reversed, 102 unselected records and 57,548 bytes outside reversed full ring ranges preserved, 112 exact reversals. 1,609 native GEOS ring checks, 686 actual GDAL datasets/1,769 feature reads, 190 selected topology results restored, 118 candidate usual-reader topology differences; DEFAULT analysis agreed on all 190 selected candidates. 12 real OGR-writer geometry repairs additionally reproduce exact source SHP/SHX, and 1,152 DBF bytes / 108 attribute values retained across 36 native attribute dataset reads. Six actual ogrinfo CLI runs. 121 public CLI tests with invalid structure/topology/digest/receipt/limit checks and 18 synthetic examples. No real parcel datasets, non-planar coordinates, other platform, other GDAL versions, ArcGIS, or performance benchmarks tested.

MIT. No affiliation with Esri, GDAL or GEOS.
