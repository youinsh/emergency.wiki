## 访问地址

线上访问地址: 

测试访问地址: https://apitest2.youinsh.cn

## 用户--后台用户登录
```
POST  /api/v1/user/system/login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|


#### 请求示例
```json
POST  /api/v1/user/system/login/

Content-Type: application/json
{
    "username":"xxx",
    "password":"xxx"
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "jwt_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NzI1Mjk0ODIsImVtYWlsIjoiIiwidXNlcm5hbWUiOiJhZGFtIiwidXNlcl9pZCI6Mn0.OaPS5gC5ka_aqUqPNbLLyZXPHCo75onRPff3bZx1ctg",
        "exprise_time": 1572529482
    }
}
```

## 用户--创建后台用户
```
POST  /api/v1/user/system/create_user/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|
|name|`str`|是|姓名|
|phone|`str`|是|手机号码|
|org_name|`str`|是|后台企业名|



#### 请求示例
```json
POST  /api/v1/user/system/create_user/

Content-Type: application/json
{
    "username": "adam1",
    "password": "123456",
    "name": "张军测试1",
    "phone": "1392019392",
    "org_name": "张企业"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 用户--创建前台用户
```
POST  /api/v1/user/create_ordinary_user/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|
|name|`str`|是|姓名|
|phone|`str`|是|手机号码|
|department|`int`|是|所属的部门id|
|position|`str`|是|职位|

#### 请求示例
```json
POST  /api/v1/user/create_ordinary_user/

Content-Type: application/json
{
    "department": 1,
    "name": "小张",
    "position": "保安",
    "phone": "1231213",
    "username": "xiaozhang",
    "password": "123456"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 用户--人员管理-人员列表
```
GET /api/v1/user/personnel_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/user/personnel_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "next": null,
    "msg": "success",
    "count": 2,
    "result": [
        {
            "user": "4",    //用户id
            "department_id": "1",//部门id
            "department_name": "技术部",//部门名称
            "user_info": {
                "userinfo_id": 4,//userinfo的id
                "name": "小强",//姓名
                "nickname": null,//昵称
                "position": "业务员",//职位
                "tel": "13123213"//手机
            }
        },
        {
            "user": "5",
            "department_id": "1",
            "department_name": "技术部",
            "user_info": {
                "userinfo_id": 5,
                "name": "小网",
                "nickname": null,
                "position": "违法",
                "tel": "1312321213"
            }
        }
    ],
    "code": 200,
    "previous": null
}
```

## 用户--可添加部门的人员列表
```
GET /api/v1/user/list_user/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/user/list_user/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": [
        {
            "user_id": "6",//用户id
            "userinfo_id": 6,//用户信息表的id
            "name": "小张",//姓名
            "nickname": null,//昵称
            "position": "保安",//职位
            "tel": "1231213"//手机
        }
    ],
    "code": 200,
    "next": null,
    "count": 1,
    "msg": "success",
    "previous": null
}
```


## 用户--从部门删除用户
```
POST  /api/v1/user/del_personnel/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|user_id|`int`|是|用户id|

#### 请求示例
```json
POST  /api/v1/user/del_personnel/

Content-Type: application/json
{
    "user_id": 1,
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 用户--修改用户信息
```
POST  /api/v1/user/del_personnel/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|user_id|`int`|是|用户id|
|name|`str`|否|用户姓名|
|nickname|`str`|否|昵称|
|position|`str`|否|职位|
|tel|`str`|否|手机号码|

#### 请求示例
```json
POST  /api/v1/user/del_personnel/
参数不修改的不用带入接口，修改哪个带入哪个
Content-Type: application/json
{
    "user_id": 1,
    "name":"喝咖啡后"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 部门--部门列表
```
GET /api/v1/enterprise/list_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/enterprise/list_department/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "previous": null,
    "result": [
        {
            "id": 1,//部门id
            "name": "技术部",//部门名称
            "description": "技术部门的介绍",//部门介绍
            "enterprise": "2",//所属企业
            "active": 1,//是否允许显示
            "create_time": "2019-10-25T09:18:40.207669"
        },
        {
            "id": 2,
            "name": "行政部",
            "description": "行政部门的介绍",
            "enterprise": "2",
            "active": 1,
            "create_time": "2019-10-25T09:19:15.975261"
        },
        {
            "id": 3,
            "name": "设计部",
            "description": "设计部门的介绍",
            "enterprise": "2",
            "active": 1,
            "create_time": "2019-10-25T09:26:14.719459"
        }
    ],
    "count": 3,
    "msg": "success",
    "next": null
}
```


## 部门--创建部门
```
POST  /api/v1/enterprise/create_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|name|`str`|是|部门名称|
|description|`str`|是|部门简介|

#### 请求示例
```json
POST  /api/v1/enterprise/create_department/

Content-Type: application/json
{
    "name": "xx",
    "description": "ss"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 部门--删除部门
```
POST  /api/v1/enterprise/del_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|department_id|`int`|是|部门id|

#### 请求示例
```json
POST  /api/v1/enterprise/del_department/

Content-Type: application/json
{
    "department_id": 1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 部门--修改部门信息
```
POST  /api/v1/enterprise/up_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|department_id|`int`|是|部门id|
|name|`str`|否|部门名称|
|description|`str`|否|部门简介|


#### 请求示例
```json
POST  /api/v1/enterprise/up_department/
修改哪个参数带入哪个参数，不修改不带入
Content-Type: application/json
{
    "department_id": 1,
    "name":"xx"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```



## 房间--房间列表
```
GET /api/v1/course/room_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/room_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": [
        {
            "id": 1,//房间id
            "video_id": "286820eef92611e9be52881fa100a65e",//房间唯一标识
            "title": "第一个房间",//房间名称
            "description": "房间介绍"//房间介绍
        },
        {
            "id": 2,
            "video_id": "394e0e3ef92611e9a02a881fa100a65e",
            "title": "第2个房间",
            "description": "房间2介绍"
        }
    ],
    "code": 200,
    "count": 2,
    "previous": null,
    "next": null,
    "msg": "success"
}
```



## 房间--创建房间
```
POST  /api/v1/course/create_room/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|title|`str`|是|房间名称|
|description|`str`|是|房间介绍|
|image|`str`|否|房间图片|


#### 请求示例
```json
POST  /api/v1/course/create_room/

Content-Type: application/json
{
    "title": "第2个房间",
    "description": "房间2介绍",
    "image": "xxx.jpg"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 房间--房间列表
```
GET /api/v1/course/fetch_room_token/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/fetch_room_token/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": {
        "room_token": "QPGXe0XBk9CMOcwmeYL_wr0YmpOtsch0JUTZ4j_q:tjjBsUay7GunlHeGZrfzp77E4sk=:eyJwZXJtaXNzaW9uIjogInVzZXIiLCAiZXhwaXJlQXQiOiAxNTcyMjMyNjM1LCAidXNlcklkIjogIlx1NWYyMFx1NTE5Ylx1NmQ0Ylx1OGJkNTEiLCAicm9vbU5hbWUiOiAxLCAiYXBwSWQiOiAiZHAwNzR5ZDI1In0=",
        "leancloud_id": "5db64ed7c8959c006563a5f7"
    },
    "msg": "success",
    "code": 200
}
```

## 房间--修改房间信息
```
POST  /api/v1/course/up_room/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course_id|`str`|是|房间id|
|description|`str`|是|房间介绍|
|title|`str`|否|房间名称|


#### 请求示例
```json
POST  /api/v1/course/up_room/

Content-Type: application/json
{
    "course_id": 1,
    "title": "第一",
    "description": "第一介绍"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 房间--删除房间
```
POST  /api/v1/course/del_room/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course_id|`str`|是|房间id|



#### 请求示例
```json
POST  /api/v1/course/del_room/

Content-Type: application/json
{
    "course_id": 1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 房间--获取房间观看拉流地址
```
GET /api/v1/course/get_stream_url/{{id}}
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/get_stream_url/{{id}}

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": {
        "app_name": "youin-test",
        "url_flv": "https://pili-live-hdl.live.qiniutest.youinsh.cn/youin-staging/1.flv",
        "stream_name": 1,
        "url_rtmp": "rtmp://pili-live-rtmp.live.qiniutest.youinsh.cn/youin-staging/1/",
        "url_hls": "https://pili-live-hls.live.qiniutest.youinsh.cn/youin-staging/1.m3u8",
        "pulish_url": "rtmp://pili-publish.live.qiniutest.youinsh.cn/youin-staging/1/"
    },
    "code": 200,
    "msg": "success"
}
```



## 报警--创建报警类型
```
POST  /api/v1/course/create_alarm_type/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|name|`str`|是|类型名称|


#### 请求示例
```json
POST  /api/v1/course/create_alarm_type/

Content-Type: application/json
{
    "name": "火灾"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 报警--报警类型列表
```
GET /api/v1/course/alarm_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/alarm_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "count": 4,
    "code": 200,
    "result": [
        {
            "id": 1,
            "name": "火警",
            "enterprise": "2"
        },
        {
            "id": 2,
            "name": "打架",
            "enterprise": "2"
        },
        {
            "id": 3,
            "name": "盗窃",
            "enterprise": "2"
        },
        {
            "id": 4,
            "name": "纠纷",
            "enterprise": "2"
        }
    ],
    "msg": "success",
    "next": null,
    "previous": null
}
```


## 报警--删除报警类型
```
POST  /api/v1/course/del_alarm_type/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_id|`int`|是|报警类型id|


#### 请求示例
```json
POST  /api/v1/course/del_alarm_type/

Content-Type: application/json
{
    "alarm_id": 1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 报警--更新报警类型
```
POST  /api/v1/course/up_alarm_type/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_id|`int`|是|类型id|
|name|`str`|是|类型名称|


#### 请求示例
```json
POST  /api/v1/course/up_alarm_type/

Content-Type: application/json
{
    "name": "火灾",
    "alarm_id":1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 报警--报警统计记录
```
GET /api/v1/course/alarm_statistics/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/alarm_statistics/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "count": 1,
    "code": 200,
    "previous": null,
    "msg": "success",
    "result": [
        {
            "id": 1,//统计id
            "user_id": "2",//报警人id
            "username": "张军测试1",//报警人姓名
            "course_name": "第一",//报警房间名称
            "course_id": "1",//报警房间id
            "alarm_type": "打架",//报警类型
            "alarm_area": "吴中路合川路路口",//报警地点
            "participants_num": 3,//参与者人数
            "create_time": "2019-10-28T13:41:49.082621"//报警时间
        }
    ],
    "next": null
}
```

## 报警--新报警记录
```
POST  /api/v1/course/new_alarm/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`int`|是|房间id|
|alarm_type|`int`|是|报警类型id|
|alarm_area|`int`|是|报警地区|

#### 请求示例
```json
POST  /api/v1/course/up_alarm_type/

Content-Type: application/json
{
    "course": 1,
    "alarm_type": 2,
    "alarm_area": "吴中路合川路路口"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 报警--新参与记录
```
POST  /api/v1/course/new_alarm/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`int`|是|房间id|
|start_time|`str`|是|开始时间|
|end_time|`str`|是|结束时间|
|duration|`int`|是|耗时/秒|

#### 请求示例
```json
POST  /api/v1/course/new_alarm/

Content-Type: application/json
{
    "course": 1,
    "start_time": "2019-10-28 15:09:05",
    "end_time": "2019-10-28 15:16:10",
    "duration": 5
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```



## 报警--参与者记录
```
POST  /api/v1/course/participant_statistics/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_info|`int`|是|报警记录的id|

#### 请求示例
```json
POST  /api/v1/course/participant_statistics/

Content-Type: application/json
{
    "alarm_info": 1
}
```
### 返回
```json
{
    "result": [
        {
            "user_id": "4",
            "username": "小强",
            "total_view_time": "20.00",
            "end_time": "2019-10-28T15:10:10",
            "start_time": "2019-10-28T15:06:55"
        },
        {
            "user_id": "5",
            "username": "小王",
            "total_view_time": "20.00",
            "end_time": "2019-10-28T15:13:10",
            "start_time": "2019-10-28T15:09:05"
        },
        {
            "user_id": "6",
            "username": "小张",
            "total_view_time": "10.00",
            "end_time": "2019-10-28T15:16:10",
            "start_time": "2019-10-28T15:09:05"
        }
    ],
    "code": 200,
    "msg": "success"
}
```


