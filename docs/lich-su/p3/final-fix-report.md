# P3 final fix report (head after: 3e40d9c)

Commits: 7ce6dd5 (items 1,2,3,5 + web Sổ điểm toggle), cf35200 (item 4), 3e40d9c (items 6,7,8 + smoke).

1. Term: migration server/drizzle/0006 (add `term` DEFAULT 'HK1' NOT NULL, then PK student_id,term,column; existing rows -> HK1). `term` param in nhap_diem, PUT scores, GET gradebook/profile, xem_ho_so_hs, xuat_so_diem, export claims (xlsx sheet per term; HK2 adds "ĐTB cả năm"). yearAverage = (HK1+2*HK2)/3 half-up 1 decimal, null unless both. Web: HK1/HK2 toggle. Tests: service "điểm theo học kỳ", domain yearAverage, HTTP term, MCP.
2. TT27: TT27_COLUMNS GKI/CKI/GKII/CN w=1 default on createClass(TT27) (and on scale switch when columns are still default); parseScore(v,"TT27") integers 1-10; dtb/dtbYear null; hidden in web and xlsx. Tests: service + domain.
3. Limits: global bodyLimit 1 MB, xlsx route 4 MB, decoded >2 MB rejected (400 "2 MB"), readFirstSheet uses streaming WorkbookReader, max 600 rows x 30 cols, cell.text (rich text OK), styles cached so dates still parse; web checks f.size before upload. Tests: rich text, 700x41 sheet clipped, >2 MB, HTTP 2.5 MB -> 400.
4. NĐ30: số <10 -> "0N" (string kept as-is otherwise); ngày <10 padded, months 1-2 padded, else not ("ngày 15 tháng 5"). vanban.test updated + new cases.
5. insertStudents in db.transaction with `select ... for update` on the class row. Test: two concurrent inserts -> 60 unique positions (PGlite serializes txs, so the lock itself is only exercised on real Postgres).
6. confirm() in Classes (student delete mentions điểm/điểm danh/nhận xét), Slides, Games.
7. aside sticky 100vh overflow-y auto; nav flex:1 min-height:0 overflow-y auto. At 1280x800 the last items are reached by scrolling the nav (smoke asserts last item visible after scrollIntoView).
8. TOOLS += Soạn giáo án, Trò chơi ôn tập, Văn bản, Sổ điểm (no pill); 12 tiles, 4 per row.

Verification:
- pnpm -C server typecheck: clean. pnpm -C server test: 30 files, 157 tests passed (/tmp/eduvn-fix-test.log).
- pnpm -C web build: ok.
- Web smoke (docker up -> server :4310 -> vite): SMOKE PASS (new checks: 12 tiles, 4 hrefs, sidebar last item, HK2 independent of HK1; dialogs auto-accepted).
- Screenshots refreshed: /tmp/eduvn-web-home.png, /tmp/eduvn-web-so-diem.png (viewed). Server/vite/docker stopped after.
