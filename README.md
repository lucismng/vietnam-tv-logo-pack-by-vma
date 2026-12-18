# Vietnam TV Logo Pack by VMA

**316 tệp PNG** · 640 × 360 px · 10 nhóm kênh

| Việt Nam | Địa phương | Quốc tế | Trung Quốc | Thái Lan | Hàn Quốc |
|:--:|:--:|:--:|:--:|:--:|:--:|
| ![VTV1](vn/vtv1.png) | ![THVL1](vn-dia-phuong/thvl1-vinh-long.png) | ![BBC News](quoc-te/bbc-news.png) | ![CCTV-1](cn/cctv-1-tong-hop.png) | ![Thai PBS](th/thai-pbs-3.png) | ![KBS1](kr/kbs1.png) |
| [72 ảnh](vn/) | [53 ảnh](vn-dia-phuong/) | [38 ảnh](quoc-te/) | [94 ảnh](cn/) | [21 ảnh](th/) | [38 ảnh](kr/) |

## Lấy liên kết cho M3U

Tải kho về, giải nén rồi mở **Tao-link.html** trên máy. Nhập tên tài khoản GitHub nếu kho có tên `vietnam-tv-logo-pack-by-vma`. Với tên kho khác, dán địa chỉ đầy đủ của kho. Chọn đúng nhánh và tìm kênh. Bạn có thể sao chép URL ảnh, thuộc tính `tvg-logo` hoặc tải danh mục CSV và JSON. Công cụ tạo liên kết tại máy, không kiểm tra trạng thái mạng.

Để dùng ví dụ VTV1 dưới đây, thay `TEN_TAI_KHOAN` bằng tên chủ kho. Chỉnh tên kho và nhánh nếu cần.

```m3u
tvg-logo="https://raw.githubusercontent.com/TEN_TAI_KHOAN/vietnam-tv-logo-pack-by-vma/main/vn/vtv1.png"
```

## Danh mục cho ứng dụng

[logos.json](logos.json) giữ tên kênh, nhóm gốc, mã quốc gia theo thư mục, đường dẫn ảnh và tên tệp ban đầu. Nhóm quốc tế để trống mã quốc gia. Trường `path` tính từ thư mục gốc của kho.

Trong 316 tệp có 310 hình khác nhau. Sáu cặp kênh thường và 4K dùng chung hình, mỗi tên có một đường dẫn riêng. Khi cập nhật hình, hãy giữ nguyên đường dẫn nếu muốn các playlist cũ tiếp tục dùng được.
