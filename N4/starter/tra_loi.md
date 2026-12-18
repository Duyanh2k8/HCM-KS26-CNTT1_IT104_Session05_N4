### Họ và tên: Nguyễn Ngọc Duy Anh
### Lớp: HCM-KS26-CNTT1

1. Số tệp phông thẻ Network
- index.html: 5 tệp phông
    + https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTEKVt8k.woff2
    + https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v-6QU82RHaA.woff2
    + https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTEKVt8m1ow.woff2
    + https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9KQU82RHaBBX.woff2
    + https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9aQU82RHaBBX.woff2
- dat-lich.html: 6 tệp phông
    + https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTEKVt8k.woff2
    + https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTEKVt8m1ow.woff2
    + https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v-6QU82RHaA.woff2
    + https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9KQU82RHaBBX.woff2
    + https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9aQU82RHaBBX.woff2
    + https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTEKVt8m1ow.woff2

Số tệp không bằng số độ đậm: Google chia mỗi phông thành nhiều tệp theo bảng chữ (latin, latin-ext, vietnamese, ...), và trình duyệt chỉ tải các bảng chữ mà trang dùng. Lexend và Literata có thể dùng một tệp cho nhiều độ đậm; số tệp đo được ở trên có thể thay đổi khi Google cập nhật.

2. Rendered Fonts
- index.html:
    + `header p.site-name`: Literata-Bold (Literata, custom)
    + `h1`: Literata-Bold (Literata, custom)
    + `h2`: Literata-Bold (Literata, custom)
    + `nav a`: Lexend-Medium (Lexend, custom)
    + `th`: Lexend-Medium (Lexend, custom)
    + `.price`: Lexend-Medium (Lexend, custom)
    + `main p`: Lexend Regular (Lexend, custom)
    + `footer`: Lexend Regular (Lexend, custom)
- dat-lich.html:
    + `header p.site-name`: Literata-Bold (Literata, custom)
    + `h1`: Literata-Bold (Literata, custom)
    + `nav a`: Lexend-Medium (Lexend, custom)
    + `label`: Lexend-Medium (Lexend, custom)
    + `footer`: Lexend Regular (Lexend, custom)

Ô nhập `#ho-ten` trên dat-lich.html: dùng Arial (ArialMT), không phải Literata hoặc Lexend. Nguyên nhân: đây là control form; kiểu dáng mặc định của trình duyệt cho ô nhập không kế thừa phông từ `body`, nên nó dùng phông UA Arial (13.3333px, weight 400). Nhãn `label[for="ho-ten"]` khác phông vì nhãn là phần tử văn bản bình thường và kế thừa Lexend (được đặt `font-weight: 500` trong CSS).