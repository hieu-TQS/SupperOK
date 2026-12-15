# Super OK
<img src="https://avatars.githubusercontent.com/u/250842655?s=400&u=0b819e954badf8daf36d926e58c27faafaaac9aa&v=4" alt="logo" width="100"/>

**Super OK** là ứng dụng giải trí đa hợp nhất mã nguồn mở (nền tảng SmartTube) dành cho **Android TV / TV Box** và **điện thoại / máy tính bảng / màn hình ô tô** chạy Android 5.0 (API 21) trở lên. Chỉ với một ứng dụng, bạn xem được:

- 🔴 **YouTube** (SmartTube) — gồm cả Shorts
- 📺 **Truyền hình IPTV** (M3U + EPG)
- 🎬 **Phim / VOD** (plugin JS đa nguồn)
- 📹 **Dailymotion**
- 📂 **Video & nhạc trong máy** (Media)
- 📖 **Tab Đọc**: báo, truyện chữ, truyện tranh, sách nói, ebook ngoại tuyến
- 🎮 **Game** HTML5 đa nguồn
- 💬 **Telegram Web** ngay trong app
- 🔗 **Phát trực tiếp URL** (Play URL / Embed / một kênh M3U dán tay)

## Mục lục

- [Giao diện & tab](#giao-diện--tab)
- [Tính năng theo từng mục](#tính-năng-theo-từng-mục)
- [Trình phát dùng chung](#trình-phát-dùng-chung)
- [Cài đặt ứng dụng](#cài-đặt-ứng-dụng)
- [Thiết bị tương thích](#thiết-bị-tương-thích)
- [Cài đặt lên thiết bị](#cài-đặt-lên-thiết-bị)
- [Build từ mã nguồn](#build-từ-mã-nguồn)
- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [FAQ](#faq)
- [Giấy phép](#giấy-phép)

## Giao diện & tab

### Bốn chế độ giao diện

Lần đầu mở app, bạn chọn một trong bốn chế độ (đổi lại bất cứ lúc nào trong **Cài đặt → Chế độ giao diện**):

| Chế độ | Dành cho | Đặc điểm |
|---|---|---|
| 📺 **TV** | Android TV, TV Box, Fire TV… | Điều khiển bằng D-Pad/remote, thẻ lớn, menu ngang |
| 📱 **Mobile** | Điện thoại | Thanh điều hướng dưới đáy (chỉ icon), vuốt chạm, trang phát dọc |
| 🚗 **Android Auto** | Màn hình ô tô / màn hình rộng ngang | Bố cục 2 cột, thanh tab dọc bên trái, tự xoay ngang |
| 📟 **Tablet** | Máy tính bảng | Icon lớn, tự thích ứng 1–2 cột theo chiều ngang/dọc của cửa sổ |

Hỗ trợ Android 5.0 (API 21) trở lên, kể cả thiết bị không có Google Services.

### Các tab

Ẩn/hiện từng tab trong **Cài đặt → Quản lý tab**. Một số tab ẩn mặc định để màn hình chính gọn — bật lên khi cần.

**Giao diện TV:** Stream 📺 · Movies 🎬 · SmartTube 🔴 · Dailymotion 📹 · Media 📂 · Cài đặt ⚙️
(Stream và Movies ẩn mặc định.)

**Giao diện cảm ứng (Mobile / Tablet / Android Auto):** SmartTube · Dailymotion · Telegram Web · Media · Đọc báo 📖 · Cài đặt
(Stream, Movies và Game ẩn mặc định.) Thanh tab tự cuộn ngang khi có nhiều tab.

## Tính năng theo từng mục

### 🔴 YouTube / SmartTube

- Giao diện sạch, **không quảng cáo**; **SponsorBlock** tự động bỏ qua đoạn tài trợ, quảng cáo, intro, outro…
- Xem được Trang chủ kể cả **chưa đăng nhập** (chế độ khách); đăng nhập để đồng bộ lịch sử xem, kênh đăng ký, video của tôi và danh sách phát — hỗ trợ **nhiều tài khoản** và chuyển tài khoản nhanh
- Hỗ trợ 8K, 60fps, HDR (tùy phần cứng); chỉnh tốc độ phát, chọn codec (AV01 / VP9 / AVC), chọn track âm thanh/phụ đề
- Xem **Shorts** bằng trình phát riêng, xem bình luận và **live chat** ngay trong trang phát
- **Tìm kiếm bằng giọng nói** ở hầu hết các tab, có lịch sử + gợi ý tìm kiếm
- **Cast** từ điện thoại lên TV/thiết bị cùng mạng: chọn thiết bị trong danh sách hoặc quét **mã QR**
- **Tải xuống ngoại tuyến** (giao diện cảm ứng): chọn độ phân giải video (MP4/WebM) hoặc **chỉ tải âm thanh**; tải chạy nền, tạm dừng/tiếp tục được, phát lại ngoại tuyến từ mục *Video đã tải* trong trang Tài khoản. File lưu ở `Movies/SuperOK` (âm thanh ở `Music/SuperOK`)
- **Lời bài hát đồng bộ** theo thời gian cho video nhạc (chạm vào dòng lời để tua tới câu đó)
- **Gemini AI trong trang phát** *(tùy chọn, cần API key Gemini của chính bạn)*: tóm tắt video, trích mốc thời gian bấm để tua, điểm chính và hỏi đáp dựa trên phụ đề

### 📺 IPTV / Stream

- Nhiều nguồn M3U: dán **URL trực tuyến** hoặc chọn **file cục bộ**; chuyển nguồn nhanh bằng một chạm; có thể **gộp nhiều nguồn** thành một danh sách kênh chung (toàn bộ hoặc một tập con tự chọn)
- **Tự động quét** bộ nhớ máy & USB tìm file `.M3U` / `.TXT` kênh IPTV
- Nhận file/link M3U được **chia sẻ từ app khác** (Send Files to TV, CX File Explorer…) — app tự thêm thành nguồn và mở tab Truyền hình
- Lịch phát sóng **EPG**: tự lấy từ playlist M3U đang dùng, kèm thêm được nguồn XMLTV bổ sung trong Cài đặt
- Nhóm kênh theo `group-title` trong M3U (Tất cả, Yêu thích…), đánh dấu kênh **yêu thích**, **ẩn kênh / ẩn nhóm** và khôi phục lại khi cần
- **Xem lại (Catchup/DVR)** các chương trình đã phát trên kênh có hỗ trợ
- **Đa server cho một kênh**: mỗi kênh có thể có nhiều server, app tự thử lại/chuyển server khi một server chết hoặc quá chậm; chuyển tay bằng picker trong hộp thoại Tuỳ chỉnh video
- **Multiview**: xem cùng lúc nhiều kênh trên một màn hình
- Trình phát chuyên sâu: tốc độ 0.25x–2.0x, **tua nhanh lặp** (2x→64x) bằng cách giữ phím Trái/Phải trên remote, hiển thị EPG đang phát/nghiệp vụ

### 🎬 Phim / VOD

- Hệ thống **plugin JS** (Rhino engine) + registry JSON — thêm nguồn phim **không cần cập nhật app**: cài từ link registry/plugin, hoặc dán link lạ rồi chọn *Thêm nguồn phim*
- **Tự động quét** bộ nhớ & USB tìm plugin `.JS` / `.JSON` phim
- Nguồn mặc định qua registry; các nguồn thường gặp như OPhim, KKPhim, Nguonc, Motchill, AnimeHay, BiluTV… (tùy registry đã cài trong máy)
- **Tìm kiếm đa nguồn cùng lúc** (kết quả hiện dần theo từng nguồn), lọc theo thể loại / quốc gia / năm / sắp xếp
- Trang chủ phim có **hero banner**, hàng phim theo chủ đề, phân trang tự động (infinite scroll)
- Chi tiết phim: điểm đánh giá, đạo diễn, diễn viên, tóm tắt, phim liên quan; nhiều **server & tập phim**, chuyển server/tập nhanh
- Ba kiểu trình phát phim: tự động / Media3 / WebView (tuỳ nguồn), xử lý cả link nhúng (embed) khó nhằn

### 📖 Tab Đọc

Một tab gồm **5 chế độ** (chuyển bằng combobox, app nhớ chế độ đang xem):

- **📰 Tin tức** — đọc báo cào trực tiếp trong app: VnExpress tích hợp sẵn; thêm nhiều báo khác (Tiền Phong, Dân Trí, Kenh14, 24h, Báo Mới…) bằng cách cài nguồn JS từ catalog trong *Quản lý nguồn*. Có chuyên mục, tìm kiếm, đọc bài kèm ảnh/video trong bài, và **nghe đọc bằng giọng đọc (TTS)** với highlight câu đang đọc
- **📚 Truyện & Tiểu thuyết** — truyện chữ từ các nguồn JS cài trong app, theo thể loại, có lịch sử đọc, tùy chỉnh cỡ chữ và nghe đọc TTS
- **🎨 Truyện tranh** — đọc truyện tranh dạng ảnh cuộn dọc, phóng to bằng hai ngón/chạm đúp, xem trước ảnh phóng lớn; chương có video kèm theo (nếu nguồn có) vẫn phát được
- **🎧 Sách nói** — nghe sách nói theo tập/track từ nguồn JS (catalog audio), nhớ tiến độ nghe
- **📕 Ebooks** — tự quét sách **EPUB/PDF** ngoại tuyến trong máy thành thư viện có bìa sách, mục Yêu thích, Lịch sử đọc và tiến độ đọc

Nguồn Đọc được cài/gỡ ngay trong app từ catalog (*⋮ → Quản lý nguồn*), đồng thời thêm được nguồn truyện tùy chỉnh bằng link.

### 🎮 Game

- Tab Game (ẩn mặc định — bật trong **Quản lý tab**), chơi game HTML5 bằng WebView toàn màn hình
- Hơn 10 nguồn game: Famobi, GameMonetize, GameVui, TroChoi24, Chơi Ngay, Y8, OkGameHay, Web Games, Play123, LEGO Kids, Poki, CrazyGames, GamePix, Playhop — mỗi nguồn lọc theo danh mục riêng, tìm kiếm theo website của nguồn
- Vào thẳng game: tự bỏ qua trang bấm Play, chặn quảng cáo/banner cookie và overlay đăng nhập của các cổng game
- **Điều khiển ảo tự chỉnh**: 1 joystick + nút tự thêm (chọn phím theo nhóm), kéo thả/chỉnh vị trí, kích thước, độ mờ; bố cục lưu **theo từng game + hướng màn hình**, có nhiều **cấu hình mẫu** đặt tên để áp dụng chéo
- Bong bóng menu nổi khi chơi: thoát, xoay màn hình, chỉnh **tỷ lệ hiển thị** (16:9, 19.5:9, 4:3, tùy chỉnh…), hiện điều khiển ảo, tải lại, ẩn bong bóng
- Yêu thích và lịch sử chơi dùng chung xuyên các nguồn

### 💬 Telegram Web

- Tab Telegram Web tích hợp trong app, giữ phiên đăng nhập (cookie), tự chọn UA máy tính cho màn hình ô tô và UA mobile cho điện thoại
- **Tải tệp từ Telegram** về thư mục `Download/Telegram`; màn *Tải về Telegram* theo dõi tiến trình, mở/chia sẻ/xóa tệp đã lưu
- Xem video trong Telegram ở chế độ toàn màn hình, gửi tệp đính kèm, và xin quyền micro/camera khi Telegram cần (cuộc gọi web)

### 📹 Dailymotion

- Xem và tìm kiếm video Dailymotion với bộ lọc sắp xếp; phát trong cùng trình phát với các mục khác

### 📂 Media trong máy

- Quét **video và nhạc** trong bộ nhớ trong/thẻ nhớ (MediaStore + các thư mục phổ biến như Movies, Download, DCIM, Music…), gồm cả các bản tải của chính Super OK
- Lọc **Tất cả / Video / Âm thanh**, tìm kiếm (gồm cả bằng giọng nói), sắp xếp và chọn nhiều file để xóa ngay trong app
- Phát nhạc với bìa album, hàng đợi phát, lặp lại và hình ảnh hóa âm thanh (visualizer); metadata file được cache để mở app nhanh hơn

### 🔗 Play URL / phát link trực tiếp

- Dán thẳng link **M3U8 / MP4 / trang nhúng (embed)** để phát ngay, hoặc dán một khối `#EXTINF` của M3U (một kênh, kèm logo/nhóm/header/DRM) không cần dòng `#EXTM3U`
- Có lịch sử các link đã phát; mở được từ tab Truyền hình (nút thêm liên kết trên thanh tab của trang phát) và từ menu chia sẻ của app khác

## Trình phát dùng chung

Áp dụng cho YouTube, IPTV, phim, Dailymotion, Media và Play URL trên giao diện cảm ứng:

- **Tìm kiếm ngay trong trang phát** (kênh/bài/tập khác) bằng nút kính lúp trên thanh tab — kết quả hiện dần theo từng nguồn phim, nhập là tìm, xem bằng giọng nói được
- **Mini player trong app + cửa sổ nổi PiP** của hệ thống: thu nhỏ video để duyệt tab khác, vuốt để đưa xuống PiP, phát tiếp không bị ngắt
- Trang phát dọc với player 16:9 dính trên cùng, danh sách kênh/bài/tập và EPG ở dưới; thông tin phía trên cũng cuộn theo khi vuốt
- Cử chỉ cảm ứng: vuốt trái/phải chỉnh độ sáng/âm lượng, chạm đúp hai bên để tua 10 giây, phóng to/thu nhỏ hình bằng hai ngón
- Phát **âm thanh nền** khi rời app (trên Android cũ không có PiP), **khôi phục tiến trình phát** (hỏi xem tiếp từ đoạn dở dang)
- Nhận link được chia sẻ từ app khác: link YouTube tự mở đúng video/kênh/playlist, link M3U tự thêm nguồn, link web lạ thì hỏi mở tại đây / trình duyệt nội bộ / làm nguồn / phát trực tiếp
- **Tìm bằng giọng nói thông minh**: nói tên kênh để mở kênh IPTV, nhắc "vietsub / thuyết minh / chiếu rạp" để tìm phim, còn lại tìm trên YouTube

## Cài đặt ứng dụng

- **Tài khoản YouTube**: đăng nhập/đổi nhiều tài khoản, xem lịch sử, kênh đăng ký, video của tôi, danh sách phát, hàng chờ phát lại
- **Quản lý nguồn**: IPTV (thêm/sửa/xóa M3U, nguồn EPG, chế độ tải dữ liệu Stream), nguồn phim VOD (plugin + registry), nguồn Đọc (báo/truyện/sách nói)
- **Ẩn/hiện tab**, **ẩn/hiện nhóm kênh**, quản lý kênh đã ẩn
- **SponsorBlock**, **phụ đề** (kiểu chữ/cỡ/màu/vị trí), **dịch phụ đề AI** và **giọng đọc phụ đề NGHI-TTS** (tải giọng, chỉnh tốc độ/âm độ — dùng chung cho phụ đề IPTV và đọc báo/truyện)
- **DNS** tùy chỉnh, engine mạng **Cronet / OkHttp / Mặc định**
- **Sao lưu & khôi phục** dữ liệu bằng file `.SOK` (cấu hình, yêu thích, nguồn… đóng gói vào thư mục Download)
- **Tự kiểm tra cập nhật** từ GitHub khi khởi động + nút *Kiểm tra Cập nhật* thủ công; nhận **thông báo từ nhà phát triển** qua GitHub
- Ghi **log hệ thống / logcat** để hỗ trợ chẩn đoán lỗi; màn hình giữ sáng khi đang tương tác

## Thiết bị tương thích

- ✅ **Hỗ trợ:** Android TV, Google TV, Chromecast with Google TV, Amazon Fire TV, NVIDIA Shield, TV box Android, điện thoại & máy tính bảng Android 5.0+, màn hình ô tô chạy Android (chế độ bố cục Android Auto)
- ❌ **Không hỗ trợ:** Samsung Tizen, LG webOS, Apple TV, iOS — các nền tảng không phải Android

## Cài đặt lên thiết bị

> ⚠️ Không tải Super OK từ cửa hàng ứng dụng hoặc trang web APK lạ — chỉ tải từ nguồn phát hành chính thức.

1. Tải file APK về điện thoại / máy tính.
2. Chuyển APK sang thiết bị TV bằng _Send Files to TV_, USB, hoặc cài qua ADB.
3. Bật **Cài đặt → Bảo mật → Nguồn không xác định** cho trình quản lý file.
4. Mở APK và cài đặt (nếu lỗi, kiểm tra dung lượng ổ đĩa trống).
5. Lần đầu mở app, chọn chế độ giao diện (TV, Mobile, Android Auto hoặc Tablet).

**Cập nhật:** app tự kiểm tra bản mới từ GitHub; tải bản mới nhất và cài đè — dữ liệu (kênh yêu thích, tài khoản, cài đặt, tiến độ đọc) được giữ nguyên.

## Build từ mã nguồn

**Yêu cầu:** JDK **17** (AGP 8.13.2 / Gradle 8.13, compile SDK 35), Android SDK. Thư mục còn trống sẽ tự được Gradle tải về khi build đầu tiên.

```sh
git clone <repo-url>.git
cd SuperOK
git submodule update --init
# Windows:  .\gradlew.bat :smarttubetv:installStstableDebug
# Linux/macOS:
./gradlew :smarttubetv:installStstableDebug
# Chỉ đóng gói APK (không cài vào máy):
./gradlew :smarttubetv:assembleStstableDebug
```

Một số unit test Robolectric cũ cần JVM 11 riêng cho tiến trình test; build và chạy app dùng JDK 17 như bình thường.

- Flavor `ststable` → tên app **Super OK** (package: `ok.super.stable`)
- Flavor `stbeta` → tên app **SmartTube beta** (package: `org.smarttube.beta`)
- Flavor `stfdroid` → bản F-Droid (package: `app.smarttube.fdroid`)
- ABI: `armeabi-v7a` + `arm64-v8a`, MultiDex bật, không minify (`minifyEnabled false`)
- Tên file APK đầu ra dạng `Super_OK_v<phiên-bản>_<yyyyMMddHHmm>.apk`
- Tuỳ chọn: đặt `google-services.json` (bật Crashlytics cho flavor ststable/stbeta) và `keystore.properties` (ký bản release); thiếu vẫn build debug được

## Cấu trúc dự án

| Module | Vai trò |
|---|---|
| `smarttubetv` | Ứng dụng chính: giao diện TV + Mobile/Tablet/Auto, trình phát, game, tab Đọc, Telegram Web, tải xuống |
| `common` | Dùng chung: lõi SmartTube, nguồn IPTV/EPG, plugin phim, parser đọc báo/truyện/sách nói/ebook, cài đặt |
| `launcher` | Launcher cho Android TV |
| `SharedModules`, `MediaServiceCore` | Submodule dùng chung (tiện ích + lõi dịch vụ YouTube) |
| `exoplayer-amzn-2.10.6` | ExoPlayer nền tảng trình phát |
| `chatkit`, `leanback-1.0.0`, `fragment-1.1.0`, `filepicker-lib`, `doubletapplayerview`, `slidableactivity`, `m3u` | Các thư viện UI/phụ trợ đóng gói kèm |

## FAQ

### Q: Videos bị buffering nhiều
A: Thử đổi DNS mã hóa (ví dụ NextDNS), giảm độ phân giải, hoặc chuyển codec sang AVC trong Cài đặt trình phát. Có thể đổi engine mạng (Cronet/OkHttp) trong Cài đặt → Trình xử lý mạng.

### Q: Phim không phân giải được dữ liệu ("Lỗi phân giải dữ liệu")
A: Nguồn phim có thể thay đổi cấu trúc trang. Thử đổi sang plugin/nguồn phim khác, cập nhật file plugin/registry mới nhất, hoặc chuyển kiểu trình phát phim (Media3/WebView) trong Quản lý nguồn phim.

### Q: Không phát được video do codec không hỗ trợ
A: Chọn codec **VP9** hoặc **AVC** thay vì AV01 (AV01 chỉ hoạt động trên thiết bị hỗ trợ phần cứng mới).

### Q: Không thấy tab Stream / Phim / Game / Đọc đâu cả
A: Các tab này ẩn mặc định. Vào **Cài đặt → Quản lý tab** và bật tab muốn dùng; Cài đặt luôn hiển thị.

### Q: Tab Đọc trống / không có báo, truyện nào để chọn
A: Ngoài VnExpress tích hợp sẵn, báo/truyện/sách nói được cài từ catalog ngay trong tab Đọc (*⋮ → Quản lý nguồn*). Cần kết nối mạng để tải danh sách nguồn lần đầu.

### Q: Ebook ngoại tuyến không thấy sách của tôi
A: Thư viện Ebooks quét file **EPUB/PDF** trong máy. Hãy cấp quyền đọc bộ nhớ (Android 13+ cần quyền Media) rồi quét lại thư viện; sách DRM có khóa thường không mở được.

### Q: Tôi có thể thêm nguồn phim / playlist của riêng mình không?
A: Có. Playlist IPTV: thêm URL M3U hoặc file cục bộ trong Cài đặt (hoặc chia sẻ file/link M3U từ app khác vào Super OK). Nguồn phim: thêm plugin JS/registry JSON, hoặc tự động quét máy tìm file `.JS`/`.JSON`.

### Q: Có thể cài trên điện thoại / máy tính bảng / màn hình ô tô không?
A: Có. Khi mở lần đầu, chọn **Mobile**, **Tablet** hoặc **Android Auto**; đổi lại bất cứ lúc nào trong Cài đặt → Chế độ giao diện.

### Q: Cần tài khoản YouTube để xem không?
A: Không bắt buộc — chế độ khách vẫn xem được Trang chủ và tìm kiếm. Đăng nhập giúp đồng bộ lịch sử, đăng ký kênh và danh sách phát của bạn.

### Q: Tải video trên Telegram không được / tải xuống bị dừng
A: Cấp quyền thông báo và bộ nhớ khi app hỏi; file Telegram được lưu ở `Download/Telegram`, video tải từ YouTube ở `Movies/SuperOK`. Tải xuống YouTube có thể tạm dừng/tiếp tục từ màn *Video đã tải*.

## Giấy phép

Mã nguồn được phân phối theo giấy phép **MIT** — xem [LICENSE](./LICENSE). Super OK phát triển trên nền SmartTube của yuliskov và các thư viện mã nguồn mở kèm theo.

Super OK không chịu trách nhiệm về nội dung từ các dịch vụ bên thứ ba (YouTube, nguồn IPTV/phim/báo/truyện/game do người dùng tự thêm…); hãy tuân thủ quy định pháp luật tại địa phương.
