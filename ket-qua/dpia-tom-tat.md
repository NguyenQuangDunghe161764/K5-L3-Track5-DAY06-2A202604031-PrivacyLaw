# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["app_tai_xe"] ==>|"anh_khuon_mat, anh_cccd ⚠"| n1["api_facecheck_singapore"]
    n1["api_facecheck_singapore"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n2["caseco_nhan_ket_qua"]
    n0["app_tai_xe"] -->|"anh_khuon_mat, thoi_diem_quet ⚠"| n3["kho_tai_xe_hcm"]
    n2["caseco_nhan_ket_qua"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n3["kho_tai_xe_hcm"]
    n3["kho_tai_xe_hcm"] -->|"ket_qua_khop"| n4["co_che_khoa_tai_khoan"]
    n0["app_tai_xe"] -->|"toa_do_gps, toc_do, gia_toc ⚠"| n3["kho_tai_xe_hcm"]
    n3["kho_tai_xe_hcm"] -->|"toa_do_gps, toc_do, gia_toc ⚠"| n5["mo_hinh_safescore"]
    n5["mo_hinh_safescore"] -->|"diem_an_toan, muc_uu_tien"| n6["he_thong_xep_chuyen"]
    n5["mo_hinh_safescore"] -->|"diem_an_toan"| n7["thuong_ky_luat_tai_xe"]
    n3["kho_tai_xe_hcm"] ==>|"anh_khuon_mat, vector_khuon_mat, ket_qua_khop, thoi_diem_que ⚠"| n8["sao_luu_singapore"]
    n0["app_tai_xe"] ==>|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n9["sdk_phan_tich_ben_ngoai"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: app_tai_xe → api_facecheck_singapore (2 trường, nhạy cảm: anh_khuon_mat, anh_cccd)
- Ra nước ngoài: kho_tai_xe_hcm → sao_luu_singapore (7 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, toa_do_gps)
- Ra nước ngoài: app_tai_xe → sdk_phan_tich_ben_ngoai (2 trường, nhạy cảm: danh_sach_ung_dung)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): anh_cccd, danh_ba_dien_thoai, danh_sach_ung_dung, vector_khuon_mat
