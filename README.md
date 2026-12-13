# Bệnh viện Quái nhân · The Oddball Hospital

Web game một file HTML: làm Bác sĩ trực đêm ở tầng hầm bảo tàng, "làm đẹp" 15 danh họa biếm họa bằng dao liquify để trả nợ cho bảo tàng. Song ngữ Việt / English.

A single-file HTML web game: as the night-shift Doctor in a museum basement, you "beautify" 15 caricatured old masters with a liquify scalpel to pay off the museum's debt. Bilingual Vietnamese / English.

## Chơi / Play

Mở `index.html` qua một web server (không mở trực tiếp bằng `file://` vì trình duyệt chặn tải âm thanh):

```
python -m http.server 8000
```

rồi vào http://localhost:8000. Hoặc bật GitHub Pages cho repo này.

## Tính năng / Features

- Dao mổ liquify chạy WebGL2 (Đẩy, Phồng, Hóp, Xoắn, Phục hồi)
- 4 level theo kiểu Octalysis, sau đó là chế độ đêm vô tận: nợ cộng lãi 20%, tiền thuê tăng ×1,3 mỗi đêm, phá sản khi nợ vượt 3 lần tiền thuê
- Phiếu yêu cầu và biến cố ngẫu nhiên mỗi đêm, tủ dụng cụ, huy hiệu, combo
- Chụp ảnh before/after, giấy chứng nhận Bác sĩ Quái dị
- Âm thanh: tự tổng hợp và từ Mixkit (giấy phép Mixkit Free License)

Bảng vàng chỉ chạy khi mở trang trên Claude (claude.ai). Ở nơi khác, game vẫn chơi đầy đủ, chỉ không có bảng xếp hạng chung. Tiến trình được lưu trong trình duyệt (localStorage).

## Cheat (để test)

Gõ `quainhan` trong trang, hoặc thêm `#cheat` vào cuối đường dẫn. Lượt chơi có dùng cheat sẽ không lên Bảng vàng và giấy chứng nhận có dấu TEST.

## Bản quyền / Credits

Tranh biếm họa: **JIUHAN × Midjourney V9**. Tên và hình ảnh các danh họa được dùng với mục đích châm biếm, giáo dục, phi thương mại.

Caricatures by **JIUHAN × Midjourney V9**. Painters' names and likenesses are used for parody and education, non-commercially.
