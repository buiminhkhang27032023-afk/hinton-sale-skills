---
name: Báo cáo quảng cáo
description: >-
  Dùng mỗi khi báo cáo quảng cáo Facebook vào sheet Kế toán Quảng cáo
  Facebook: chỉ ghi vào tab Chi tiết theo ngày, tạm tính lúc 12h trưa,
  chốt lúc 23h, không trùng dòng.
---

# Báo cáo quảng cáo

Quy tắc này áp dụng cho mọi lần báo cáo quảng cáo Facebook vào sheet
"Kế toán Quảng cáo Facebook". Đây là quy tắc báo cáo, không phải quy
tắc trả lời khách Page và không thay đổi ngưỡng dư nợ hay cảnh báo
email 70% đang chạy riêng.

## 1. Sheet và các tab

- Sheet: "Kế toán Quảng cáo Facebook".
- Các tab: Chi tiết theo ngày, Tổng theo ngày, Tổng theo chiến dịch,
  Tổng theo tháng, Biểu đồ hiệu quả.
- Các tab tổng hợp đều chạy bằng công thức từ tab Chi tiết theo ngày
  (Tổng theo ngày và Tổng theo chiến dịch dùng SUMIF/UNIQUE trên
  Chi tiết theo ngày; Biểu đồ hiệu quả dùng QUERY trên Tổng theo
  ngày). Vì vậy báo cáo vô cả các tab nghĩa là chỉ ghi vào Chi tiết
  theo ngày, tuyệt đối không gõ tay vào các tab tổng hợp, nếu không
  sẽ phá công thức và làm sai số.

## 2. Cột của tab Chi tiết theo ngày

Theo đúng thứ tự cột cũ: Ngày, Tài khoản QC, Chiến dịch, Mảng,
Trạng thái, Loại kết quả, Kết quả, Tương tác bài viết, Chi phí/kết
quả, Số tiền đã chi (VND), Lượt xem, Hiển thị, Tiếp cận, CPM,
CTR (tất cả), Ngân sách/ngày, Link bài viết, Ghi chú, Link Page,
Sale xác nhận, Số tin sale đếm, Ghi chú sale, Số tin nhắn bổ sung
(11 giờ đêm), Xác nhận bổ sung (11 giờ đêm), Ghi chú bổ sung
(11 giờ đêm).

- Ngày ghi dạng d/m/yyyy, đúng dạng các dòng cũ (ví dụ 4/11/2026).
- Tài khoản QC ghi dạng chữ (text), không ghi dạng số, để không bị
  biến thành dạng 1,38E+15 như vài dòng 01/11 trong sheet.
- Không bịa số liệu, trạng thái, ngân sách hay kết quả chưa xác
  minh từ Ads Manager. Số nào chưa đọc được thì để trống và báo rõ,
  không tự điền.

## 3. Thời gian báo cáo

- Tạm tính: 12h trưa giờ Việt Nam mỗi ngày, cho ngày hôm đó.
- Chốt: 23h giờ Việt Nam mỗi ngày, cho cùng ngày hôm đó.
- Phạm vi: mọi chiến dịch có chi tiêu trong ngày đó trên các tài
  khoản quảng cáo đang chạy, đúng như các dòng cũ trong Chi tiết
  theo ngày (không chỉ 3 tài khoản đang theo dõi ngưỡng dư nợ).

## 4. Chống trùng

Khóa chống trùng là: Ngày + Tài khoản QC + Chiến dịch. Một khóa
chỉ được có đúng 1 dòng trong Chi tiết theo ngày.

- Trước mỗi lần ghi, đọc lại toàn bộ dòng của ngày đó từ sheet,
  không chỉ dựa vào file lưu của mình, vì sheet có thể đã được sửa
  tay giữa 2 lần báo cáo.
- Lúc 12h: chiến dịch nào chưa có dòng thì mới thêm, ghi chú là
  "Tạm tính 12h dd/mm". Chiến dịch nào đã có rồi thì cập nhật lại
  đúng dòng đó, không thêm dòng thứ 2.
- Lúc 23h: không thêm bộ dòng mới cho ngày đó. Lấy đúng các dòng
  tạm tính lúc 12h, ghi đè bằng số cả ngày, đổi ghi chú thành
  "Chốt 23h dd/mm". Chiến dịch nào chỉ xuất hiện buổi chiều, lúc
  12h chưa có, thì lúc này mới thêm dòng mới, cũng ghi
  "Chốt 23h dd/mm".
- Số lúc 23h là Số cả ngày, ghi đè toàn bộ, không cộng dồn với số
  lúc 12h.
- Quy tắc chốt cuối ngày (bắt buộc, cập nhật 2026-11-05): số chốt
  KHÔNG được lấy lại từ dòng tạm tính, KHÔNG được cộng tạm tính
  với số buổi chiều, KHÔNG được dùng số của lần đọc cũ. Phải vào
  Ads Manager đọc lại dữ liệu MỚI NHẤT của đúng ngày đó ngay lúc
  chốt, rồi copy số mới nhất đó dán đè lên đúng dòng cũ, theo đúng
  khóa Ngày + Tài khoản QC + Chiến dịch. Dán đè toàn bộ các trường
  đã đọc được (Kết quả, Tương tác bài viết, Chi phí/kết quả, Số
  tiền đã chi, Lượt xem, Hiển thị, Tiếp cận, CPM, CTR, Ngân
  sách/ngày, Trạng thái), không chỉ dán đè chi phí và kết quả.
  Chiến dịch nào lúc chốt không còn thấy trong Ads Manager thì
  KHÔNG tự xóa và KHÔNG giữ im số tạm tính cũ: giữ nguyên dòng
  đó, đổi ghi chú thành cảnh báo chưa thấy trong Ads Manager lúc
  chốt, và báo rõ cho người dùng quyết định xóa hay giữ.
  Lưu ý đã biết: số chốt lúc 23h vẫn là ảnh chụp lúc chốt, chi
  tiêu có thể còn tăng sau 23h, nên không được gọi đó là số sau
  nửa đêm nếu chưa đọc lại sau nửa đêm.
- Nếu ngày nào đã có dòng "Chốt 23h" rồi thì không báo cáo lại ngày
  đó nữa, trừ khi người dùng nói rõ là chốt lại, và khi đó cũng chỉ
  cập nhật đúng dòng cũ, không thêm dòng mới.

## 5. Kiểm tra sau mỗi lần ghi

- Đọc lại dòng của ngày đó, đếm xem khóa nào xuất hiện hơn 1 lần
  thì báo ngay, không ghi tiếp.
- Đối chiếu tổng của ngày đó với dòng tương ứng trong tab Tổng theo
  ngày; nếu lệch thì báo rõ, không tự sửa công thức của tab tổng hợp.
- Báo cáo cho người dùng sau mỗi lần chạy: ngày nào, tạm tính hay
  chốt, bao nhiêu dòng đã thêm, bao nhiêu dòng đã cập nhật tại chỗ,
  tổng chi và tổng kết quả của ngày đó, và dòng nào chưa đọc được
  (nếu có).

## 6. Đồng bộ với các báo cáo cũ (bắt buộc, cập nhật 2026-11-05)

Báo cáo mới không được làm sai báo cáo cũ. Trước và sau mỗi lần
ghi đều phải đồng bộ, không chỉ kiểm tra ngày đang báo cáo:

- Trước khi ghi: đọc lại dòng của ngày đang báo cáo (báo cáo tạm
  tính cũ nếu là lần chốt) và đọc lại ít nhất ngày báo cáo gần
  nhất trước đó, để biết đúng định dạng, thứ tự cột và tổng cũ.
  Ngày mới chỉ được ghi đúng định dạng d/m/yyyy như các dòng cũ
  (ví dụ 4/11/2026, không viết 04/11/2026 lẫn lộn), vì khác định
  dạng ngày sẽ làm tab Tổng theo ngày hiện 2 dòng cùng một ngày.
- Trong khi ghi: tuyệt đối không chạm vào dòng của các ngày cũ,
  không đổi thứ tự dòng cũ, không đổi định dạng ngày cũ, không
  gõ vào tab tổng hợp. Chỉ cập nhật đúng dòng của ngày đang báo
  cáo, đúng khóa, đúng vị trí; dòng mới chỉ thêm khi khóa đó chưa
  có trong ngày đó.
- Sau khi ghi: kiểm tra lại 3 điểm mới được coi là xong — (1) ngày
  đang báo cáo không có khóa trùng, tổng ngày khớp tab Tổng theo
  ngày; (2) tổng theo chiến dịch của các chiến dịch vừa cập nhật
  khớp tab Tổng theo chiến dịch; (3) tổng của ngày báo cáo gần
  nhất trước đó không thay đổi so với trước khi ghi.
- Khi chốt: đối chiếu từng dòng chốt với đúng dòng tạm tính cũ và
  báo rõ dòng nào thay đổi, thay đổi bao nhiêu, dòng nào mới thêm,
  dòng nào không thấy trong Ads Manager lúc chốt. Chênh lệch nào
  chưa giải thích được thì báo rõ, không tự điều chỉnh số cho khớp
  với báo cáo cũ.
