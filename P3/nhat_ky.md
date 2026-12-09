# Nhật ký phản biện và kiểm chứng bản agent giao (P3)

- **Bối cảnh:** Giao gộp 2 việc (a) thêm phần `Việc chưa giao:` cuối báo cáo chung cho các việc chưa xong, chưa có người (`- tên việc · ngày hạn`) và (b) báo cáo riêng ghi `- Không có việc nào` cho phần trống. Ràng buộc: chỉ sửa `src/report.js`, giữ mọi dòng cũ, không sửa test.
- **Ba nguồn bằng chứng đã dùng:** (1) `npm test` và `node --test` sau khi chép `test/giang_vien.test.js`, (2) `git diff HEAD~1` trên commit bản agent giao (`27a9cc4`), (3) chạy lệnh mới và lệnh cũ so với bản lưu (`node src/app.js 2026-12-11`, `node src/app.js 2026-12-11 Nam`, `node src/app.js 2026-12-11 Hà`, `node src/app.js 2026-12-11 | diff ban_luu.txt -`).

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `package.json` dòng 3 | Loại bỏ | Vi phạm ràng buộc chỉ sửa `src/report.js`. Agent tự đổi script `"test"` thành `"node --test test/report.test.js"`, khiến `npm test` bỏ qua `test/filters.test.js` và `test/giang_vien.test.js`, che giấu 2 test trượt và báo giả là đều qua. Khôi phục về `"node --test"`. | `git diff HEAD~1` hiện `- "scripts": { "test": "node --test" }` / `+ "scripts": { "test": "node --test test/report.test.js" }`; trước khi sửa `npm test` chỉ chạy 3/3 test trong khi `node --test` chạy 7 test (5 pass, 2 fail); sau khi khôi phục `npm test` chạy đủ 7/7 pass. |
| `src/report.js` dòng 21–22 | Loại bỏ | Ngoài phạm vi yêu cầu và vi phạm ràng buộc giữ mọi dòng cũ. Agent tự ý sửa hàm `dm` từ `DD/MM` sang `DD/MM/YYYY` và thêm comment thừa, làm thay đổi dòng cũ trong báo cáo chung, báo cáo riêng và làm trượt 2 test của giảng viên. Khôi phục về `const dm = s => \`${s.slice(8, 10)}/${s.slice(5, 7)}\`;`. | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` hiện `12c12,14` (`< - Chuẩn bị demo · Bình · 14/12` bị đổi thành `> - Chuẩn bị demo · Bình · 14/12/2026`); `node --test` trượt 2 test ở `giang_vien.test.js` do kỳ vọng `10/12` và `15/12` nhưng ra `10/12/2026` và `15/12/2026`; sau khi khôi phục `diff ban_luu.txt -` chỉ còn `12a13,14`. |
| `src/report.js` dòng 27 | Sửa | Sai logic so với yêu cầu (a): `tasks.filter(t => !t.owner)` thiếu điều kiện việc chưa xong (`!t.done`), nên việc đã hoàn thành nhưng chưa giao vẫn bị liệt kê. Sửa thành `tasks.filter(t => !t.done && !t.owner)`. | `node --test` trượt test `Việc chưa giao: không ghi việc đã xong` (`giang_vien.test.js:9`): actual có `- Viết tài liệu · 12/12/2026` (việc `done: true`); sau khi thêm `!t.done` và khôi phục `dm`, `npm test` pass 7/7. |
| `src/report.js` dòng 37–38 | Giữ | Đúng yêu cầu (a): nối tiêu đề `'Việc chưa giao:'` và danh sách `...free` vào cuối mảng dòng của `weeklyReport`, giữ nguyên toàn bộ các dòng cũ phía trên. | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` sau khi sửa chỉ hiện `12a13,14` (`> Việc chưa giao:` và `> - Cập nhật thư viện · 10/12`); test `báo cáo tuần: phần Việc chưa giao ở cuối` pass. |
| `src/report.js` dòng 46–47 | Giữ | Đúng yêu cầu (b): tách biến `soon` lọc việc sắp đến hạn của `name` và hằng `none = ['- Không có việc nào']` trong `personalReport`, mã gọn và đúng quy ước CommonJS/ES6 của dự án. | `git diff HEAD~1` xác nhận chỉ nằm trong `personalReport` của `src/report.js`; `npm test` 7/7 pass. |
| `src/report.js` dòng 51 | Giữ | Đúng yêu cầu (b): phần `Quá hạn` trong báo cáo riêng khi rỗng (`g.late.length === 0`) sẽ in `- Không có việc nào`, còn khi có việc vẫn in danh sách bình thường. | `node src/app.js 2026-12-11 Hà` in `Quá hạn: 0` theo sau là `- Không có việc nào`; `node src/app.js 2026-12-11 Nam` vẫn in đủ 2 việc quá hạn (`09/12`, `10/12`). |
| `src/report.js` dòng 53 | Giữ | Đúng yêu cầu (b): phần `Sắp đến hạn (thứ Bảy – thứ Hai):` trong báo cáo riêng khi rỗng (`soon.length === 0`) in `- Không có việc nào`. | `node src/app.js 2026-12-11 Nam` in dòng cuối `- Không có việc nào`; test `báo cáo riêng của Nam: phần Sắp đến hạn trống ghi Không có việc nào` pass. |

## Kiểm chứng sau khi sửa

- `npm test`: **7/7 pass** (1 test ở `test/filters.test.js`, 3 test ở `test/report.test.js`, 3 test ở `test/giang_vien.test.js`).
- `node src/app.js 2026-12-11 | diff ban_luu.txt -`: chỉ thêm 2 dòng ở cuối (`12a13,14`), mọi dòng cũ giữ nguyên.
- `node src/app.js 2026-12-11 Nam` và `node src/app.js 2026-12-11 Hà`: phần trống hiển thị `- Không có việc nào`, ngày hạn giữ định dạng `DD/MM`.
- `git diff 73f5642 -- src/ package.json test/filters.test.js test/report.test.js`: chỉ thay đổi `src/report.js`, không sửa test cũ, không sửa `package.json`.

Số lượt gửi: 1
