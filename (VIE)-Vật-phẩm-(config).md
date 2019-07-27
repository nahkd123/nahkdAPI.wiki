Trong nahkdAPI, bạn có thể dễ dàng tạo một vật phẩm theo ý bạn muốn.

# Vật phẩm
```yaml
material: [Loại vật phẩm]
amount: [Số lượng vật phẩm]
datavalue: [Một số nào đó ở đây]
meta:
  # Dữ liệu bổ sung nằm ở đây
nbt:
  # NBT nằm ở đây
```

- ``material``: Loại vật phẩm. Xem trong [JavaDocs](https://helpch.at/docs/1.12.2/org/bukkit/Material.html).
- ``amount``: Số lượng vật phẩm
- ``datavalue``: Dữ liệu cho vật phẩm. Chi tiết xem trong Tooltips của vật phẩm.
- ``meta``: Dữ liệu bổ sung. Đây là phần quan trọng nhất để đặt tên cho vật phẩm
- ``nbt``: Dữ liệu NBT, thường được sử dụng để lưu trữ dữ liệu không thể nhìn thấy được.

# ``meta``
```yaml
meta:
  localizedName: [Tên vật phẩm]
  name: [Tên vật phẩm (được đổi tên = de)]
  lore:
  - 'Dòng thứ nhất'
  - 'Dòng thứ hai'
  # ...
```

- ``localizedName``: Tên vật phẩm. Đây là tên không thể bị thay đổi bởi cái de.
- ``name``: Tên vật phẩm. Cái này mới bị thay đổi bởi cái de
- ``lore``: Tự biết :)

# ``nbt``
Đối với phần ``nbt``, bạn có thể ghi gì vào đó cũng được, ví dụ như lưu UUID của vật phẩm chẳng hạn.

```yaml
nbt:
  motconghaibangmay: 'con cac'
  from: '%player:name%'
```

Tuy nhiên, ``nbt`` cũng đóng vai trò đặc biệt khi config. Hiện tại nó chỉ có bấm để chạy script/lệnh, và có thể thêm trong tương lai.

## ``<left/right>clickcommands``
```yaml
nbt:
  # ...
  leftclickcommands: # hoặc rightclickcommands
  - 'Lệnh 1'
  - 'Lệnh 2'
  # ...
```

Nó là tổng hợp gồm nhiều lệnh khác nhau. Xem https://github.com/nahkd123/nahkdAPI/wiki/(VIE)-Command-Scripting để biết thêm thông tin về cách config lệnh.

## ``<left/right>clickscript``
```yaml
nbt:
  # ...
  leftclickscript: 'abc.yml' # hoặc rightclickscript: 'abc.yml'
  # ...
```

Cũng giống như ``<left/right>clickcommands``, nhưng thay vì chạy lệnh, nó sẽ chạy script.