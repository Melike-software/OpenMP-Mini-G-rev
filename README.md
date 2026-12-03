# OpenMP Mini Görev

Bu çalışmada C ve OpenMP kullanılarak 50 milyon elemanlı bir dizinin ortalaması ve en büyük değeri paralel olarak hesaplanmıştır.

## Kullanılan Teknolojiler

- C
- OpenMP
- GCC 13.3.0
- Ubuntu 24.04 (WSL2)

## Kullanılan Yöntem

`parallel for` ile döngü paralelleştirilmiş, toplam ve maksimum değer hesaplamalarında `reduction` kullanılarak yarış koşulu önlenmiştir.

## Deney Sonuçları

| Thread | Süre (s) | Hızlanma |
|---|---:|---:|
| Seri | 0.0441 | 1.00 |
| 1 | 0.0459 | 0.96 |
| 2 | 0.0305 | 1.45 |
| 4 | 0.0267 | 1.65 |
| 8 | 0.0437 | 1.01 |

Tüm ölçümlerde ortalama 49.950000, en büyük değer 99.9 olarak bulunmuştur. En iyi performans 4 thread ile elde edilmiştir.

## Derleme ve Çalıştırma

Derleme:

`gcc -O2 -fopenmp 10_mini_gorev.c -o mini_gorev`

Çalıştırma:

`OMP_NUM_THREADS=4 ./mini_gorev`

## Sonuç

OpenMP kullanılarak seri döngü paralelleştirilmiş ve sonuçların doğruluğu korunmuştur. Deneyde thread sayısının artmasının her zaman performans artışı sağlamadığı gözlemlenmiştir.
