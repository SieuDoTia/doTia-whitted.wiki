# Lý Thuyết Dò Tia Whitted
Có nhiều cách cho vẽ ảnh trong lĩnh vực đồ họa. Một cách vẽ để lắm là "dò tia". Ý kiến này rất đơn giản, phát tia ra từ một điểm và xem nó trúng vật thể nào gần nhất, tô màu theo màu vật thể và hướng tia nguồn ánh sáng từ điểm đó.

Chương trình này dùng giải thuật Whitted từ 1980 vì áp dụng dơn giản (so với Truyền Áng Sáng Metropolis) và nó kết xuất kiểu ''đồ họa vi tính cổ đại'' rất đẹp, khác với phần mềm dò tia phổ biến hiện đại.

### Tọa Đồ Máy Quay Phim
![Tọa đồ cho màn ảnh](https://github.com/SieuDoTia/doTia-whitted/blob/master/MinhHoaLyTuyet/Tọa%20Đồ%20Máy%20Quay %20Phim.svg)

Trước phải chọn định hướng tọa độ. Tôi chọn trục x chỉ phía phải, trục y chỉ thẳng lên, và trục z chỉ đến phía chúng tôi (giống tọa độ OpenGL, nếu bạn không biết OpenGL là cái gì, làm ơn lên mạng và tìm kiếm nó đi).

Tiếp chọn điểm nhìn cho máy quay phim và hướng nó sẽ xem. Cho chương trình này tôi đặt điểm nhìn tại (0; 0; 10) và nhìn hướng âm _z_, vectơ (0; 0; -1). Phần mềm công nghiệp nên có khả năng cho người dùng đổi điểm và hướng nhìn mà cho bài tập này chúng tôi sẽ không quan tâm vấn đề này.

### Màn Ảnh
Màn ảnh được chia thành một mảng ô điểm ảnh. Giải thuất tia dùng các ô này để biết hướng phát tia đầu tiên trong cảnh.
<br>![Tọa đồ cho màn ảnh](https://github.com/SieuDoTia/doTia-whitted/blob/master/MinhHoaLyTuyet/Dò%20Tia%20Màn%20Ảnh.svg)</br>

### Dữ Liệu Màu
Để vẽ hình trong vị tính chúng tôi cần có một phương pháp nào cho giữ thông tin màu. Màn vô tuyến và ví tính thường dùng ba màu để chiếu ảnh: đỏ, lục, xanh. Mỗi màu được gọi là "kênh" màu hay "thành phần" màu (ba giá trị chung cũng được gọi vectơ màu, hay tọa độ màu trong không gian đỏ, lục, và xanh!).

Tệp dạng hình ảnh như PNG hay JPEG ưa xài 8 hay 16 bit cho mỗi kênh. Nếu xài 8 bit, có thể biểu diễn giá trí 0 đến 2<sup>8</sup> - 1 hay 255 (0 là không sáng và 255 là sáng nhất). Nghĩa là co 256 giá trị số nguyên khác nhau cho mỗi điểm ảnh trong mỗi kênh. Nếu kèm 3 kênh với nahu có 24 bit được biểu diễn giá trị 0 đến 2<sup>24</sup> - 1, tức là 16 777 216 màu khác nhau. Cho công việc hàng ngày trên mạng số lượng màu này cứ đủ.

Cho công nghệ như điện ảnh và phim, hế thống này không đủ đâu. Vấn đề xuất hiện liên nếu cần chỉnh độ sáng và độ tối màu nhiều. Đầu thế kỷ 21 có một tếp chuẩn khác gọi EXR dùng 16 bit hay 32 bit số thật đổng phẩy, dùng giá trị số thật từ 0,0 đến 1,0 (thực cũng có biển diễn giá trị hơn 1,0 và âm nữa!). Vì xài số thật đổng phẩy có thể chỉnh độ sáng và tối nhiều mà còn giữ chất lượng ảnh. Khuyết điểm là tệp ảnh to hơn: 16 bit gấp đôi 8 bit còn 32 bit gấp 4 lần!

Cho chương trình dò tia này chúng ta sẽ dùng kiểu số thật đổng phẩy vì chương trình sẽ tính màu bằng giá trị số thật, không cần đổi sang số nguyên. Còn nữa tệp EXR không yêu cầu nén ảnh như PNG hay JPEG, viết mã nguồn lưu tệp EXR sẽ dễ hơn.

### Tán Xạ
Tán xạ (hay khuếch xạ?) là ánh sáng phản xạ ngẫu nhiên từ mặt vật thể. Xem vật thể không bóng, bạn nhìn thấy gì đây? Nó có màu và bóng tối nhưng không thể thấy hình của vật thể xung quanh. Ánh sáng từ nguồn ánh sáng và bị phản xạ mà không có hướng nhất định, gọi là tán xạ ánh sáng. Mặt của đồ không bóng thường không mền và tại cỡ kích vi mô không đục toàn phần, cho nên ánh sáng trúng mặt như vậy được phản xạ nhiều lần đến không biết nó đến từ hướng nào. 

Một cách mô phòng hiện tượng này xài tích vô hướng pháp tướng mặt và hướng tia áng sáng đến bằng cộng thức:
<br>_m_ = -(**h** • **n**) nếu -tích > 0</br>
<br>_m_ = 0 nếu -tích ≤ 0</br>
<br>_m_ - sức tán xạ</br>
<br>**h** - hướng tia ánh sáng (đơn vị hóa)</br>
<br>**n** - pháp tuyến (đơn vị hóa)</br>
còn phải có dấu trừ vì hướng tia từ nguồn ánh sáng nghịch hướng với pháp tuyến mặt. Nếu -(**h** • **n**) âm, nghĩa là điểm đó trên mặt không thể thấy nguồn ánh sáng và nên tô một màu cho bóng tối. Sau biết _m_, nhân _m_ với màu vật thể tô màu cho điểm đó.
<br><code>màuTanXa = _m_ * màuVậtThe</code></br>

Nếu nguồn ánh sáng không màu trắng bạn có thể nhân màu ánh sáng nữa
<br><code>màuTanXa = màuTanXạ * màuÁnhSáng</code></br>

Để tránh bóng tối qúa đèn, tôi cộng một chút màu của vật thể như đây:
<br><code>màuTanXa = màuTánXạ + 0,05 * màuVậtThể</code></br>

Cộng thêm màu vật thể sẽ làm đồ vật sáng hơn một chút nhưng tôi thấy cái đó không tạo vấn đề gì.

### Phản Xạ
Phản Xạ
Khi ánh sáng trúng mặt nào bóng, nó sẽ phẳng xạ. Góc giữa vectơ phản xạ và pháp tuyến mặt bằng góc giữa pháp tuyến mặt và hướng ánh sáng trúng mặt (xem sơ đồ). Để tính vectơ phản xạ:
<br>1) tính tích vô tuyến vectơ pháp tuyến (đơn vị hóa) với vectơ ánh sáng trúng (không đơn vị hóa)</br>
<br>2) nhân giá trị tích vô tuyến với pháp tuyến cho được thành phần của vectơ trúng vuông góc với mặt.</br>
<br>3) nhân 2 và trừ thành phần Viết bằng toán vectơ:</br>
<br>**p** = **a** - 2 (**n** • **a**) **n**</br>
<br>**p** - vectơ phản xạ</br>
<br>**a** - vectơ ánh sáng (hướng tia ánh sáng)</br>
<br>**n** - pháp tuyến (đơn vị hóa)</br>

### Khúc Xạ
Khúc xạ hơi khó hơn phản xạ. Nhờ cộng thức khúc xạ cho tính hướng vectơ khúc xạ:
<br>_c_<sub>1</sub> sin _θ_<sub>1</sub> = _c_<sub>2</sub> sin _θ_<sub>2</sub></br>
<br>_c_<sub>1</sub> - chiết suất mối trường 1</br>
<br>_c_<sub>2</sub>- chiết suất mối trường 2</br>
<br>_θ_<sub>1</sub> - góc giữa vectơ ánh sáng và pháp tuyến</br>
<br>_θ_<sub>2</sub> - góc giữa vectơ khúc và pháp tuyến ngược chiều</br>

Trước đơn vị hóa hướng ánh sáng **a**. Tính thành phần tiếp tuyến với mặt:
<br>**a** - (**a** • **n**) **n**</br>
Đồ dài của nó = sin _θ_<sub>1</sub>. Vì sau? Bởi đồ dài |**a**| = 1 (trước đã yêu cầu đơn vị hóa **a**), tích vô hướng
(**a** • **n**) = cos _θ_<sub>1</sub>. chúng tôi có thể tính đồ dài cạnh cuối. Nhớ
<br>(sin _θ_<sub>1</sub>)<sup>2</sup> + (cos _θ_<sub>1</sub>)<sup>2</sup> = 1</br>
hay
<br>√[1 - (cos _θ_<sub>1</sub>)<sup>2</sup>] = sin _θ_<sub>1</sub></br>

Tôi đã vẽ hình tam giác dưới cho xem. Chỉ cần áp dụng cộng thức khúc xạ và tính đồ dài của thành phần songๆ mặt của vectơ khúc xạ **k**:
<br>sin _θ_<sub>2</sub> = sin _θ_<sub>1</sub> * _c_<sub>1</sub>/_c_<sub>2</sub></br>

Vì |**a** - (**a** • **n**)**n**| = sin _θ_<sub>1</sub> chỉ cần phóng to thành phần songๆ mặt vectơ ánh sáng như này:
<br>[**a** - (**a** • **n**) **n**] * _c_<sub>1</sub>/_c_<sub>2</sub>)<sup>2</sup></br>

Khúc tiếp là tính thành phần vuông góc mặt hay nghịch hướng với pháp tuyến mặt -n. Đây không khó đâu vì chúng tôi biết độ dài thành phần songๆ mặt và đồ dài |**k**| = 1, cho nên đồ dài cho thành phần vuộng góc mặt là:
<br>√[1 - (sin _θ_<sub>2</sub>)<sup>2</sup>] = √[1 - (sin _θ_<sub>1</sub> * _c_<sub>1</sub>/_c_<sub>2</sub>)<sup>2</sup>]</br>
hay
<br>√[1 - ({**a** - (**a** • **n**) **n**} * _c_<sub>1</sub>/_c_<sub>2</sub>)<sup>2</sup>]</br>
Cho thành phần vuông mặt:
<br>-**n** √[1 - ({**a** - (**a** • **n**) **n**} * _c_<sub>1</sub>/_c_<sub>2</sub>)<sup>2</sup>]</br>

Kết qủa cuối cho vectơ khúc xạ **k**:
<br>[**a** - (**a** • **n**) **n**] * _c_<sub>1</sub>/_c_<sub>2</sub> - **n** √[1 - ({**a** - (**a** • **n**) **n**} * _c_<sub>1</sub>/_c_<sub>2</sub>)<sup>2</sup>]</br>

Cẩn Thận: Nếu chiết suất _c_<sub>1</sub> > _c_<sub>2</sub>, đồ dài thành phần vuông mặt **k** có thể là số ảo vì:
<br>[1 - ({**a** - (**a** • **n**) **n**} * _c_<sub>1</sub>/_c_<sub>2</sub>)<sup>2</sup>] < 0</br>
Nếu _c_<sub>2</sub> < _c_<sub>1</sub> nên tính gía trị này trước và nếu < 0 tia ánh sáng sẽ không khúc xạ mà sẽ phản xạ, nên dùng cộng thức phản xạ thay thể!

### Cao Điểm
Cao Quang
Tôi quên giải thích về lý thuyết cho cao qung. Cao quang là điểm sáng ưa thấy trên mặt vật thể bóng như hòn bi, gọt nước, v.v. Nó xuật hiện tại khi ánh sáng từ nguồn ánh sáng phản xạ thẳng đến mặt của chúng ta. Cho chương trình dò tia, vì chúng ta phát tia ra từ máy quay phim, vật thể có cao quang khi tia từ máy quay phim phản xạ đến nguồn ánh sáng (xem sơ đồ). Để tính hướng tia phản xạ gần đến nguồn ánh sáng tới mức nào, xài tích vô hướng tia phàn xạ p với hướng tia ánh sáng:
<br>_c_ = -(**h** • **p**) nếu -tích > 0</br>
<br>_c_ = 0 nếu -tích ≤ 0</br>
<br>_c_ - sức cao quang</br>
<br>**h** - hướng tia ánh sáng (đơn vị hóa)</br>
<br>**p** - hướng tia phản xạ từ mặt vật thể (đơn vị hóa)</br>

Tại sao có dấu âm? Vì hướng tia nguồn ngược hướng với tia phản xạ. Nếu c âm cho điểm nào trên mặt, điểm đó không thể thấy nguồn ánh sáng và cao quang phải = 0. Thặt nếu làm kiểu này điểm quang sẽ rất rộng và không xem như sư thật. Một cách giải quyết vấn đề này làm dùng hàm số lũy thừa như vậy:
<br>_c_ = {-(**h** • **p**)}<sup>n</sup> nếu _c_ > 0</br>
<br>_c_ = 0 nếu ≤ 0</br>
<br>_n_ - số lũy thừa hay mũ</br>
và chọn giá trị 'hợp ý' cho n. Tôi thường xài _n_ = 250. Giá trị cành cao sẽ làm cao quanh nhỏ hơn. Sau biết _c_ rồi, nhân với màu ánh sáng cho tính màu cao quang:
<br><code>màuCaoQuang = c * màuÁnhsáng</code></br>

Bạn củng có thể làm n là hàm số của tỉ số phản xạ mặt của vật thể nữa. Tỉ số phản xạ gần 1,0 n được giá trị lớn và gần 0,0 được giạ trị nhỏ và giảm độ sáng của cao quang. Hiệu ứng này là 'xảo thuật' hơn vật lý!