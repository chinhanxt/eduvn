# P3 final review — bba42df..6bdc57f (branch p2-outer)

Reviewer: Claude (read-only). Read: the plan, 4 implementer reports, all new server services/domain/export/http/mcp code, the migrations, and the web Shell/tools/styles/pages. Checked `Intl.Collator("vi")` ordering in Node. Did not run the suite.

## Strengths
- Tenant isolation holds. Every new REST route calls `authenticate()`. Every service method calls `assertCan` and runs `load(orgId, id)` with `eq(orgId)` and a uuid guard. Class/student lookup by name is scoped to the org. Games built from an exam or from questionIds are org-scoped and need `exam:read_key`/`question:read`. HTTP tests cover 404 for another org's lessons, văn bản, slides, games and classes.
- Signed downloads can't be abused. Only the server builds claims, always from `actor.orgId` plus an id it has already checked. `verify()` accepts each kind only with its own id field, and `loadForExport` filters by `claims.orgId`. Filenames are ASCII slugs, so no header or quote injection.
- Game HTML is injection-safe. The embedded JSON escapes `< > & U+2028/2029`, all text goes into the DOM via `textContent`, the title is escaped, and `/dl` sends the game with `CSP default-src 'none'` + `sandbox allow-scripts` (opaque origin, no API access).
- ĐTB uses integer half-up math (`floor((2Σ+w)/2w)`), which is correct. `parseScore` accepts "8,5" and enforces 0–10 with at most 1 decimal. Vietnamese name ordering is correct (tên, then họ đệm, then position; Đ comes after D).
- Batch scores, attendance and comments all validate first and then write in one transaction. The CV 5512 validator gives clear, actionable Vietnamese issue lists. `slidesFromLessonPlan` matches the lesson schema (subs, 4 steps go to notes, lines clipped to ≤140, capped at 60 slides).
- Migrations 0001–0005 are consistent: FK cascades from student to scores, attendance and comments; `decks.source_lesson_plan_id` is `ON DELETE SET NULL`.

## MUST FIX
1. **Scores have no term, so HK2 entries overwrite HK1** (data loss over a school year). `server/src/db/schema.ts` (scores PK `student_id,column`), `server/src/services/classes.ts:200-229`, `server/src/domain/gradebook.ts:43`.
   - Fix: add `term` (HK1|HK2) to the scores PK in a new migration that backfills 'HK1'.
   - Add a `term` param to `nhap_diem`, `PUT /scores`, the gradebook, the web grid and the xlsx.
   - Compute ĐTBhk per term, and ĐTBcn = (HK1 + 2×HK2)/3 rounded to 1 decimal (TT22 Điều 9).
2. **TT27 classes get TT22 weighted columns and a ĐTB.** `server/src/services/classes.ts:104` always uses `DEFAULT_COLUMNS`.
   - Fix: for `scale==="TT27"`, default to the periodic columns `GKI, CKI, GKII, CN` (weight 1).
   - `parseScore` should accept integers only (1–10) for TT27.
   - `dtb` should be `null` and hidden in the web and xlsx.
3. **xlsx upload has no real size or shape limits.**
   - `server/src/http/app.ts:39` raised `bodyLimit` to 8 MB for every route, including `/mcp`.
   - `app.ts:283-286` and `server/src/export/xlsx.ts:73-90` have no cap on decoded bytes, rows or columns. A zip bomb, a cell at row 1048576 or a cell at column XFD all get fully parsed into memory.
   - Rich-text cells (`{richText}`) become "" and fail with "thiếu họ tên".
   - Fix: put the global limit back to ~1 MB and set `{ bodyLimit: 4 MB }` on the xlsx route only. Reject decoded buffers >2 MB. Read at most 600 rows × 30 columns (prefer `ExcelJS.stream.xlsx.WorkbookReader` and stop early). Use `row.getCell(i).text`.
   - Add a client-side `f.size` check in `web/src/pages/Classes.tsx:110`.
4. **NĐ30 zero-padding is wrong.** `server/src/domain/vanban.ts` `validateVanBan` uses `so = String(Number(r.so))`, so "05" becomes "5". `formatNgay` always pads the month.
   - NĐ30 Phụ lục I rule: số < 10 gets a leading 0 ("Số: 07/QĐ-…"); the day < 10 and months 1 and 2 get a leading 0 ("tháng 5", but "tháng 02").
   - Fix both, and update `server/tests/domain/vanban.test.ts:25` (expects "Số: 7/QĐ").
5. **Bulk student insert races.** `server/src/services/classes.ts:153-164` reads the existing rows and max(position), then inserts outside any transaction. A double submit adds the whole roster twice and duplicates positions.
   - Fix: run it in `db.transaction` that starts with `select … from classes where id=$1 for update`, then the duplicate check, position and insert.
6. **Destructive deletes have no confirmation.** Deleting a student cascades to their scores, attendance and comments.
   - Affected: `web/src/pages/Classes.tsx:121`, `web/src/pages/Slides.tsx:36`, `web/src/pages/Games.tsx:16`.
   - Fix: `if (!confirm("Xoá …? Điểm, điểm danh, nhận xét của học viên sẽ mất.")) return;`.
7. **Sidebar overflows the viewport.** "Kết nối" and "Tổ chức" are cut off at 1280x800. `web/src/styles.css:26`.
   - Fix: `aside { position: sticky; top: 0; height: 100vh; overflow-y: auto; }`. Also `aside nav { flex: 1; min-height: 0; overflow-y: auto; }` so `.me` stays at the bottom.
8. **Home tool grid is missing tiles for the new features.** `web/src/tools.ts:5-13`.
   - Fix: add `{to:"/giao-an",name:"Soạn giáo án",icon:"pen",color:"violet"}`, `{to:"/tro-choi",name:"Trò chơi ôn tập",icon:"spark",color:"violet"}`, `{to:"/van-ban",name:"Văn bản",icon:"exam",color:"green"}` (and optionally `/so-diem`).
   - Keep entries without `pill`, so the placeholder routes aren't generated.

## CAN WAIT
- `averageScore` returns null if *any* column is missing. TT22 allows fewer TX scores (exemption, or the TX count depends on periods: 2/3/4). Consider "ĐTB over the TX entered, but GK and CK required".
- `updateClass` column rename or removal leaves orphaned scores silently (`classes.ts:110-124`). Warn, or migrate the names.
- CV 7991: no warning on the NB/TH/VD ratio (e.g. outside the 40/30/30 guidance). Counts match by construction (the generator enforces them). Lesson validator message says "1–12" but zod allows 1–16.
- `web/src/styles.css:131-133` redefines global `table/th/td` (padding 11→8px, vertical-align), which also affects the existing Bank/Exams/Grade pages. Scope it to `.sgrid`/`.tbl`.
- Lesson plans, decks and games can be edited or deleted by any teacher in the org (no owner check). Fine for now; decide on a policy.
- No per-field length caps on the lesson, văn bản and deck JSON (only the body limit).
- `exportGame(open)` calls `window.open` after an `await`, so popup blockers may block it. Open `about:blank` synchronously, then set `location`.
- Game: mcq options are not shuffled, and the snapshot doesn't follow bank edits (documented).
- The old `/hoc-vien` URL now 404s. TT22 subjects graded by comment (Đạt/Chưa đạt) are unsupported. The web can't edit lesson plans or decks, and there's no questionIds picker.
