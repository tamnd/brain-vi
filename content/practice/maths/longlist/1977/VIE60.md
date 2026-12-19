---
title: "IMO 1977 LL VIE60"
description: "Giả sử x0, x1, . . . , xn là số nguyên và x0 > x1 > \cdot \cdot \cdot > xn."
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "VIE"
weight: 197700060
draft: false
---

#IMO 1977 LL VIE60 

**Xuất xứ:** VIE 

## Vấn đề 

Giả sử x0, x1, . . . , xn là số nguyên và x0 > x1 > \cdot \cdot \cdot > xn. 
Chứng minh rằng ít nhất một trong các số |F(x0)|, ​​|F(x1)|, |F(x2)|, . . . , 
|F(xn)|, ở đâu 
F(x) = xn + a1xn−1 + \cdot \cdot \cdot + an, 
ai \inR, i = 1, . . . , n, 
lớn hơn n! 
2n. 

## Giải pháp 

Theo công thức nội suy Lagrange ta có 
F(x) = 
n 

 j=0 
F(xj) 
$ 
i̸=j(x −xj) 
$ 
i̸=j(xi −xj). 
Vì hệ số cao nhất của F(x) là 1 nên suy ra rằng 
1 = 
n 

 j=0 
F(xj) 
$ 
i̸=j(xi −xj) . 
Kể từ khi 

- 
tôi=j 
(xi −xj) 

= 
j−1 
- 
tôi=0 
|xi −xj| 
n 
- 
tôi=j+1 
|xi −xj| \geqj!(n −j)!, 

chúng tôi có 
1 \leq 
n 

 j=0 
|F(xj)| 
$ 
i̸=j(xi −xj) 

\leq1 
n! 
n 

 j=0 
n
 j 

 |F(xj)| \leq2n 
n! tối đa |F(xj)|. 
Bây giờ bất đẳng thức cần thiết sẽ xuất hiện ngay sau đó.
