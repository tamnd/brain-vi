---
title: "IMO 1977 LL USS51"
description: "Một số phân đoạn mà chúng ta sẽ gọi là màu trắng đã được đưa ra và"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "USS"
weight: 197700051
draft: false
---

#IMO 1977 LL USS51 

**Xuất xứ:** USS 

## Vấn đề 

Một số phân đoạn mà chúng ta sẽ gọi là màu trắng đã được đưa ra và 
tổng độ dài của chúng là 1. Một số đoạn khác mà chúng ta sẽ gọi là 
màu đen đã cho và tổng độ dài của chúng bằng 1. Chứng minh rằng mọi thứ như vậy 
hệ thống các đoạn có thể được phân bố trên đoạn có chiều dài 1,51 
theo cách sau: Các đoạn cùng màu là rời rạc và các đoạn 
có các màu khác nhau thì rời rạc hoặc nằm bên trong màu kia. Chứng minh 
rằng tồn tại một hệ thống không thể được phân phối theo cách đó trên 
đoạn có độ dài 1,49. 

##Giải pháp 

Chúng ta sẽ sử dụng thuật toán sau: 
Chọn một đoạn có độ dài tối đa (đoạn “cơ bản”) và đặt vào đó 
các đoạn không sử dụng có màu đối diện mà không chồng chéo lên nhau mỗi lần 
có độ dài tối đa có thể, miễn là có thể. Lặp lại 
thủ tục với các phân đoạn còn lại cho đến khi tất cả các phân đoạn được sử dụng. 
Giả sử đoạn cơ bản cuối cùng có màu đen. Khi đó chiều dài của 
phần được sử dụng của bất kỳ phân đoạn cơ bản màu trắng nào lớn hơn phần miễn phí, 
và do đó ít nhất một nửa chiều dài của đoạn màu trắng có 
đã được sử dụng nhiều hơn một lần. Do đó tất cả các đoạn cơ bản có tổng chiều dài 
nhiều nhất là 1,5 và có thể được phân bố trên đoạn có độ dài 1,51. 
Mặt khác, nếu chúng ta có hai đoạn màu trắng có độ dài 0,5 và 
hai đoạn màu đen có độ dài 0,999 và 0,001, chúng tôi không thể phân phối chúng 
trên một đoạn có độ dài nhỏ hơn 1,499.
