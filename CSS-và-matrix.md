Có thể dùng ma trận để biến đổi đối tượng 2D bằng chuỗi như thế này

```css
#object {
    transform-origin: 0 0;
    transform: rotate(15deg) translateX(230px)  scale(1.5, 2.6) skew(220deg, -150deg) translateX(230px)
}
```

sang thành dạng ma trận thế này

```css
#object {
    transform-origin: 0 0;
    transform: matrix(1.06, 1.84, 0.54, 2.8, 466px, 482px)
}
```

Ngắn gọn và pro hơn, nhưng cũng khó hiểu hơn nếu bạn không biết.

#Nó đã được làm như thế nào
Quy tắc ma trận trong CSS, thường ma trận 3d sẽ có dạng 3X3 nhưng vì là ma trận 2D nên sẽ có dạng như sau:

![ma tran css](https://farm5.staticflickr.com/4508/37050424110_188ef7d6b8_o.png)

nên CSS sẽ như sau:
```css
#transformedObject {
     transform:  matrix(1, 2, 3, 4, 5, 6);
}
```
Bằng phép nhân ma trận giữa ma trận transform và tọa độ của các điểm của block thì ta sẽ có được hình dạng sau transform của block.

# Các ma trận thông dụng
![ma tran](https://farm5.staticflickr.com/4501/37259516266_9516b151cb_b.jpg)

Nếu có nhiều biến đổi thì sẽ là tích các ma trận như xoay hệ tọa độ