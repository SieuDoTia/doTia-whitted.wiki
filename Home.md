![Ảnh số 808 từ ''Thế Giới Trái Banh: Tập 0''](https://github.com/SieuDoTia/doTia-whitted/blob/master/ThếGiớiTráiBanh_Tập0_0808.png)
# Xin Chào Đến Wiki Của Dò Tia!
''Dò tia'' là chương trình dò tia cho học sinh và đề tử học hỏi về đồ họa. Tôi viết nó bằng ngôn ngữ C cho dễ dẫn đến máy vi tính khác. Nó kết xuất một dãy ảnh cho phim ngắn cho chiếu 24 ảnh/giấy.

Nó kết xuất ảnh sang dạng ảnh EXR. Khác với dạng ảnh phổ biến nh JPG và PNG, EXR có chế độ không nén dữ liệu gốc cho nên có thể viết bộ phần kết xuất tệp EXR rất dễ và không cần nhờ thư viện mã nguồn ngoài. Tiếp chất lượng EXR cao hơn JPG và PNG. Chỉ có vấn đề nhiều phần mềm chưa hỗ trợ tệp EXR.

Mới có 2 tập làm xong:
* Tập 0: dài 64 giây, (1536 ảnh)
* Tập 1: dày 83,33 giây (2000 ảnh)

## Vật Thể
Đa số vật thể là đối tượng toán học, không xây lên từ tam giác. Hiện tại có:
* Hình Cầu
* Mặt Phẳng
* Hợp
* Hình Trụ
* Hình Nón
* Mặt Hyperbol
* Mặt Parabol
* Tứ Diện
* Bát Diện
* Kim Tư Tháp
* Dốc
* Nhị Thập Diện
* Sao Gai
* Mặt Sóng

Còn có hai vật thể đặc biệt
* Vật Thể Bool - được ''khắc'' vật thể với nhau
* Vật Thể Ghép - hai vật thể trở lên tạo lên một vật thể

## Lý Thuyết Dò Tia
Chương trình này dùng giải thuật Whitted từ 1980 vì áp dụng dơn giản (so với Truyền Áng Sáng Metropolis) và nó kết xuất kiểu ''đồ họa vi tính cổ đại'' rất đẹp, khác với phần mềm dò tia phổ biến hiện đại.

### Tọa Đồ Máy Quay Phim

![Tọa đồ cho màn ảnh](https://github.com/SieuDoTia/doTia-whitted/blob/master/MinhHoaLyTuyet/Tọa%20Đồ%20Máy%20Quay %20Phim.svg)

### Màn Ảnh
Màn ảnh được chia thành một mảng ô điểm ảnh. Giải thuất tia dùng các ô này để biết hướng phát tia đầu tiên trong cảnh.
![Tọa đồ cho màn ảnh](https://github.com/SieuDoTia/doTia-whitted/blob/master/MinhHoaLyTuyet/Dò%20Tia%20Màn%20Ảnh.svg)

### Cao Điểm
Cao Quang
Tôi quên giải thích về lý thuyết cho cao qung. Cao quang là điểm sáng ưa thấy trên mặt vật thể bóng như hòn bi, gọt nước, v.v. Nó xuật hiện tại khi ánh sáng từ nguồn ánh sáng phản xạ thẳng đến mặt của chúng ta. Cho chương trình dò tia, vì chúng ta phát tia ra từ máy quay phim, vật thể có cao quang khi tia từ máy quay phim phản xạ đến nguồn ánh sáng (xem sơ đồ). Để tính hướng tia phản xạ gần đến nguồn ánh sáng tới mức nào, xài tích vô hướng tia phàn xạ p với hướng tia ánh sáng:
''c'' = -('h' • 'p') nếu -tích > 0
''c'' = 0 nếu -tích ≤ 0
''c'' - sức cao quang
''h'' - hướng tia ánh sáng (đơn vị hóa)
''p'' - hướng tia phản xạ từ mặt vật thể (đơn vị hóa)

Tại sao có dấu âm? Vì hướng tia nguồn ngược hướng với tia phản xạ. Nếu c âm cho điểm nào trên mặt, điểm đó không thể thấy nguồn ánh sáng và cao quang phải = 0. Thặt nếu làm kiểu này điểm quang sẽ rất rộng và không xem như sư thật. Một cách giải quyết vấn đề này làm dùng hàm số lũy thừa như vậy:
''c'' = {-('h' • 'p')}^'n' nếu ''c'' > 0
''c'' = 0 nếu ≤ 0
''n'' - số lũy thừa hay mũ
và chọn giá trị 'hợp ý' cho n. Tôi thường xài n = 250. Giá trị cành cao sẽ làm cao quanh nhỏ hơn. Sau biết c rồi, nhân với màu ánh sáng cho tính màu cao quang:
màuCaoQuang = c*màuÁnhsáng

Bạn củng có thể làm n là hàm số của tỉ số phản xạ mặt của vật thể nữa. Tỉ số phản xạ gần 1,0 n được giá trị lớn và gần 0,0 được giạ trị nhỏ và giảm độ sáng của cao quang. Hiệu ứng này là 'xảo thuật' hơn vật lý!
