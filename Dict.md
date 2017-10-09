### dict全称dictionary，在其他语言中也称为map，使用键-值（key-value）存储

#### 字典的添加、删除、修改操作
  id_db = {
      610322: {
          'name': "AAAA",
          'age': 22,
          'addr': '上海'
      },
      610321: {
          'name': "BBBB",
          'age': 22,
          'addr': '北京'
      },
      610323: {
          'name': "CCCC",
          'age': 22,
         'addr': '大连'
      }
  }

print(id_db[610323])<br>
id_db[610323]['name'] = "star"   &emsp;   # 修改<br>
id_db[610323]['qq_num'] = "123456789"   &emsp;  # 新增<br>
id_db[610323].pop("addr")     &emsp;   # 删除一个指定的<br>
v = id_db.get(610323)   &emsp;  # 获取<br>
 print(v)<br>

#### 更新字典

dic2 = {
    610323: {
        'name': "旺旺",
        'age': 22,
        'addr': '香港'
    },
}<br>
id_db.update(dic2)<br>
print(id_db) &emsp; # 使用dic2覆盖/更新id_db

#### 字典中元素的获取方法
  d = id_db.get(610323)<br>
  print(d)