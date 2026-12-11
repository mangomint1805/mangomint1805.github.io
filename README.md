# Minto English · Trang chung

Trang chủ và các trang dùng chung cho mọi web học của Minto English trên `mangomint1805.github.io`:
[IELTS](https://mangomint1805.github.io/cam/), [TOEIC](https://mangomint1805.github.io/toeic/), [Aptis](https://mangomint1805.github.io/aptis/),
[Tóm tắt TOEIC Pre](https://mangomint1805.github.io/summary-new/).
Trò chơi trắc nghiệm trực tiếp trên lớp (kiểu Kahoot) cho giáo viên: [Minto Quiz](https://mangomint1805.github.io/KH/) (repo `KH`; link vào trang soạn câu hỏi chỉ hiện cho thầy trong bảng ⚙ và ở `gv.html`).

| File | Dùng để |
|---|---|
| `index.html` | trang chủ, chọn web học |
| `ho-so.html` | hồ sơ của học viên: tiến độ, nhận xét của thầy |
| `ket-qua.html` | kết quả bài làm |
| `xep-hang.html` | bảng xếp hạng tuần |
| `gv.html` | bảng theo dõi lớp cho giáo viên, 2 tab: **Kết quả & bài làm** (kết quả từ Google Sheet, tiến độ, góp ý, bài nói, bài viết; cần mã giáo viên) và **Truy cập web** (`gv.html#truy-cap`: ai đang online, lịch sử xem trang, chia TOEIC / IELTS / Tóm tắt lớp Ms.Hoa / THPT / Aptis, lọc theo lớp); bộ lọc Web ở tab Kết quả có Aptis, bảng Tiến độ có cột Aptis R / L. Trước đây phần Truy cập web nằm ở `summary-new/thong-ke-gv.html` (link cũ tự chuyển về). |
| `dong-ho.html` | đồng hồ đếm ngược coi thi chiếu lên máy chiếu (link từ `gv.html`): chọn sẵn 120′/45′/75′/60′/30′…, nhắc 15/5/1 phút, màn hình "Hết giờ — dừng bút", giữ màn hình sáng, tải lại vẫn chạy tiếp (lưu ở `localStorage` `dongho.v1`) |
| `diem.js`, `gv-diem.js` | **Điểm của mình**: điểm cộng + điểm Minitest/Mock test riêng của từng học viên. Thầy ghi ở `gv.html` → tab 📝 Bài test (sổ gốc `config/pts`), web gửi bản riêng vào `priv/{uid}`; học viên xem trong Hồ sơ. Cần thêm luật: `firebase/them-luat-priv.txt` |
| `tai-de-gv.html` | **📤 Tải đề lên** (link ở `gv.html`; `starter-gv.html` cũ tự chuyển về đây): thầy chọn nhiều file JSON một lúc — bài tập Starter TOEIC (`starter/u01…u12`) và đề đầy đủ (`de/{t}`, định dạng ở README repo `toeic`, mục *Đề cần đăng nhập*) — trang kiểm tra rồi ghi vào Firestore, có nút 🔎 Kiểm tra đề nào đã có. Đề và đáp án **không** nằm trên GitHub; ai đăng nhập Google mới xem được. Cần thêm luật: `firebase/them-luat-starter.txt` |
| `chinh-sach.html` | chính sách quyền riêng tư |
| `acc.js` | đăng nhập Google + đồng bộ tiến độ qua Firebase (project `minto-english`); đồng bộ các khoá localStorage khớp `RE` (`ets26.`, `cam…`, `mt.`, `vocab.`, `summaryNew.`, `summaryOld.`, `aptis.`). Web TOEIC/IELTS có bản sao riêng; web Aptis dùng thẳng file này (`/acc.js`) |
| `progress.js` | tổng hợp tiến độ từ web TOEIC, IELTS và Aptis (`o.aptis`: số bài, điểm /50 và bậc CEFR cao nhất mỗi kỹ năng; bài Aptis làm dở và bài nộp gần đây) |
| `firestore.rules` | **bản đề xuất** luật bảo mật Firestore (xem bên dưới) |

## Luật bảo mật Firebase

Ai được đọc/ghi dữ liệu nào trên Firebase do *Rules* trong Firebase Console quyết định, không phải code trong repo này.

Kiểm tra ngày 25/10/2026:
- **Firestore:** luật đang chạy (áp dụng 21/10) đã an toàn: học viên chỉ đọc/ghi dữ liệu của mình, mã giáo viên (`config/gv`) và dữ liệu cả lớp chỉ thầy đọc được. File `firestore.rules` trong repo chỉ là bản tham khảo cũ, **không Publish đè lên**.
- **Realtime Database:** `who/` và `log/` (có email học viên) chỉ thầy đọc được; `online/` đọc công khai (chỉ đếm số người). Mỗi bản ghi chỉ nhận các trường đã liệt kê (`"$other": {".validate": false}`); đã thêm trường `l` (mã lớp, web Tóm tắt) ngày 25/10. Muốn web gửi thêm trường mới thì phải thêm vào luật trước, nếu không Firebase từ chối cả lần ghi.
- **Minto Quiz:** Realtime Database có thêm nhánh `quiz/` (luật ở repo `KH`, file `firebase/database.rules.quiz.json`, đoạn để dán: `firebase/dan-vao-rtdb.txt`); Firestore có thêm `quizzes/` (chỉ thầy đọc/ghi, đoạn để dán: `firebase/firestore.rules.quiz.txt`).
- **Web Aptis:** gửi `online/aptis`, `who/aptis`, `log/aptis` (trường y hệt web TOEIC). Cần thêm luật cho 3 nhánh này: `firebase/them-luat-aptis.txt`.
- **Phòng thi chung** (`phong-thi.html`, mở từ gv.html): Realtime Database có thêm nhánh `examroom/` (đoạn luật để dán: `firebase/them-luat-phong-thi.txt`, thay `EMAIL_CUA_THAY` trước khi Publish). Học viên vào `toeic/test.html?room=MÃ`.
