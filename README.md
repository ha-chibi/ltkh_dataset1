# Phân tích doanh thu và danh mục sản phẩm trên sàn thương mại điện tử Olist (Brazil)

Bài tập lớn môn **Lập trình Khoa học Dữ liệu**.

## Thông tin sinh viên

| Họ tên | Mã sinh viên |
|---|---|
| Nguyễn Hà Chi | A52529 |

**Các đầu việc chính đã thực hiện**
- Chọn đề tài và bộ dữ liệu Olist, xác định 5 file cần dùng và phạm vi phân tích (đơn `delivered`, 01/2017 – 08/2018).
- Đọc và giới thiệu dữ liệu: ý nghĩa thuộc tính, kích thước, kiểu dữ liệu, thống kê cơ bản.
- Làm sạch dữ liệu: kiểm tra trùng lặp, dữ liệu thiếu, trạng thái đơn, phạm vi thời gian và ngoại lệ về giá (giữ lại kèm lý do).
- Ghép 4 bảng, tạo thuộc tính mới (tháng, thứ, buổi, nhóm giá, phí vận chuyển/giá), đối chiếu doanh thu với bảng thanh toán và kiểm tra số dòng sau mỗi bước.
- Xây dựng 12 câu hỏi phân tích bằng `groupby`, sắp xếp, lọc và pivot table.
- Vẽ 7 biểu đồ kèm nhận xét dựa trên số liệu.
- Viết kết luận, đề xuất và hạn chế.
- Xuất dữ liệu đã xử lý và viết README.

## Mục lục
1. [Giới thiệu đề tài](#1-giới-thiệu-đề-tài)
2. [Nguồn dữ liệu](#2-nguồn-dữ-liệu)
3. [Cấu trúc thư mục](#3-cấu-trúc-thư-mục)
4. [Hướng dẫn chạy](#4-hướng-dẫn-chạy)
5. [Quy trình xử lý](#5-quy-trình-xử-lý)
6. [Diễn giải kết quả](#6-diễn-giải-kết-quả)
7. [Hạn chế và hướng mở rộng](#7-hạn-chế-và-hướng-mở-rộng)

## 1. Giới thiệu đề tài

Olist là nền tảng giúp các cửa hàng nhỏ ở Brazil bán hàng trên các sàn thương mại điện tử. Đề tài phân tích doanh thu của nền tảng này theo **thời gian** và theo **danh mục sản phẩm**.

**Câu hỏi phân tích**
1. Tổng doanh thu, số đơn và giá trị đơn trung bình là bao nhiêu?
2. Doanh thu và số đơn thay đổi thế nào theo tháng, và so với cùng kỳ năm trước?
3. Danh mục nào đem lại nhiều doanh thu nhất?
4. Danh mục bán nhiều đơn có phải là danh mục có doanh thu cao không?
5. Phí vận chuyển nặng nhất ở danh mục nào, so với giá hàng?
6. Tháng 11/2017 tăng có phải chỉ nhờ ngày Black Friday?
7. Khách đặt mua vào thứ mấy, buổi nào?
8. Danh mục nào góp nhiều nhất vào mức tăng, danh mục nào mất tỉ trọng?
9. Mỗi nhóm giá đóng góp bao nhiêu doanh thu và chịu phí vận chuyển ra sao?
10. Doanh thu phụ thuộc vào bao nhiêu sản phẩm?
11. Đơn nhiều sản phẩm khác đơn một sản phẩm thế nào?

**Phạm vi:** đơn đã giao (`delivered`), từ 01/2017 đến 08/2018. **Doanh thu** là tổng giá sản phẩm (`price`), không gồm phí vận chuyển. Đơn vị tiền là real Brazil (R$).

## 2. Nguồn dữ liệu

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) trên Kaggle: dữ liệu thật đã ẩn danh, khoảng 99 nghìn đơn hàng từ 09/2016 đến 10/2018.

**Các file được dùng**

| File trong `data/` | Nội dung | Số dòng | Khóa chính |
|---|---|---:|---|
| `olist_orders_dataset.csv` | đơn hàng: trạng thái, thời điểm mua | 99.441 | `order_id` |
| `olist_order_items_dataset.csv` | từng sản phẩm trong đơn: giá, phí vận chuyển | 112.650 | `order_id` + `order_item_id` |
| `olist_products_dataset.csv` | sản phẩm và danh mục | 32.951 | `product_id` |
| `product_category_name_translation.csv` | dịch tên danh mục sang tiếng Anh | 71 | `product_category_name` |
| `olist_order_payments_dataset.csv` | tiền khách đã trả, chỉ dùng để đối chiếu | 103.886 | `order_id` + `payment_sequential` |

**Quan hệ giữa các bảng**
```
Đơn hàng  1 ── n  Chi tiết đơn hàng  n ── 1  Sản phẩm  n ── 1  Danh mục
   └───── 1 ── n  Thanh toán
```

Các file khách hàng, người bán, địa lý và đánh giá có trong bộ dữ liệu nhưng không được dùng, vì nằm ngoài câu hỏi phân tích.

## 3. Cấu trúc thư mục
```
├── phan_tich_doanh_thu_olist.ipynb   # notebook chính
├── requirements.txt                  # thư viện cần cài
├── README.md
└── data/
    ├── olist_*.csv                   # dữ liệu gốc
    ├── product_category_name_translation.csv
    └── processed/                    # dữ liệu đã làm sạch, do notebook sinh ra
        ├── olist_sales_clean.csv     # mỗi dòng là một sản phẩm trong đơn (109.880 dòng)
        └── olist_orders_clean.csv    # mỗi dòng là một đơn hàng (96.211 dòng)
```

## 4. Hướng dẫn chạy

**Yêu cầu:** Python 3.9 trở lên. Thư viện: pandas, numpy, matplotlib, seaborn, jupyter.

**Bước 1.** Mở Terminal tại thư mục dự án, tạo môi trường ảo và cài thư viện:
```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**Bước 2.** Nếu thư mục `data/` chưa có dữ liệu, tải từ link ở mục 2 và giải nén các file CSV vào đó.

**Bước 3.** Mở notebook:
```bash
jupyter notebook phan_tich_doanh_thu_olist.ipynb
```
Hoặc mở bằng VS Code (cài extension Jupyter) và chọn kernel `.venv`.

**Bước 4.** Chọn **Restart & Run All**. Các cell phụ thuộc lẫn nhau nên cần chạy từ trên xuống.

Cell cuối cùng xuất hai file đã làm sạch vào `data/processed/`.

**Lỗi thường gặp**

| Lỗi | Cách xử lý |
|---|---|
| `FileNotFoundError: data/...` | Đặt notebook cùng cấp với thư mục `data/` và kiểm tra tên file |
| `ModuleNotFoundError` | Chọn đúng kernel `.venv`, chạy lại `pip install -r requirements.txt` |
| `NameError` | Chạy thiếu cell phía trên: chọn **Restart & Run All** |

## 5. Quy trình xử lý

| Vấn đề | Cách xử lý | Lý do |
|---|---|---|
| Đơn hủy hoặc chưa giao xong | Chỉ giữ `delivered` (~97% số đơn) | Các đơn khác chưa chắc đã thành doanh thu |
| Tháng có rất ít đơn (2016, 09–10/2018) | Giới hạn 01/2017 – 08/2018 | Tránh làm sai lệch xu hướng theo tháng |
| 610 sản phẩm thiếu danh mục | Gán `unknown` | Vẫn có doanh thu thật nên không bỏ |
| 2 danh mục thiếu bản dịch | Bổ sung thủ công | Để không mất tên danh mục |
| Giá cao bất thường | Giữ nguyên | 7,4% số dòng vượt ngưỡng IQR nhưng tạo ra 35,3% doanh thu |

Sau khi ghép bảng, tổng `price + freight_value` được đối chiếu với tiền khách đã trả: chênh khoảng 0,02%, và 99,74% số đơn khớp trong ±0,05 R$.

## 6. Diễn giải kết quả

**Tổng quan**

| Chỉ số | Giá trị |
|---|---:|
| Doanh thu | 13,18 triệu R$ |
| Phí vận chuyển | 2,19 triệu R$ |
| Số đơn | 96.211 |
| Giá trị đơn trung bình | 137 R$ |
| Giá trị đơn trung vị | 86,5 R$ |
| Số sản phẩm trung bình mỗi đơn | 1,14 |

Trung bình cao hơn hẳn trung vị vì một số ít đơn có giá trị rất lớn. Phần lớn khách chỉ mua một sản phẩm mỗi đơn.

**Doanh thu theo thời gian**
- Doanh thu tăng từ 112 nghìn R$ (01/2017) lên đỉnh 988 nghìn R$ (11/2017). Từ 2018, doanh thu ở mức khoảng 830–980 nghìn R$ mỗi tháng.
- Tám tháng đầu 2018 cao hơn cùng kỳ 2017 **141%** về doanh thu và 140% về số đơn. Giá trị đơn trung bình gần như không đổi, nên mức tăng đến từ **số đơn**.
- Ngày 24/11/2017 (Black Friday) đạt 150 nghìn R$, cao nhất cả giai đoạn và gấp khoảng 3,5 lần ngày liền trước.

**Doanh thu theo danh mục**

| Hạng | Danh mục | Doanh thu (triệu R$) | Tỉ trọng | Số đơn |
|---:|---|---:|---:|---:|
| 1 | `health_beauty` (sức khỏe, làm đẹp) | 1,23 | 9,3% | 8.610 |
| 2 | `watches_gifts` (đồng hồ, quà tặng) | 1,16 | 8,8% | 5.491 |
| 3 | `bed_bath_table` (chăn ga, đồ phòng tắm, khăn bàn) | 1,02 | 7,8% | 9.267 |
| 4 | `sports_leisure` (thể thao, giải trí) | 0,95 | 7,2% | 7.513 |
| 5 | `computers_accessories` (phụ kiện máy tính) | 0,89 | 6,7% | 6.518 |

- Không danh mục nào áp đảo, nhưng doanh thu vẫn tập trung: 17 trên 74 danh mục tạo ra gần 80% doanh thu.
- Bán nhiều đơn không đồng nghĩa với doanh thu cao nhất. `bed_bath_table` có nhiều đơn nhất nhưng đứng thứ 3; `watches_gifts` ít đơn hơn nhưng giá cao hơn nên đứng thứ 2.
- Xét 54 danh mục có từ 100 sản phẩm bán ra, số đơn và mức giá gần như không có mối liên hệ (Spearman ≈ −0,10).

**Phí vận chuyển so với giá hàng** (danh mục có từ 500 sản phẩm bán ra): cao nhất là `electronics` (khoảng 29%), thấp nhất là `small_appliances` và `watches_gifts` (khoảng 8,4%).

**Nhóm giá và hành vi mua**
- Hàng trên 500 R$ chỉ chiếm 2,8% số sản phẩm bán ra nhưng tạo 21,7% doanh thu. Hàng từ 50 R$ trở xuống chiếm 35,0% số sản phẩm, tạo 9,2% doanh thu và chịu phí vận chuyển bằng khoảng 47% giá.
- 1% sản phẩm đứng đầu tạo 24,4% doanh thu.
- 90% số đơn chỉ có một sản phẩm. Khách mua nhiều nhất vào thứ 2, ít nhất vào thứ 7.

**Đề xuất:** thử combo hoặc mức đơn tối thiểu cho hàng giá rẻ, thử gợi ý mua kèm, ưu tiên giữ đủ hàng cho nhóm danh mục và sản phẩm dẫn đầu. Chi tiết và căn cứ nằm ở mục 6 của notebook.

## 7. Hạn chế và hướng mở rộng

**Hạn chế**
- Dữ liệu chỉ có 20 tháng, chưa đủ để kết luận về tính mùa vụ.
- Kết quả chỉ cho thấy mối liên hệ, không chứng minh nguyên nhân. Ví dụ, dữ liệu không cho biết vì sao doanh thu tăng vào Black Friday.
- Có 25 dòng giá trên 3.000 R$ (0,78% doanh thu) chưa xác minh được là hàng cao cấp hay lỗi nhập liệu.
- Doanh thu chưa trừ hoàn tiền sau khi giao.

**Hướng mở rộng**
- Phân tích doanh thu theo bang, dùng thêm bảng khách hàng.
- Xem mối liên hệ giữa thời gian giao hàng và điểm đánh giá.
