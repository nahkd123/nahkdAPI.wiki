```yaml
- 'Lệnh 1'
- 'Lệnh 2'
# ...
```

# Lệnh này như thế nào?
Các câu lệnh được bắt đầu bằng dấu ``/`` hoặc ``!``. Trong đó:
- ``/`` có nghĩa là chạy lệnh dưới dạng người chơi (tức không có op)
- ``!`` chạy lệnh dưới dạng console.

VD:
```yaml
- '/say hi'
- '!tellraw @a {"text":"%player:name% chào mọi người kìa owo"}'
```