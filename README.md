# pokedex

## Hardware

| Node        | Role | Machine                   | CPU                            | RAM         | Boot disk                  | Ceph OSDs                                             |
| ----------- | ---- | ------------------------- | ------------------------------ | ----------- | -------------------------- | ----------------------------------------------------- |
| `brock`     | c    | ASRock Rack EP2C612D16FM  | 2× Xeon E5-2699A v4 (44c/88t)  | 128 GB DDR4 | Micron 5100 3.84 TB        | 3× Micron 5100 3.84 TB, 2× Micron 5200 1.92 TB        |
| `misty`     | c    | Dell PowerEdge R640       | 2× Xeon Gold 6244 (16c/32t)    | 128 GB DDR4 | SanDisk DOPE1920S5 1.92 TB | 2× Micron 5100 3.84 TB, 5× SanDisk DOPE1920S5 1.92 TB |
| `surge`     | c    | ASRock Rack EP2C612D16FM  | 2× Xeon E5-2699A v4 (44c/88t)  | 256 GB DDR4 | Micron 5200 1.92 TB        | 4× Micron 5100 3.84 TB, Micron 5200 1.92 TB           |
| `bulbasaur` | w    | Minisforum UM760          | Ryzen 5 7640HS (6c/12t)        | 16 GB DDR5  | Kingston OM8PGP4 1 TB      | —                                                     |
| `eevee`     | w    | Dell Pro Micro QCM1250    | Core Ultra 5 235T (6P+8E, 14t) | 16 GB DDR5  | Micron 2500 512 GB         | —                                                     |
| `flareon`   | w    | Intel NUC6i7KYK           | i7-6770HQ (4c/8t)              | 8 GB DDR4   | Samsung 860 250 GB         | —                                                     |
| `geodude`   | w    | Intel NUC11ATKC4          | Celeron N5105 (4c/4t)          | 8 GB DDR4   | Lexar NM6A1 256 GB         | —                                                     |
| `magikarp`  | w    | Intel NUC8i5BEK           | i5-8259U (4c/8t)               | 16 GB DDR4  | Kingston RBUSNS8 256 GB    | —                                                     |
| `pikachu`   | w    | Intel NUC11TNKi5          | i5-1135G7 (4c/8t)              | 64 GB DDR4  | Samsung 980 1 TB           | —                                                     |
| `sylveon`   | w    | Beelink Mini S12 Pro      | N100 (4c/4t)                   | 16 GB DDR4  | Foresee 512 GB             | —                                                     |
| `vaporeon`  | w    | Lenovo ThinkCentre M75q-1 | Ryzen 5 PRO 3400GE (4c/8t)     | 8 GB DDR4   | WD SN730 512 GB            | —                                                     |
|             |      |                           | **274 threads**                | **664 GB**  |                            | **17 OSDs, 45 TiB**                                   |

## GPUs

| Node        | GPU                                    | Architecture       | VRAM   |
| ----------- | -------------------------------------- | ------------------ | ------ |
| `brock`     | AMD Radeon RX 9060 XT                  | RDNA 4             | 16 GB  |
|             | AMD Radeon RX 7600                     | RDNA 3             | 8 GB   |
|             | AMD Radeon RX 6600                     | RDNA 2             | 8 GB   |
|             | AMD Radeon RX 5700 XT                  | RDNA               | 8 GB   |
|             | NVIDIA GeForce GTX 1060                | Pascal             | 6 GB   |
| `surge`     | NVIDIA GeForce RTX 5060                | Blackwell          | 8 GB   |
|             | NVIDIA GeForce RTX 3060                | Ampere             | 12 GB  |
|             | NVIDIA GeForce GTX 1660                | Turing             | 6 GB   |
|             | Intel Arc B580                         | Xe2 (Battlemage)   | 12 GB  |
|             | Intel Arc Pro A40                      | Xe-HPG (Alchemist) | 6 GB   |
| `bulbasaur` | AMD Radeon 760M iGPU                   | RDNA 3             | shared |
| `eevee`     | Intel Graphics iGPU (Arrow Lake)       | Xe-LPG             | shared |
| `flareon`   | Intel Iris Pro 580 iGPU                | Gen9               | shared |
| `geodude`   | Intel UHD Graphics iGPU (Jasper Lake)  | Gen11              | shared |
| `magikarp`  | Intel Iris Plus 655 iGPU               | Gen9.5             | shared |
| `pikachu`   | Intel Iris Xe iGPU                     | Xe-LP              | shared |
| `sylveon`   | Intel UHD Graphics iGPU (Alder Lake-N) | Xe-LP              | shared |
| `vaporeon`  | AMD Radeon Vega 11 iGPU                | GCN 5 (Vega)       | shared |
