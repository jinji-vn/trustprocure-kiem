# trustprocure-kiem — bộ kiểm độc lập bộ bằng chứng TrustProcure

Một tệp JavaScript duy nhất, chạy bằng **Node.js ≥ 22.13**, **không phụ thuộc gói nào, không cần mạng, không cần tài khoản TrustProcure**.
Kiểm toán viên dùng nó để tính lại bộ bằng chứng của một gói thầu, hoặc kiểm một biên nhận nộp báo giá, trên máy của mình —
không phải tin máy chủ TrustProcure, vì bộ kiểm không nằm trên máy chủ ấy.

## Tải và kiểm tệp

Bản `v11` (2026-12-12) — đọc bộ bằng chứng **phiên bản 10 tới 18**. Phiên bản 18 là bộ của gói đã đính chính khi đang nhận báo giá; nó mang lớp «Đính chính» `dinhChinh` (`DAC-TA.md` §16): mọi phiên bản nội dung của gói, mọi đề xuất đính chính kèm người đề xuất, người ký và kết thúc; mỗi báo giá mang `phienBanNoiDung`. Bộ kiểm tính lại băm từng phiên bản và từng đề xuất, chuỗi phiên bản và hạn nộp, số chữ ký cần, mức trọng yếu, rồi tính lại báo giá nào lỗi thời. In thêm dòng `dinh-chinh`, hỏng thì `LOI-DINH-CHINH … (§16.N)`. Giới hạn ở `DAC-TA.md` §16.11: giờ là giờ máy chủ ghi; dấu phiên bản của báo giá chưa nằm trong biên nhận có ký nên người giữ bộ có thể hạ nó; bộ 17 dựng tay từ một gói đã đính chính chỉ bị bắt khi lần đính chính đổi yêu cầu (máy chủ không bao giờ xuất bộ 17 cho gói đã đính chính). Bộ 10–17 kiểm như v10. Phiên bản 17 mang lớp «Mở niêm phong» `moNiemPhong` (`DAC-TA.md` §15): mỗi
lần mở giá có người xin, từng người duyệt và giờ; mỗi báo giá có giờ nộp và biên nhận. Bộ kiểm tính lại: người duyệt khác người xin, không ai
duyệt hai lần, đủ số phê duyệt; giờ nộp ≤ giờ đóng gói ≤ giờ xin mở; biên nhận khớp phiên bản báo giá. In thêm dòng `mo-niem-phong`, hỏng thì
`LOI-MO-NIEM-PHONG`. Giờ trong lớp là giờ máy chủ ghi, chưa được bên thứ ba chứng thực; lớp không nói hai người có bàn nhau hay không
(`DAC-TA.md` §15.9). Bộ 10–16 kiểm như v9; lệnh `bien-nhan` như v9 (`--tep` đọc tệp «Tải biên nhận» của trang nộp thầu). Phiên bản 16 thêm vào mỗi tham chiếu `goiYMay.thamChieu[]` khoá `o` —
ô của gợi ý mà dòng của gói đã ghi; khi `o` khác `null`, bộ kiểm đòi một hàng xác nhận `CHAP_NHAN` hay `SUA` của **cùng** gợi ý và **cùng** ô
(`DAC-TA.md` §13.2). Bộ 10–15 kiểm như v7; văn bản đặc tả 15 nhận theo băm ghim. Phiên bản 15 thêm vào mỗi hàng của lượt chấm khoá `ghiChuKyThuat` — ghi chú kỹ thuật
của gói hai phong bì (chuỗi 1–1000 ký tự hay `null`; dữ liệu, không tính lại, `DAC-TA.md` §7). Bộ 10–14 kiểm như v6; văn bản đặc tả 14 nhận
theo băm ghim. Phiên bản 14 mang lớp «Chấm điểm» (`DAC-TA.md` §14): bộ kiểm tính lại điểm từng tiêu chí, điểm chi phí, tổng điểm, hạng
điểm; kiểm điểm kỹ thuật chốt TRƯỚC lần yêu cầu mở giá, đủ người chấm, người chấm không là người tạo gói, người mời hay người điều phối mở
thầu. Lệnh `bien-nhan` đọc cả biên nhận `trustprocure-receipt-v2`. Phiên bản 13 mang tệp đính kèm niêm phong (`DAC-TA.md` §7); 12 mang
điều khoản; 11 mang lớp «Gợi ý máy» (`DAC-TA.md` §13) và mục «Yêu cầu của gói» (`DAC-TA.md` §11.4). Đường dẫn ghim theo commit `162456e`, không đổi được về sau:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/162456e353bee064f896029d4788dd2e93174283/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs
```

SHA-256 phải đúng bằng:

```
07e29b152edc035ef6a39620cbb1de201cc0b8bbf1670acee88e837e6e7c6008
```

(Windows PowerShell: `Get-FileHash kiem-bang-chung.mjs -Algorithm SHA256`.) Lệch một ký tự thì đừng chạy.

Bản `v10` (2026-12-07, đọc bộ 10 tới 17; không đọc bộ 18) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/725ce58390ea041b51937130ee017a419975fe6b/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # ed17f27ab60ff73b964a3e5752722551d9d68039cb63870b2bf3102c582346fa
```

Bản `v9` (2026-12-07, đọc bộ 10 tới 16; `bien-nhan` có `--tep`) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/f6093ae6ff7064dd213e0a1d24c1a1facf1126d4/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # af82b939792a6557a7ee543c027d017c0dde9a790b1f9f3055c71fa007588d91
```

Bản `v8` (2026-12-05, đọc bộ 10 tới 16; `bien-nhan` chưa có `--tep`) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/9dfabaa126901084f0d45805e5b9a9d092eca553/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # fed654e0110f0cf2dc77cb724c0e37202eb52f11425004a482758de158c986e8
```

Bản `v7` (2026-11-22, đọc bộ 10 tới 15) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/5b1bc21f9c5b8acbe9b255a0af8408ca62210221/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # 0fe4b20dc7cce3db6b42e8e5918e9bfac69ff7d114738682a6f96126ba78c29c
```

Bản `v6` (2026-11-17, đọc bộ 10 tới 14) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/0b167ad68c29f8a4c53b4f6c8a933e551478354b/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # 0e9923f147ebcd06c1700e4418769b89282cc8c95b2ec37c5c72586161c699a4
```

Bản `v5` (2026-11-09, đọc bộ 10 tới 13) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/a9ed0864ff1a6eff4794a067883f883814225d6e/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # 44a599964529cd734a63de9e654e06d7d867eb7287289b225d8f1ad17fe4197e
```

Bản `v4` (2026-11-08, đọc bộ 10, 11 và 12) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/676138f981c7501eb9c615bbd5c6979f4ebaa761/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # a57f488539db14d96005fce4e0f541333ec5e5093bd9466b5332095c6eb56a6b
```

Bản `v3` (2026-11-08, đọc bộ 10 và 11) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/f92a81bffb525272e251e3834e7c54a7452768e7/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # a3ef9ebc92eea0d92c8669adb29a1dfeebe12a0bb6f7b2481f67f93941f17cee
```

Bản `v2` (2026-11-08, bộ 11 không có mục yêu cầu) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/12705aa5fd84ea1be84170ab3aaffb1399ee5713/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # 1c42c35916e773ab1cfed16bb72b8756e8fb272366ab1eb60f0e6f44d04aad8f
```

Bản `v1` (2026-11-06, chỉ đọc bộ phiên bản 10) vẫn tải được theo commit cũ:

```
curl -LO https://raw.githubusercontent.com/jinji-vn/trustprocure-kiem/45c00f4fd064b0c7b1de1870f2cc8f631613dc53/kiem-bang-chung.mjs
sha256sum kiem-bang-chung.mjs   # b55e055ff7e0645c9e672b6759ecff1606c17d72f1f27e48062237d8eb0a1deb
```

## Kiểm một bộ bằng chứng

Trên trang gói thầu (bước 8), bấm «Tải bộ bằng chứng»: được hai tệp `bo-bang-chung.json` và `DAC-TA.md`. Đặt cả hai vào một thư mục rồi:

```
node kiem-bang-chung.mjs <thư-mục>
```

Dòng cuối `ok=true` là bộ tính lại khớp; `ok=false` (mã thoát 1, kèm dòng `FAIL`) là có chỗ không khớp.

## Kiểm một biên nhận nộp báo giá

```
node kiem-bang-chung.mjs bien-nhan --tep <tệp tải bằng nút «Tải biên nhận»> --khoa <JSON khoá hoặc tệp> [--dau-van-tay <hex>]
node kiem-bang-chung.mjs bien-nhan --van-ban <tệp văn bản biên nhận> --chu-ky <tệp chữ ký> --khoa <JSON khoá hoặc tệp>
```

`--tep` (từ v9) đọc thẳng tệp trang nộp thầu tải về. `--dau-van-tay`: SHA-256 của khoá lấy từ một nguồn ngoài máy chủ (hợp đồng) — có thì khoá đã dùng phải khớp.

Khoá công khai lấy tại `https://trustprocure.jinji.vn/.well-known/trustprocure-receipt-keys` và dán vào `--khoa`; bộ kiểm không tự tải.

## Nguồn

Tệp này **sinh ra** từ kho TrustProcure (`tools/bo-xuat-danh-gia/phat-hanh/kiem-bang-chung.mjs`; bản `v11` từ commit `cc56261`, bản `v10` từ commit `81e1a1a`, bản `v9` từ commit `aba448b`, bản `v8` từ commit `d3b0518`, bản `v7` từ commit `4ab7137`, bản `v6` từ commit `e3c80f2`, bản `v5` từ commit `55bc70c`, bản `v4` từ commit `9c4843f`, bản `v3` từ commit `a8e8554`, bản `v2` từ commit `018c764`, bản `v1` từ
commit `8d4f69a`), không sửa tay. Mỗi bản phát hành ghim theo một commit của kho này; bản mới có commit và băm mới, ghi ở `SHA256SUMS` và ở
hướng dẫn người mua.

## Bản phát hành

| Bản | Ngày | Đọc bộ phiên bản | Commit ghim | SHA-256 |
|---|---|---|---|---|
| v1 | 2026-11-06 | 10 | `45c00f4fd064b0c7b1de1870f2cc8f631613dc53` | `b55e055ff7e0645c9e672b6759ecff1606c17d72f1f27e48062237d8eb0a1deb` |
| v2 | 2026-11-08 | 10, 11 | `12705aa5fd84ea1be84170ab3aaffb1399ee5713` | `1c42c35916e773ab1cfed16bb72b8756e8fb272366ab1eb60f0e6f44d04aad8f` |
| v3 | 2026-11-08 | 10, 11 (11 có yêu cầu) | `f92a81bffb525272e251e3834e7c54a7452768e7` | `a3ef9ebc92eea0d92c8669adb29a1dfeebe12a0bb6f7b2481f67f93941f17cee` |
| v4 | 2026-11-08 | 10, 11, 12 (12 có điều khoản) | `676138f981c7501eb9c615bbd5c6979f4ebaa761` | `a57f488539db14d96005fce4e0f541333ec5e5093bd9466b5332095c6eb56a6b` |
| v5 | 2026-11-09 | 10, 11, 12, 13 (13 có tệp, không khoá) | `a9ed0864ff1a6eff4794a067883f883814225d6e` | `44a599964529cd734a63de9e654e06d7d867eb7287289b225d8f1ad17fe4197e` |
| v6 | 2026-11-17 | 10–14 (14 có lớp chấm điểm); biên nhận v1, v2 | `0b167ad68c29f8a4c53b4f6c8a933e551478354b` | `0e9923f147ebcd06c1700e4418769b89282cc8c95b2ec37c5c72586161c699a4` |
| v7 | 2026-11-22 | 10–15 (15 có ghi chú kỹ thuật ở lượt chấm); biên nhận v1, v2 | `5b1bc21f9c5b8acbe9b255a0af8408ca62210221` | `0fe4b20dc7cce3db6b42e8e5918e9bfac69ff7d114738682a6f96126ba78c29c` |
| v8 | 2026-12-05 | 10–16 (16 có ô `o` ở tham chiếu gợi ý máy, xác nhận cùng ô); biên nhận v1, v2 | `9dfabaa126901084f0d45805e5b9a9d092eca553` | `fed654e0110f0cf2dc77cb724c0e37202eb52f11425004a482758de158c986e8` |
| v9 | 2026-12-07 | 10–16; biên nhận v1, v2, đọc tệp «Tải biên nhận» (`bien-nhan --tep`) | `f6093ae6ff7064dd213e0a1d24c1a1facf1126d4` | `af82b939792a6557a7ee543c027d017c0dde9a790b1f9f3055c71fa007588d91` |
| v10 | 2026-12-07 | 10–17 (17 có lớp mở niêm phong: người xin, người duyệt, giờ nộp, biên nhận); biên nhận như v9 | `725ce58390ea041b51937130ee017a419975fe6b` | `ed17f27ab60ff73b964a3e5752722551d9d68039cb63870b2bf3102c582346fa` |
| v11 | 2026-12-12 | 10–18 (18 có lớp đính chính: phiên bản nội dung, đề xuất, người ký, báo giá lỗi thời); biên nhận như v10 | `162456e353bee064f896029d4788dd2e93174283` | `07e29b152edc035ef6a39620cbb1de201cc0b8bbf1670acee88e837e6e7c6008` |

---

*English:* a single-file, dependency-free, offline verifier for TrustProcure evidence bundles and bid receipts.
Run `node kiem-bang-chung.mjs <bundle-dir>`; the last line is `ok=true` or `ok=false`. Check the SHA-256 above before running.
