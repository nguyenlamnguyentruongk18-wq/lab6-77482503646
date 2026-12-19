# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyễn Lâm Nguyên Trường  MSSV: 77482503646

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process `\mul16.$proc$/tmp/mul16_old.sv:0$4'.
- Dong RTL sai va cach sua: Dong 51 trong rtl/mul16.sv (khoi always_comb phan Datapath) ghi if (mplier[0]) tong = acc + mcand;, khi mplier[0] = 0 khong gan gia tri cho tong nen tao latch. Sua thanh tong = acc + mcand; (viec chon cong hay khong da nam o dong 61 if (mplier[0]) acc <= tong; trong khoi always_ff).
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Vi tong chi duoc dung trong if (mplier[0]) acc <= tong;, dung luc no vua duoc gan. Testbench chi kiem tra chuc nang nen khong thay phan cung latch thua.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 flip-flop ($_DFFE_PP_: 30, $_DFF_P_: 3, $_SDFFCE_PN0P_: 2, $_SDFFE_PP0P_: 52) / 0 latch (2.7.6. Executing FSM_RECODE pass (re-assigning FSM state encoding).)

## Buoc 3 - Chay flow

- Ten thu muc run:
- Thoi gian chay (phut):
- Flow ket thuc voi dong nao:

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | |
| Dien tich cell (um^2) | |
| Dien tich die (um^2) | |
| Setup worst slack (ns) | |
| Hold worst slack (ns) | |
| So vi pham setup / hold | |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz):

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
