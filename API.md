# API接口说明（临时）
当前默认的端口是8088，有需要可以去config.py修改。

## /nsis

- url

http://192.168.2.118:8088/nsis

- 请求方法

post

- 参数

`site` 站点名

`path` 文件路径

`id` 数据id

`name` 文件名，不需要后缀。NSIS脚本默认只打包EXE文件

`title` 文件标题

```
{"site": "pc6", "path": "pc6_soure\\2016-6", "id": 22, "name": "Git-2.7.2-64-bit", "title": "版本控制工具git"}
```

- 响应

成功响应200状态，并返回响应体**success**

失败会响应500或者400，会有响应错误信息