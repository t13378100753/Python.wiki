### 字典的添加、删除、修改操作

   id_db = {
      
      610322: {
          'name': "马云",
          'age': 22,
          'addr': '上海'
      },
      610321: {
          'name': "二狗",
          'age': 22,
          'addr': '北京'
      },
      610323: {
          'name': "铁柱",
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