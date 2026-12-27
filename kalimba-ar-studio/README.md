# Kalimba AR Studio

Ứng dụng web tương tác **Kalimba 17 phím tông Đô trưởng (C Major)** chạy trực tiếp trên trình duyệt (1 file `index.html` duy nhất, không cần cài đặt backend hay build step), sử dụng **Tailwind CSS**, **Three.js r128**, **MediaPipe Hands** và **Web Audio API**.

## Tính năng chính
- **Mô hình Kalimba 17 phím 3D:** Sắp xếp đúng thứ tự thực tế (phím C4 dài nhất ở giữa, xen kẽ trái/phải lên D6 và E6), hiển thị tên nốt, ký hiệu số kèm chấm quãng tám và phím tắt bàn phím (`Q–I`, `Space`, `A–K`).
- **Âm thanh chuông Web Audio API:** Tổng hợp trực tiếp hài âm phím thép + tiếng gảy tay + vang thùng đàn gỗ, không dùng file âm thanh ngoài.
- **Xoay camera 3D tự do (`OrbitControls`):** Kéo xoay, nghiêng và thu phóng mô hình đàn 360°; hỗ trợ nút đặt lại góc nhìn chuẩn.
- **Chế độ tập chơi (Guide Mode):** Tích hợp 4 bài nhạc cơ bản (*Twinkle Twinkle*, *Happy Birthday*, *Jingle Bells*, *Ode to Joy*) với nốt rơi đồng bộ thẳng vào từng phím, chỉnh tốc độ BPM và chế độ **Chờ gảy đúng**.
- **AR nhận diện bàn tay (MediaPipe Hands):** Mở camera trước/sau để quét lòng bàn tay và đầu ngón tay gảy phím ảo (**Lướt / Chạm** hoặc **Chụm ngón**). Tự động chuyển sang lưới AR mô phỏng nếu thiết bị không có camera.
- **Bộ lên dây & Chỉnh phím đàn:** Dò tần số (Hz) trực tiếp bằng micro, hiển thị độ lệch cent (`−50¢` đến `+50¢`), cho phép chỉnh từng phím theo nửa cung/cent và đổi nhanh bộ dây mẫu (**C Major**, **G Major**, **F Major**, **D Minor**).
- **Ghi màn hình kèm âm thanh:** Quay trực tiếp mô hình 3D, nốt rơi, khung xương bàn tay AR và âm thanh đàn rồi tải về định dạng `.webm`.

## Cách đẩy lên GitHub Pages (`Taylor447`)
1. Tạo một repository mới trên GitHub tên là `kalimba-ar-studio` (hoặc tên bạn muốn) tại `https://github.com/new`.
2. Giải nén gói này và chạy các lệnh sau trong thư mục dự án:

```bash
git init
git add .
git commit -m "feat: add Kalimba AR Studio"
git branch -M main
git remote add origin https://github.com/Taylor447/kalimba-ar-studio.git
git push -u origin main
```

3. Vào **Settings → Pages** trên repository → chọn **Branch: `main` / `/ (root)`** → nhấn **Save**. Trang web sẽ hoạt động tại `https://taylor447.github.io/kalimba-ar-studio/`.
