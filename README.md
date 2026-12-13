# H5 点单静态网站

这个目录可直接部署，不需要构建、数据库或后端。

部署完成后，将公开地址（例如 `https://用户名.github.io/recipe-order`）填入 APP“发布菜单”页面的“H5 点单网页根地址”。APP 生成的链接格式为：

```text
https://公开地址/?menu=RECIPE_MENU_V1:...
```

家人朋友选择菜品后，网页会在浏览器本地生成 `RECIPE_ORDER_V1:` 点单码，再发送给大厨导入 APP。
