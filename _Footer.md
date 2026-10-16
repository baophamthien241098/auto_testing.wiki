Bước 2: Quy đổi Đơn vị Kép & Tự động chia Pallet / In tem Barcode

Ngay khi bạn gõ số lượng nhận là 100 BAG, hệ thống đọc cấu trúc đóng gói và đơn vị của MAT-SUGAR-RE để tính toán tự động:

Quy đổi sang đơn vị chuẩn (uom_id = BAG 
→
→ uom_base_id = KG): 
Tổng kh
o
ˆ
ˊ
i lượng nhập
=
100
 BAG
×
25
 KG/BAG
=
2
,
500
 KG
Tổng kh
o
ˆ
ˊ
i lượng nhập=100 BAG×25 KG/BAG=2,500 KG
Tự động chia cây lưu trữ theo pack_hierarchy = ['PLT', 'BAO'] và pack_qty = [40, 1]:
Vì quy chuẩn 1 Pallet xếp tối đa 40 Bao (1,000 KG), hệ thống tự động chia 100 bao thành 3 Pallet:
PLT-01: Gồm 40 Bao (BAO-001 
→
→ BAO-040) — Nặng 1,000 KG.
PLT-02: Gồm 40 Bao (BAO-041 
→
→ BAO-080) — Nặng 1,000 KG.
PLT-03 (Pallet lẻ): Gồm 20 Bao (BAO-081 
→
→ BAO-100) — Nặng 500 KG.
Sinh lệnh in tem theo label_levels = ['PLT', 'BAO'] và deepest_trace_level = 'BAO':
Máy in Barcode tự động in ra:
3 tem tổng Pallet (dán ngoài 3 Pallet để xe nâng quét di chuyển nguyên kiện).
100 tem cá thể cho từng Bao (BAO-001 đến BAO-100), mỗi tem mang sẵn trọng lượng 25.0 KG và trạng thái mặc định là QUARANTINE (Biệt trữ chờ QC).
Bước 3: Xe nâng cất hàng lên kệ Kho (storage_condition = 'AMBIENT')
Công nhân lái xe nâng chở 3 Pallet vào kho và dùng súng PDA quét mã vị trí kệ.
Hệ thống đối chiếu storage_condition = 'AMBIENT' (Kho khô thoáng 
20
–
28
∘
C
20–28
∘
C, 
RH
≤
65
%
RH≤65%) với khu vực kho (md_warehouse_zone). Nếu quét đúng kệ Kho Khô thì cho phép cất hàng.
Bước 4: QC Lấy mẫu Kiểm nghiệm & Lưu mẫu Đối chứng QA

Lúc này 100 bao đường đang ở trạng thái QUARANTINE (bị khóa cứng, chưa thể xuất đi sản xuất). Hệ thống tự động tạo lệnh cho phòng QC/QA dựa trên Master Data: