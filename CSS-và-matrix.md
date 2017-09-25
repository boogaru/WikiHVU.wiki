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

![ma tran css]([url=https://flic.kr/p/Ys27gG][img]https://farm5.staticflickr.com/4508/37050424110_188ef7d6b8_o.png[/img][/url][url=https://flic.kr/p/Ys27gG]2017-09-25 17_53_49-The CSS3 matrix() Transform for the Mathematically Challenged[/url] by [url=https://www.flickr.com/photos/128971592@N07/]Vu Nguyen _[/url], trên Flickr)