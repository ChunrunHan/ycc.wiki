### 开发接口：urlBase = http://192.168.16.126:12345/studentdb
### 生产接口：urlBase = http://www.rainrain.xin:12345/studentdb
### 学生教师登录
> GET: urlBase/user/login/{id}/{password}/{role}
- id:用户账号 password:用户密码 role:1：教师 0：学生

### 获取所有学生信息
> GET: urlBase/student/info/{page}/{size}
- page: 页数，从0开始。 size：条数，一页多少条数据。

### 获取所有教师信息
> GET: urlBase/teacher/info/{page}/{size}
- page: 页数，从0开始。 size：条数，一页多少条数据。

### 获取所有课程信息
> GET: urlBase/studentdb/class/info
- 返回所有课程

### 新增学生教师信息
> POST: urlBase/user/insert
#### 新增学生信息提交参数
> { role: 0， id:"学号",name:"姓名", age:"20", sex:"男", major:"专业", depart:"部门",term:'学期',year:'年级'}
#### 新增教师信息提交参数
> { role: 1， id:'编号', tname:'姓名', tsex:'性别', tdepart:'部门', class_cno:'课程'}



