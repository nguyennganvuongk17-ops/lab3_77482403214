# Tinh tay 13 x 11, W=4

| cnt | mplier | mplier[0] | mcand     | acc truoc | acc sau   |
|-----|--------|-----------|-----------|-----------|-----------|
| 0   | 1011   | 1         | 0000 1101 | 0000 0000 | 0000 1101 |
| 1   | 0101   | 1         | 0001 1010 | 0000 1101 | 0010 0111 |
| 2   | 0010   | 0         | 0011 0100 | 0010 0111 | 0010 0111 |
| 3   | 0001   | 1         | 0110 1000 | 0010 0111 | 1000 1111 |

Ket qua p = 143

- Vi sao mcand phai rong 2W = 8 bit chu khong phai 4 bit?
Vi moi chu ky mcand bi dich trai 1 bit; den chu ky cnt = 3 (dich trai 3 lan), gia tri cua no len toi 7 bit (0110 1000) nen can do rong 2W = 8 bit de khong bi tran mat bit cao.

- cnt chay tu 0 den 3 can bao nhieu bit? Voi W=16 can bao nhieu bit?
cnt chay tu 0 den 3 can 2 bit. Voi W = 16 (chay tu 0 den 15) can 4 bit.
