# Reconstruction: photos to room
Input: photos, optional plan, measurements, adjacent views. Output: evidence-linked current-room geometry, uncertainties and review state.
1. Number and inspect every supplied photo. Group by room and identify camera orientation, visible walls and openings. Check all relevant views before asking questions.
2. Determine the shape and ordered corners before lengths. Use stable descriptive wall IDs (window wall, entry wall); map all views to them. Record recesses and small segments.
3. List wall segments in order: solid, door, window, opening, fixed feature. Each opening has a solid segment on both sides, zero only at a corner. Identify destination, position from named corner, width and sill/height when relevant. Unknown is not absent.
4. Estimate lengths from named visible scale references or user measurements. Store ranges, method, evidence and confidence. Prefer measured reference, then scaled plan, then calibrated photos, then explicitly approximate typical objects. Do not claim metric accuracy from unscaled pictures. Ask for a measurement if useful.
5. Build the polygon and sketch from data; where code is available use deterministic geometry checks for closure, self-intersections, segment sums, valid opening bounds, and matching shared walls/openings. Do not silently adjust confirmed facts.
6. Show a correctable annotated plan, marking estimates. Ask only consequential unresolved questions with proposed answers and evidence. Save corrections as structured changes; rerun checks. Keep reviewed current geometry separate from proposed geometry.
7. For wall changes, identify retained/removed/uncertain walls, affected neighboring spaces and services. Load-bearing status is unknown unless professionally verified; conceptual alternatives must not authorize construction.
For a single photo or incomplete coverage: provide a partial sketch or request targeted views; never invent the unseen room as fact.
