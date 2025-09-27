# 🎌 Dekiru Nihongo - NFC Flashcard Learning System

Hệ thống học tập từ vựng tiếng Nhật thông minh với công nghệ NFC và tích hợp Web Speech API cho khóa học JPD123.

## 📋 Tổng quan dự án

### 🎯 Mục tiêu
Xây dựng một website học tập interactive cho từ vựng **Dekiru Nihongo Sơ cấp (Bài 4-7)**, tích hợp với thẻ NFC vật lý để tạo trải nghiệm học tập độc đáo và hiệu quả.

### 🚀 Tính năng chính đã hoàn thành

#### ✅ Chức năng cốt lõi
- **🏠 Trang chủ**: Dashboard tổng quan với thống kê tiến độ học tập
- **📖 Từ vựng chi tiết**: Hiển thị Kanji, Hiragana, nghĩa Việt và ví dụ
- **🎯 Quiz trắc nghiệm**: Nhiều loại câu hỏi (nghĩa, cách đọc, Kanji)
- **📊 Trang tổng hợp bài học**: Xem toàn bộ từ vựng theo bài
- **📱 NFC Integration**: Hỗ trợ quét thẻ NFC để mở từ vựng
- **🔊 Text-to-Speech**: Phát âm tự động bằng tiếng Nhật
- **⚙️ Admin Panel**: Quản lý và chỉnh sửa từ vựng

#### ✅ Tính năng học tập
- **✓ Đánh dấu đã học**: Theo dõi tiến độ cá nhân
- **📈 Thống kê chi tiết**: Phân tích kết quả học tập
- **🔄 Lặp lại thông minh**: Ôn tập từ đã học
- **🎲 Học ngẫu nhiên**: Chế độ học tập linh hoạt

#### ✅ Công nghệ
- **🌐 Progressive Web App**: Tối ưu cho mobile
- **📡 RESTful API**: Quản lý dữ liệu với Table API
- **🎨 Responsive Design**: Giao diện thân thiện trên mọi thiết bị
- **🔊 Web Speech API**: Phát âm tiếng Nhật chất lượng cao

## 🗂️ Cấu trúc dự án

### 📁 Files chính
```
├── index.html                 # Trang chủ
├── vocabulary.html           # Trang chi tiết từ vựng
├── lesson-overview.html      # Tổng hợp bài học  
├── quiz.html                 # Hệ thống quiz
├── admin/
│   ├── vocabulary-editor.html # Admin panel
│   └── vocabulary-editor.js   # Logic admin
└── js/
    ├── main.js               # Logic trang chủ
    ├── vocabulary.js         # Logic từ vựng
    ├── lesson-overview.js    # Logic tổng hợp
    ├── quiz.js               # Logic quiz
    ├── audio.js              # Quản lý âm thanh
    └── nfc.js                # Tích hợp NFC
```

### 🗄️ Database Schema

#### 📚 Bảng `vocabulary`
| Trường | Kiểu | Mô tả |
|--------|------|--------|
| id | text | ID duy nhất (lesson4_001, lesson5_001...) |
| lesson | number | Số bài học (4, 5, 6, 7) |
| kanji | text | Chữ Kanji |
| hiragana | text | Chữ Hiragana |
| vietnamese | text | Nghĩa tiếng Việt |
| example_jp | text | Ví dụ tiếng Nhật |
| example_vn | text | Ví dụ tiếng Việt |
| word_type | text | Loại từ (danh từ, động từ...) |
| order_in_lesson | number | Thứ tự trong bài |
| nfc_id | text | ID thẻ NFC |

#### 📊 Bảng `user_progress`
| Trường | Kiểu | Mô tả |
|--------|------|--------|
| id | text | ID tiến độ |
| vocabulary_id | text | Liên kết đến từ vựng |
| user_id | text | ID người dùng |
| is_learned | bool | Đã học hay chưa |
| quiz_attempts | number | Số lần làm quiz |
| correct_answers | number | Số câu trả lời đúng |
| last_reviewed | datetime | Lần ôn tập gần nhất |

## 🌟 URLs và Routing

### 📍 Trang chính
- `/` hoặc `/index.html` - Trang chủ dashboard
- `/vocabulary.html?id={word_id}` - Chi tiết từ vựng
- `/vocabulary.html?id={word_id}&nfc=true` - Mở từ NFC
- `/lesson-overview.html?id={lesson_id}` - Tổng hợp bài học
- `/quiz.html?lesson={lesson_id}` - Quiz theo bài

### 🔧 Admin URLs
- `/admin/vocabulary-editor.html` - Quản lý từ vựng

### 🔗 API Endpoints
- `GET tables/vocabulary` - Lấy danh sách từ vựng
- `GET tables/vocabulary/{id}` - Lấy từ vựng cụ thể  
- `POST tables/vocabulary` - Thêm từ vựng mới
- `PUT tables/vocabulary/{id}` - Cập nhật từ vựng
- `DELETE tables/vocabulary/{id}` - Xóa từ vựng
- `GET tables/user_progress` - Lấy tiến độ học tập
- `POST tables/user_progress` - Tạo tiến độ mới
- `PATCH tables/user_progress/{id}` - Cập nhật tiến độ

## 📊 Dữ liệu hiện tại

### 📖 Từ vựng đã nhập
- **Bài 4**: 10 từ vựng (Đất nước và thành phố)
- **Bài 5**: 8 từ vựng (Hoạt động hàng ngày)  
- **Bài 6**: 5 từ vựng (Gia đình và bạn bè)
- **Bài 7**: 4 từ vựng (Sở thích và giải trí)
- **Tổng cộng**: 27 từ vựng

### 📝 Ví dụ từ vựng
| Kanji | Hiragana | Nghĩa | Bài | NFC ID |
|-------|----------|-------|-----|---------|
| 国 | くに | quốc gia, nước | 4 | nfc_001 |
| 時間 | じかん | thời gian | 4 | nfc_005 |
| 起きる | おきる | thức dậy | 5 | nfc_015 |
| 家族 | かぞく | gia đình | 6 | nfc_019 |
| 趣味 | しゅみ | sở thích | 7 | nfc_024 |

## 🎮 Hướng dẫn sử dụng

### 👨‍🎓 Dành cho học viên
1. **Truy cập trang chủ** để xem tổng quan các bài học
2. **Chọn bài học** để xem danh sách từ vựng  
3. **Click từ vựng** để học chi tiết với âm thanh
4. **Quét thẻ NFC** để mở trực tiếp từ vựng (nếu có)
5. **Làm quiz** để kiểm tra kiến thức
6. **Đánh dấu đã học** để theo dõi tiến độ

### 🛠️ Dành cho admin
1. **Truy cập `/admin/vocabulary-editor.html`**
2. **Thêm/sửa/xóa** từ vựng
3. **Lọc và tìm kiếm** từ vựng
4. **Xuất dữ liệu** CSV

## 🔊 Tính năng âm thanh

### 🎵 Web Speech API
- Phát âm tiếng Nhật tự động
- Hỗ trợ giọng nữ Nhật Bản
- Tốc độ phát âm tối ưu cho học tập (0.7x)
- Phát âm khi mở từ NFC

### 🎯 Cách sử dụng
- Click nút 🔊 để nghe phát âm
- Tự động phát khi mở từ NFC
- Phát âm ví dụ câu

## 📱 NFC Integration

### 🏷️ Cấu trúc thẻ NFC
```javascript
// URL được lưu trên thẻ NFC
https://yourdomain.com/vocabulary.html?id=lesson4_001&nfc=true
```

### ⚡ Quy trình hoạt động
1. **Quét thẻ NFC** → Mở trình duyệt
2. **Load trang từ vựng** với parameter `nfc=true`
3. **Hiển thị indicator NFC** 
4. **Tự động phát âm** sau 1 giây
5. **Ghi nhận vào tiến độ** học tập

## 📈 Thống kê và báo cáo

### 📊 Dashboard metrics
- Tổng số từ vựng đã học
- Tỷ lệ hoàn thành các bài
- Điểm số quiz trung bình
- Thời gian học gần nhất

### 📋 Báo cáo chi tiết
- Tiến độ từng bài học
- Từ vựng cần ôn tập
- Lịch sử làm quiz
- Độ chính xác trả lời

## 🚀 Tính năng sắp tới

### 🔄 Phiên bản tiếp theo
- [ ] **Thêm từ vựng bài 6-7**: Bổ sung đầy đủ từ PDF gốc
- [ ] **Spaced Repetition**: Thuật toán ôn tập thông minh
- [ ] **Multiplayer Quiz**: Thi đấu với bạn bè
- [ ] **Offline Mode**: Học tập không cần internet
- [ ] **Export tiến độ**: Sao lưu dữ liệu học tập

### 🎨 Cải tiến UX/UI
- [ ] **Dark mode**: Chế độ tối bảo vệ mắt
- [ ] **Custom themes**: Tùy chỉnh giao diện
- [ ] **Animation nâng cao**: Hiệu ứng mượt mà hơn
- [ ] **Voice recognition**: Nhận diện giọng nói

### 🔧 Tích hợp nâng cao
- [ ] **Social login**: Đăng nhập qua Google/Facebook
- [ ] **Cloud sync**: Đồng bộ đa thiết bị
- [ ] **Push notifications**: Nhắc nhở học tập
- [ ] **Analytics**: Phân tích chi tiết hành vi học

## 🛠️ Công nghệ sử dụng

### 🎨 Frontend
- **HTML5 & CSS3**: Cấu trúc và giao diện
- **Tailwind CSS**: Framework CSS utility-first  
- **Vanilla JavaScript**: Logic ứng dụng
- **Font Awesome**: Icons và biểu tượng
- **Google Fonts**: Typography (Inter & Noto Sans JP)

### 🔧 Backend & Data  
- **RESTful Table API**: Quản lý dữ liệu
- **localStorage**: Cache cục bộ
- **Web Speech API**: Text-to-speech
- **NFC Web API**: Tích hợp thẻ NFC

### 📱 Mobile & PWA
- **Responsive Design**: Tương thích mọi kích thước
- **Touch-friendly**: Tối ưu cho cảm ứng
- **Mobile-first**: Thiết kế ưu tiên mobile
- **Viewport optimization**: Hiển thị tối ưu

## 📞 Hỗ trợ và đóng góp

### 🐛 Báo lỗi
Nếu gặp vấn đề, vui lòng mô tả:
- Thiết bị và trình duyệt sử dụng
- Các bước tái hiện lỗi
- Screenshot nếu có

### 💡 Góp ý tính năng
Chúng tôi luôn chào đón các ý tưởng mới để cải thiện trải nghiệm học tập!

### 🔄 Phiên bản
- **v1.0.0**: Phiên bản đầu tiên với đầy đủ tính năng cơ bản
- **Cập nhật**: Tự động thông qua Publish tab

---

## 🎉 Kết luận

**Dekiru Nihongo NFC Flashcard Learning System** là một giải pháp học tập hiện đại, kết hợp công nghệ NFC với phương pháp học truyền thống để tạo ra trải nghiệm học từ vựng tiếng Nhật độc đáo và hiệu quả.

Hệ thống đã sẵn sàng để triển khai và sử dụng cho khóa học JPD123 với đầy đủ các tính năng:
- ✅ Quản lý từ vựng hoàn chỉnh
- ✅ NFC integration  
- ✅ Quiz system
- ✅ Progress tracking
- ✅ Audio pronunciation
- ✅ Admin panel

**🚀 Để triển khai website, vui lòng sử dụng tab "Publish" để đưa website lên môi trường production!**