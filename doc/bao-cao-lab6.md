# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyễn Lâm Nguyên Trường  MSSV: 77482503646

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process `\mul16.$proc$/tmp/mul16_old.sv:0$4'.
- Dong RTL sai va cach sua: Dong 51 trong rtl/mul16.sv (khoi always_comb phan Datapath) ghi if (mplier[0]) tong = acc + mcand;, khi mplier[0] = 0 khong gan gia tri cho tong nen tao latch. Sua thanh tong = acc + mcand; (viec chon cong hay khong da nam o dong 61 if (mplier[0]) acc <= tong; trong khoi always_ff).
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Vi tong chi duoc dung trong if (mplier[0]) acc <= tong;, dung luc no vua duoc gan. Testbench chi kiem tra chuc nang nen khong thay phan cung latch thua.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 flip-flop ($_DFFE_PP_: 30, $_DFF_P_: 3, $_SDFFCE_PN0P_: 2, $_SDFFE_PP0P_: 52) / 0 latch (2.7.6. Executing FSM_RECODE pass (re-assigning FSM state encoding).)

## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-19_09-15-25
- Thoi gian chay (phut): ~1.57 phut (0:01:34)
- Flow ket thuc voi dong nao: Flow complete. (Classic - Stage 78 - Report Manufacturability, 78/78)

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | 13.2830 |
| Hold worst slack (ns) | 0.1033 |
| So vi pham setup / hold | 0 / 0 |

Thu chu ky ngan (CLOCK_PERIOD = 5 ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | -0.6348 |
| So vi pham setup | 27 (nom_ss: 9, min_ss: 8, max_ss: 10) |
| Goc PVT xau nhat (setup) | max_ss_100C_1v60 |

- Tan so toi da uoc luong (MHz): 177.5 MHz (tu lan chay 5 ns: T_min = 5 - (-0.6348) = 5.6348 ns; uoc luong tu lan chay 20 ns la 148.9 MHz)

## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 x 124.655 (dien tich 14202.6 um^2; core: 102.58 x 100.64 um)
- Mo ta ngan: cell dat o dau, duong nguon, cay clock: 735 standard cell (cung 712 fill cell) dat thanh cac hang ngang trong vung core tu (5.52, 10.88) den (108.1, 111.52) um, chua le xung quanh cho chan IO; luoi nguon VPWR/VGND, day tin hieu va cay clock (co cac nhanh leaf_clk) di o cac lop kim loai phia tren.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0 (magic__illegal_overlap__count: 0)
- So loi DRC kLayout: 0
- Dong ket luan cua Netgen LVS: Final result: Circuits match uniquely. (design__lvs_error__count: 0)
- So vi pham antenna: 0 (antenna__violating__nets: 0, antenna__violating__pins: 0)
