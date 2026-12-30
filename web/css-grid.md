# CSS：Grid，二维布局

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr 1fr; /* 三列：固定 + 两份均分 */
  grid-template-rows: auto 1fr auto;
  gap: 16px;
}
.header { grid-column: 1 / -1; }  /* 跨满整行 */
```

```css
/* 自适应卡片墙：不用媒体查询 */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 12px;
}
```

- Flexbox 管一维（行或列），Grid 同时管行列，二者常配合用。
- `fr` 是剩余空间的份数；`1 / -1` 表示从第一条线到最后一条线。
- `auto-fill + minmax` 是响应式卡片布局的经典一行流。
