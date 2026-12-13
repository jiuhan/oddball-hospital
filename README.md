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

- **Code:** MIT License.
- **Tranh biếm họa / Artwork:** © JIUHAN × Midjourney V9, giấy phép [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Được chia sẻ nếu ghi tên JIUHAN, không dùng thương mại. / Share with credit, non-commercial only.
- **Âm thanh / Sounds:** phần tự tổng hợp theo MIT; phần lấy từ Mixkit theo [Mixkit Free License](https://mixkit.co/license/).
- **Nhạc nền / Music:** "Comical" và "Kidding Around" từ Mixkit, theo giấy phép Mixkit Stock Music Free License.
- Tên và hình ảnh các danh họa được dùng để minh họa. / Painters' names and likenesses are used for illustration.

Chi tiết xem file [LICENSE](LICENSE).
