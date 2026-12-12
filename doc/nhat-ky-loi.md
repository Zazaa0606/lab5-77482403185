# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim):PASS 206/206
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: 13 x 11 tra ve 0x00000000 thay vi 0x0000008F
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta:mplier[0] = 1 nhung acc khong cong
- Vi sao smoke test khong thay: Giu nguyen dau vao b trong qua trinh tinh
- Dong RTL sai va cach sua: Done 57 su dung b[cnt], can thay bang mplier[0]
- Thoi diem loi dau tin duoc scoreboard bao: 205ns
- Sau khi sua: Verilator va Icarus deu PASS 308/308, Smoke test PASS 206/206
## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           |                                          |
| 2   | PASS                           |                                          |
| 3   | FAIL                           |                                          |
| 4   | FAIL                           |                                          |
| 5   | PASS                           |                                          |

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:
