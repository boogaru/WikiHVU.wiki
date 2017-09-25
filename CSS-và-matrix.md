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