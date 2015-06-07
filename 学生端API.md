###### 注册
> `/student/register`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>password</td>
        <td>密码</td>
        <td>是</td>
        <td>加密</td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>短信验证码</td>
        <td>是</td>
        <td></td>
    </tr>    
</table>

***


###### 获取资料

> `/student/getProfile`

> `POST`

> `{status:0,data:{id:1,realName:'小周',fieldId:'1'}}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 更新资料

> `/student/updateProfile`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>realName</td>
        <td>真实姓名</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>fieldId</td>
        <td>求职意向id</td>
        <td>是</td>
        <td>多个以逗号分隔</td>
    </tr>
    <tr>
        <td>studentCard</td>
        <td>学生证url</td>
        <td>否</td>
        <td></td>
    </tr> 
    <tr>
        <td>gender</td>
        <td>性别</td>
        <td>否</td>
        <td></td>
    </tr>     
</table>

***

###### 登录
> 登录成功后，会生成唯一token，写入response。客户端随后操作，request均需传递该token，服务端均会验证该token

> `/student/login`

> `POST`

> `{status:0,msg:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>password</td>
        <td>密码</td>
        <td>是</td>
        <td>加密</td>
    </tr>
</table>

***

###### 猜你喜欢列表

> `/student/mayInterestList`

> `POST`

> `{status:0,data:[{"address":"","appreciateCount":0,"beginTime":1431611268020,"chargeType":"1,2","contactInfo":"","contacts":"","createTime":1431611268020,"description":"","distance":"20.5km","endTime":1431611268020,"favoriteCount":0,"fieldId":"2,4,5","id":16,"isAuction":"","jobType":"","latitude":0.0,"longitude":0.0,"merchantId":5,"merchantName":"maybeexist","needCount":100,"readCount":0,"referPrice":0.0,"regionId":100,"require":"活兒好，手巧","salary":0.0,"salaryUnit":"元","status":"","tag":"","title":"家教","updateTime":1431611268020,"workTime":"",applied:"0",favorited:"1",auctioned:"0"},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td>默认页大小为10</td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td>默认页号为1</td>
    </tr>
</table>

***

###### 兼职列表

> `/student/jobList`

> `POST`

> `{status:0,data:[{id:1,title:'照片英才',workTime:'上午 下午',readCount:20,favoriteCount:3,appreciateCount:3,fieldId:'1,2,3',needCount:2,salary:20.5,salaryUnit:'元',address:'南京市秦淮区街道',contacts:'陈小姐',contactInfo:'13711111111',longitude:20.123,latitude:123.032,chargeType:'1,2',isAuction:'N',referPrice:20.0,tag:'danger',beginTime:'1431694082048',endTime:'1431694082048',description:'负责向南京市沿街门面免费投放刊物',require:'身体健康',merchantId:'5',merchantName:'maybeexist',distance:'20.5km'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>searchValue</td>
        <td>查询关键字</td>
        <td>否</td>
        <td>
            具体值为一json字符串。各字段如下：
            jobType:兼职类型，兼职/实习/寒暑工/活动
            regionId:地区id
            title:首页搜索，按名称
            fieldId:类型id
            chargeType:结算类型
            filter:distance(离我最近)/time(最新发布)/isAuction(是否竞选)
        </td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
</table>

***

###### 兼职详情

> `/student/jobDetail`

> `POST`

> `{status:0,data:{id:1,title:'照片英才',workTime:'上午 下午',readCount:20,favoriteCount:3,appreciateCount:3,fieldId:'1,2,3',needCount:2,salary:20.5,salaryUnit:'元',address:'南京市秦淮区街道',contacts:'陈小姐',contactInfo:'13711111111',longitude:20.123,latitude:123.032,chargeType:'1,2',isAuction:'N',referPrice:20.0,tag:'danger',beginTime:'1431694082048',endTime:'1431694082048',description:'负责向南京市沿街门面免费投放刊物',require:'身体健康',merchantId:'5',merchantName:'maybeexist',distance:'20.5km',applied:"0",favorited:"1",auctioned:"0"}}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 收藏兼职

> `/student/saveFavorite`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 收藏列表

> `/student/favoriteList`

> `POST`

> `{status:0,data:[{id:1,title:'招聘促销',regionName:'苏州',fieldName:'促销',salary:20,salaryUnit:'元',tag:'hot',beginTime:'1431608860666',status:'end'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>    
</table>

***

###### 删除收藏

> `/student/deleteFavorite`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>favoriteId</td>
        <td>收藏id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 投诉

> `/student/saveComplaint`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>detail</td>
        <td>投诉内容</td>
        <td>是</td>
        <td></td>
    </tr>    
</table>

***

###### 报名

> `/student/applyJob`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>sendType</td>
        <td>发送简历方式</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>cvId</td>
        <td>简历id</td>
        <td>否</td>
        <td></td>
    </tr>         
</table>

***

###### 竞价

> `/student/applyAuction`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>price</td>
        <td>竞标价格</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>发送内容</td>
        <td>否</td>
        <td></td>
    </tr>         
</table>

***

###### 活动/小派对列表

> `/student/activityList`

> `POST`

> `{status:0,data:[{id:1,title:'愚人节求饭局',location:'苏州大学',dateTime:'1431608860666',type:'-1'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
</table>

***

###### 活动/小派对 详情

> `/student/activityDetail`

> `POST`

> `{status:0,data:[{id:1,title:'愚人节求饭局',location:'苏州大学',longitude:20.232,latitude:130.003,dateTime:'1431608860666',detail:'愚人节，找个人一块吃饭，看定影',type:'-1',comments:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',content:'这个活动不错',createTime:'1431608860666'},{xxx},{xxx}]members:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主'},{xxx},{xxx}]},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>activityId</td>
        <td>活动id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 派对达人列表

> `/student/topList`

> `POST`

> `{status:0,data:[{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>all(全服务器)/ region(区域)</td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域id</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>    
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>      
    
</table>

***

###### 蛋黄派列表

> `/student/articleList`

> `POST`

> `{status:0,data:[{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',title:'蛋黄派标题'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>    
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>      
    
</table>

***

###### 蛋黄派详情

> `/student/articleDetail`

> `POST`

> `{status:0,data:[{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',title:'蛋黄派标题',content:'蛋黄派内容'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>articleId</td>
        <td>蛋黄派id</td>
        <td>是</td>
        <td></td>
    </tr>    
    
</table>

***

###### 附近人列表

> `/student/neighbourList`

> `POST`

> `{status:0,data:[{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',distance:'200m'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>longitude</td>
        <td>经度</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>latitude</td>
        <td>纬度</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>                
    
</table>

***


###### 获取学生简要信息
> 用于查看好友信息，达人信息，附近的人信息等，可扩充字段

> `/student/getStudentInfo`

> `POST`

> `{status:0,data:[{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>studentId</td>
        <td>学生ID</td>
        <td>是</td>
        <td></td>
    </tr>
                  
    
</table>

***


###### 好友列表

> `/student/friendList`

> `POST`

> `{status:0,data:[{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>                
    
</table>

***

###### 添加好友

> `/student/applyFriend`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>friendId</td>
        <td>被添加者id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>好友类型</td>
        <td>否</td>
        <td></td>
    </tr>                
    
</table>

***

###### 删除好友

> `/student/deleteFriend`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>friendId</td>
        <td>好友id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 简历列表

> `/student/cvList`

> `POST`

> `**返回值取JSON数组中第一个元素作为学生简历**`

> `{status:0,data:[{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',school:'苏州大学',introduce:'我是一个好学生，希望雇用我',experience:'2014.06 在苏州大学兼职派单</br>',email:'xxx@gmail.com',qq:'333333333',age:24,height:178,isDefault:'N',regionId:100,status:"",title:"兼职简历"},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
</table>

***

###### 简历详情

> `/student/cvDetail`

> `POST`

> `{status:0,data:{id:1,nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',school:'苏州大学',introduce:'我是一个好学生，希望雇用我',experience:'2014.06 在苏州大学兼职派单</br>',email:'xxx@gmail.com',qq:'333333333',age:24,height:178,isDefault:'N',regionId:100,status:"",title:"兼职简历"}}`
<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>cvId</td>
        <td>简历id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 新建简历

> `/student/saveCV`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>title</td>
        <td>简历标题</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>isDefault</td>
        <td>是否默认简历</td>
        <td>否</td>
        <td>不带该属性时，默认为否</td>
    </tr>
    <tr>
        <td>status</td>
        <td>状态</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>age</td>
        <td>年龄</td>
        <td>是</td>
        <td>整型值</td>
    </tr>
        <tr>
        <td>height</td>
        <td>身高</td>
        <td>是</td>
        <td>整型值，单位为cm</td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>school</td>
        <td>学校</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>fieldId</td>
        <td>感兴趣的领域Id</td>
        <td>是</td>
        <td>多个id以逗号分隔</td>
    </tr>
    <tr>
        <td>introduce</td>
        <td>个人介绍</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>experience</td>
        <td>工作经历</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>email</td>
        <td>邮箱</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>qq</td>
        <td>qq</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>nickname</td>
        <td>昵称</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>gender</td>
        <td>性别</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>avatar</td>
        <td>头像</td>
        <td>否</td>
        <td></td>
    </tr>
</table>

***

###### 更新简历

> `/student/updateCV`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>cvId</td>
        <td>简历id
        <td>是</td>
        <td></td>
    </tr>    
    <tr>
        <td>title</td>
        <td>简历标题</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>isDefault</td>
        <td>是否默认简历</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>status</td>
        <td>状态</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>age</td>
        <td>年龄</td>
        <td>否</td>
        <td>整型值</td>
    </tr>
        <tr>
        <td>height</td>
        <td>身高</td>
        <td>否</td>
        <td>整型值，单位为cm</td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域id</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>school</td>
        <td>学校</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>fieldId</td>
        <td>感兴趣的领域Id</td>
        <td>否</td>
        <td>多个id以逗号分隔</td>
    </tr>
    <tr>
        <td>introduce</td>
        <td>个人介绍</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>experience</td>
        <td>工作经历</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>email</td>
        <td>邮箱</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>qq</td>
        <td>qq</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>nickname</td>
        <td>昵称</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>gender</td>
        <td>性别</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>avatar</td>
        <td>头像</td>
        <td>否</td>
        <td></td>
    </tr>
</table>

***

###### 删除简历

> `/student/deleteCV`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>cvId</td>
        <td>简历id
        <td>是</td>
        <td></td>
    </tr>    
</table>

***

###### 我的兼职列表

> `/student/myJobList`

> `POST`

> `{status:0,data:[{id:1,title:'照片英才',workTime:'上午 下午',readCount:20,favoriteCount:3,appreciateCount:3,fieldId:'1,2,3',needCount:2,salary:20.5,salaryUnit:'元',address:'南京市秦淮区街道',contacts:'陈小姐',contactInfo:'13711111111',longitude:20.123,latitude:123.032,chargeType:'1,2',isAuction:'N',referPrice:20.0,tag:'danger',beginTime:'1431694082048',endTime:'1431694082048',description:'负责向南京市沿街门面免费投放刊物',require:'身体健康',merchantId:'5',merchantName:'maybeexist',distance:'20.5km'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>  
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>        
</table>

***

###### 我的蛋黄派列表

> `/student/myArticleList`

> `POST`

> `{status:0,data:[{id:1,title:'蛋黄派标题',createTime:'1431608860666'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>  
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>        
</table>

***


###### 发布蛋黄派

> `/student/saveArticle`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>title</td>
        <td>蛋黄派标题</td>
        <td>是</td>
        <td></td>
    </tr> 
    <tr>
        <td>content</td>
        <td>蛋黄派内容</td>
        <td>是</td>
        <td></td>
    </tr>  
           
</table>

***


###### 修改蛋黄派

> `/student/updateArticle`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>articleId</td>
        <td>蛋黄派id</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
      <td>title</td>
      <td>蛋黄派标题</td>
      <td>是</td>
      <td></td>
    </tr> 
    <tr>
      <td>content</td>
      <td>蛋黄派内容</td>
      <td>是</td>
      <td></td>
    </tr>       
</table>

***


###### 删除我的蛋黄派

> `/student/deleteArticle`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>articleId</td>
        <td>蛋黄派id</td>
        <td>是</td>
        <td></td>
    </tr>  
           
</table>

***

###### 评论我的

> `/student/beCommentedList`

> `POST`

> `{status:0,data:[{id:1,commentType:'MTS',merchantId:2,merchantName:'苏大兼职顾问',jobId:3,jobTitle:'照片派单',addCount:5,createTime:'1431608860666'},{xxx},{xxx}]}`

>commentType 评论类型：MTS(商户评论学生)/STM(学生评论商户)/STJ(学生评论兼职)

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>        
           
</table>

***

###### 我的评论

> `/student/myCommentList`

> `POST`

> `{status:0,data:[{id:1,type:'activity',createTime:'1431608860666',content:'这个活动好，很多美女'},{xxx},{xxx}]}`

>commentType 评论类型：MTS(商户评论学生)/STM(学生评论商户)/STJ(学生评论兼职)
<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>        
           
</table>

***

###### 保存评论

> `/student/saveComment`

> `POST`

> `{status:0,data:'成功'}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>commentType</td>
        <td>评论类型</td>
        <td>是</td>
        <td>STM(学生评论商户)/STJ(学生评论兼职)</td>
    </tr>
    <tr>
        <td>toId</td>
        <td>被评论项ID</td>
        <td>是</td>
        <td>商户ID或者兼职ID</td>
    </tr> 
    <tr>
        <td>score</td>
        <td>评分</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>content</td>
        <td>评论内容</td>
        <td>是</td>
        <td></td>
    </tr>        
           
</table>

***

###### 检查更新

> `/student/checkVersion`

> `POST`

> `{status:0,data:{isNeed:'Y',type:'android',type:'url',file:'xxxxx',url:'xxxx.apk'}}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>客户端类型</td>
        <td>是</td>
        <td>ios6/ios7/android</td>
    </tr> 
    <tr>
        <td>version</td>
        <td>当前版本</td>
        <td>是</td>
        <td></td>
    </tr>       
</table>

***

###### 我的申请

> `/student/myApplyList`

> `POST`

> `{"status":"0","data":[{"address":"","appreciateCount":0,"beginTime":1431608860666,"chargeType":"","contactInfo":"","contacts":"","createTime":1431535086833,"description":"","distance":"20.5km","endTime":1431608860666,"favoriteCount":1,"fieldId":"chwl","id":8,"isAuction":"N","jobType":"兼职","latitude":70.7,"longitude":60.6,"merchantId":5,"merchantName":"","needCount":10,"readCount":0,"referPrice":1000.0,"regionId":100,"require":"","salary":50.5,"salaryUnit":"RMB","status":"approve","tag":"","title":"发传单","updateTime":1431535086833,"workTime":"",applied:"0",favorited:"1",auctioned:"0"},{xxxx},{xxxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pageSize</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>page</td>
        <td>分页</td>
        <td>否</td>
        <td></td>
    </tr>             
</table>

***

###### 保存个人设置

> `/student/saveSetting`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>设置详情</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 退出

> `/student/logout`

> `POST`

> `{status:0,msg:成功}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>phone</td>
        <td>手机号</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***
       