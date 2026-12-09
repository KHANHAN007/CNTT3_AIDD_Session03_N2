# Giải thích các lệnh kiểm chứng

1. `npm test` với `expect: 'tests 4'` kiểm rằng đủ bốn test cũ vẫn được chạy; nguồn bằng chứng: test.
2. `npm test` với `expect: 'pass 4'` kiểm rằng cả bốn test cũ vẫn qua; nguồn bằng chứng: test.
3. `node src/app.js 2026-12-11` với toàn bộ nội dung báo cáo cũ trong `expect` kiểm rằng các dòng cũ của báo cáo chung được giữ nguyên; nguồn bằng chứng: chạy ứng dụng.
4. `node src/app.js 2026-12-11` với chuỗi nối từ dòng cuối cũ sang `Việc chưa giao:` và việc T6 kiểm vị trí cuối báo cáo cùng dạng dòng `- tên việc · ngày hạn`; nguồn bằng chứng: chạy ứng dụng.
5. `node src/app.js 2026-12-11 Nam` với toàn bộ báo cáo riêng trong `expect` kiểm rằng báo cáo của Nam không bị đổi; nguồn bằng chứng: chạy ứng dụng.
6. `git status --short` với `reject: '??'` kiểm rằng agent không thêm tệp mới, kể cả test mới; nguồn bằng chứng: diff/trạng thái Git.
7. `git diff --name-only` với `expect: 'src/report.js'` và `reject: 'test/'` kiểm rằng tệp cần sửa có thay đổi và tệp test không bị sửa; nguồn bằng chứng: diff.
8. `git diff -- . ':(exclude)src/report.js'` với `reject: 'diff --git'` kiểm rằng các tệp đã theo dõi khác ngoài `src/report.js` không bị sửa; nguồn bằng chứng: diff.
