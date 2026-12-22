# TV3 (Quân) – bản chốt v2, 21/12/2026 (đã sửa theo yêu cầu review của Thanh)

## Đã sửa
1. sp_ThemLichHoc, sp_SuaLichHoc: khóa theo thứ tự PHONGHOC (FOR UPDATE) -> LOPHOCPHAN (LOCK IN SHARE MODE)
   -> GIANGVIEN (FOR UPDATE), mọi lệnh khóa đứng trước SELECT thường (đúng comment sp_KiemTraLichHoc, 06_triggers.sql).
   Đo: thêm + sửa lịch cùng một lớp chạy song song 300 lần: trước 12 lần deadlock, sau 0 lần.
2. sp_SuaLopHocPhan: chặn đổi môn / học kỳ khi lớp đã có đăng ký (vẫn cho đổi giảng viên, sĩ số, nhóm).
3. seed_data.py: trả TinChiToiDa về giá trị gốc (9) khi kết thúc (kể cả khi lỗi); bỏ 2 dòng đã thêm trong test_dangky_sp.py;
   thêm 400 dòng điểm (DiemTongKet do trigger tính, ~10% chưa có điểm thi).
4. Test mới (tests/test_tv3_procedures.py): chặn đổi môn/kỳ, đổi giảng viên gây trùng, đổi phòng gây trùng phòng / trùng GV,
   2 test chạy đồng thời (không deadlock; hai lớp cùng phòng cùng giờ chỉ một thành công).

## Lưu ý cho Thanh
- Vì seed có điểm, 2 chỗ dọn đăng ký 2026-1 trong test cần xóa DIEM trước (khóa ngoại): thêm 1 dòng vào
  tests/test_dangky_sp.py (setUp) và 1 dòng vào tests/test_crud_sinhvien.py (giống test_fn_tinhgpa.py đang làm).
- Chạy test vẫn xóa đăng ký + điểm học kỳ 2026-1: chạy seed_data.py lại trước khi demo.
- Sau seed, một số SV đã đăng ký hơn 9 tín chỉ (seed nâng tạm lên 24); giới hạn 9 chỉ chặn đăng ký mới.

## File trong gói (chép vào repo, chọn Replace)
database/02_seed_min.sql, database/03_functions.sql (giống GitHub), database/05_procedures_crud.sql,
scripts/seed_data.py, tests/test_tv3_functions.py, tests/test_tv3_procedures.py, tests/test_dangky_sp.py, tests/test_crud_sinhvien.py.
File này không cần đưa lên GitHub.

## Kiểm tra
    python scripts/build_db.py --reset
    python scripts/check_progress.py
    python -m unittest discover -s tests -v
    python scripts/seed_data.py
    python -m unittest discover -s tests -v      (chạy lại sau seed)
Đã chạy trên MariaDB 10.11: 143/143 đạt trước và sau seed (seed chạy 2 lần). MySQL 8: chưa chạy.
