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

### 获取教师id和tname
> GET: urlBase/teacher/id
- 返回： [{id:'xxx',tname:'xxx'}] 

### 新增学生教师信息
> POST: urlBase/user/insert
- 新增学生信息提交参数
> { role: 0， id:"学号",name:"姓名", age:"20", sex:"男", major:"专业", depart:"部门",term:'学期',year:'年级'}
- 新增教师信息提交参数
> { role: 1， id:'编号', tname:'姓名', tsex:'性别', tdepart:'部门', class_cno:'课程ID'}

### 删除学生教师信息
> DEL: urlBase/user/delete/{id}/{role}
- id: 用户id role: 1:教师 0:学生

### 修改学生教师信息
> PUT: urlBase/user/edit
- 修改学生信息提交参数
> { role: 0， id:"学号",name:"姓名", age:"20", sex:"男", major:"专业", depart:"部门",term:'学期',year:'年级',passwd:'密码'}
- 修改教师信息提交参数
> { role: 1， id:'编号', tname:'姓名', tsex:'性别', tdepart:'部门', class_cno:'课程ID',passwd:'密码'}

### 新增课程
> POST: urlBase/class/insert
- 新增课程信息提交参数
> { id:'课程id', name:'课程名', credit:'学分', ctime:'学时',type:'选修/必修', teacher_id:'教师编号'}

### 删除课程信息
> DEL: urlBase/class/delete/{id}
- id: 课程id

### 修改课程信息
> PUT: urlBase/class/edit
- 修改课程信息提交参数
> { id:'课程id',name:'课程名', credit:'学分', ctime:'学时',type:'选修/必修' teacher_id:'教师编号'}

### 获取所有课程信息
> GET: urlBase/class/info
- 返回所有课程


