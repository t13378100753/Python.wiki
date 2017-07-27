s1 = {"11", "22", "33"}<br>
s2 = {"22", "33", "44"}<br>
s3 = s1.difference(s2) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;# s1中存在，s2中不存在的<br>
s4 = s2.difference(s1) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;# s2中存在，s1中不存在的<br>
s5 = s1.symmetric_difference(s2)&emsp;&emsp; # 输出结果 {"11", "44"} 把s1 s2中相同的都去掉，不同的取出来<br>
s1.difference_update(s2)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;# s1中存在，s2中不存在的将输出结果更新至s1<br>
s1.symmetric_difference_update(s2)&emsp;# 将s1 s2中不同的取出来并更新至s1<br>
s1.discard(11) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; # 移除指定元素，如果不存在不报错<br>
s1.remove("11") &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; # 移除指定元素，如果不存在则报错<br>
s1.pop()&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;# set为无序，不用加参数，随机移除<br>
s6 = s1.intersection(s2) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; # 取交集：s1 s2 中相同的输出到s3<br>
s1.intersection_update(s2) &emsp;&emsp;&emsp;&emsp;&emsp;# 取交集并更新到s1中<br>
s7 = s1.isdisjoint(s2) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; # 判断s1与s2有没有交集，如果没有交集返回true 否则返回false<br>
s8 = s1.union(s2)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;# 并集：将s1与s2合并，如有重复则去重<br>

li = [55, 66, 77, 88]<br>
s1.update(li)&emsp;&emsp;&emsp;&emsp;# 批量更新<br>
print(s3, s4, s5, s6, s7, s8)

# 练习
old_dict = {
    "1": 8,
    "2": 5,
    "4": 2,
}<br>

new_dict = {
    "1": 8,
    "2": 5,
    "3": 2,
}<br>
# 使用“new_dict”更新“old_dict”
### 删除哪几个槽位
### 更新哪几个槽位
### 增加哪几个槽位

old_keys = old_dict.keys()   &emsp;&emsp;&emsp;&emsp;             # 找到old_dict中所有的key<br>
old_set = set(old_keys)      &emsp;&emsp;&emsp;&emsp;             # 将old_dict中所有的key转换为元素<br>
old_set = set(old_dict.keys())&emsp;&emsp;&emsp;&emsp;              # 以上两句的简写<br>
old_v = set(old_dict.values())&emsp;&emsp;&emsp;&emsp;              # 找到old_dict中所有的values转换为元素<br>

new_keys = new_dict.keys()&emsp;&emsp;&emsp;&emsp;                # 找到new_dict中所有的key<br>
new_set = set(new_keys)&emsp;&emsp;&emsp;&emsp;                   # 将new_dict中所有的key转换为元素<br>
new_set = set(new_dict.keys())&emsp;&emsp;&emsp;&emsp;              # 以上两句的简写<br>
new_v = set(new_dict.values())&emsp;&emsp;&emsp;&emsp;              # 找到new_dict中所有的values转换为元素<br>

remove_set = old_set.difference(new_set)&emsp;&emsp;&emsp;&emsp;    # 找到需要删除的 old_set中存在的，new_set中不存在的<br>
remove_v = old_v.difference(new_v)&emsp;&emsp;&emsp;&emsp;          # 找到需要删除的 old_v中存在的，new_v中不存在的<br>

add_set = new_set.difference(old_set)&emsp;&emsp;&emsp;&emsp;       # 找到需要增加的 new_set中存在的，old_set中不存在的<br>
add_v = new_v.difference(old_v)&emsp;&emsp;&emsp;&emsp;             # 找到需要删除的 new_v中存在的，old_v中不存在的<br>

update_set = old_set.intersection(new_set)&emsp;&emsp;&emsp;&emsp;  # 找到两个中相同的<br>
update_v = old_set.intersection(new_v)&emsp;&emsp;&emsp;&emsp;      # 找到两个中相同的<br>

print(old_set, new_set, remove_set, add_set, update_set)<br>
print(old_v)<br>print(new_v)