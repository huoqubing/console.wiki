###### 注册
> `/merchant/register`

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
        <td>password</td>
        <td>密码</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>短信验证码</td>
        <td>是</td>
        <td></td>
    </tr>    
</table>

***

###### 更新资料

> `/merchant/updateProfile`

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
        <td>name</td>
        <td>名称</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>description</td>
        <td>描述</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>contacts</td>
        <td>联系人</td>
        <td>是</td>
        <td></td>
    </tr>        
    <tr>
        <td>contactInfo</td>
        <td>联系信息</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>address</td>
        <td>地址</td>
        <td>是</td>
        <td></td>
    </tr>           
    <tr>
        <td>field</td>
        <td>求职意向id</td>
        <td>是</td>
        <td>多个以逗号分隔</td>
    </tr>    
</table>

***

###### 登录
> 登录成功后，会生成唯一token，写入response。客户端随后操作，request均会传递该token，服务端均会验证该token

> `/merchant/login`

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
        <td>password</td>
        <td>密码</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 已发布的招聘列表

> `/merchant/postedJobList`

> `POST`

> `{status:0,data:[{id:1,title:'招聘促销英才',readCount:20,status:'招聘中',createTime:'2015-03-30 10:20:22',tag:''}]}`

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
        <td>pagesize</td>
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

> `/merchant/jobDetail`

> `POST`

> `{status:0,data:{id:1,title:'照片英才',regionName:'苏州',readCount:20,fieldName:'促销',needCount:2,salary:20.5,salaryUnit:'天',address:'苏州市',contacts:'陈小姐',contactInfo:'13711111111',longitude:20.123,latitude:123.032,beginTime:'2015-03-30 20:23:23',chargeType:'cash',isAuction:'N',referPrice:20.0,tag:'danger'}}`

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
        <td>jobid</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 发布招聘

> `/merchant/saveJob`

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
        <td>标题</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>region</td>
        <td>区域</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>field</td>
        <td>种类</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>needCount</td>
        <td>所需人数</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>salary</td>
        <td>薪水</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>salaryUnit</td>
        <td>薪水单位</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>address</td>
        <td>地址</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>contacts</td>
        <td>联系人</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>contactInfo</td>
        <td>联系方式</td>
        <td>否</td>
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
        <td>isAuction</td>
        <td>是否竞价</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>referPrice</td>
        <td>参考价格</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>chargeType</td>
        <td>结算类型</td>
        <td>否</td>
        <td></td>
    </tr> 
    <tr>
        <td>endTime</td>
        <td>截止日期</td>
        <td>否</td>
        <td></td>
    </tr>     
                            
</table>

***

###### 修改招聘

> `/merchant/updateJob`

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
        <td>jobid</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>    
    <tr>
        <td>title</td>
        <td>标题</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>region</td>
        <td>区域</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>field</td>
        <td>种类</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>needCount</td>
        <td>所需人数</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>salary</td>
        <td>薪水</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>salaryUnit</td>
        <td>薪水单位</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>address</td>
        <td>地址</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>contacts</td>
        <td>联系人</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>contactInfo</td>
        <td>联系方式</td>
        <td>否</td>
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
        <td>isAuction</td>
        <td>是否竞价</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>referPrice</td>
        <td>参考价格</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>chargeType</td>
        <td>结算类型</td>
        <td>否</td>
        <td></td>
    </tr> 
    <tr>
        <td>endTime</td>
        <td>截止日期</td>
        <td>否</td>
        <td></td>
    </tr>     
                            
</table>

***

###### 删除招聘

> `/merchant/deleteJob`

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
        <td>jobid</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 竞价列表

> `/merchant/auctionList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',school:'苏州大学',price:233.0,detail:'价格还可以商量'}]}`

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
        <td>jobid</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pagesize</td>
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

###### 选择竞价

> `/merchant/selectAuction`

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
        <td>jobid</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>auctionid</td>
        <td>竞价id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 简历列表

> `/merchant/cvList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',school:'苏州大学',profile:'我是一个好学生，希望雇用我'},{xxx},{xxx}]}`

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
        <td>jobid</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>pagesize</td>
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

> `/merchant/cvDetail`

> `POST`

> `{status:0,data:{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主',school:'苏州大学',profile:'我是一个好学生，希望雇用我',experience:'2014.06 在苏州大学兼职派单</br>',email:'xxx@gmail.com',qq:'333333333',age:24,height:178}}`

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
        <td>cvid</td>
        <td>简历id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 选择简历

> `/merchant/selectCV`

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
        <td>jobid</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>cvid</td>
        <td>简历id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 找过的人列表

> `/merchant/employedList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主'},{xxx},{xxx}]}`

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
        <td>pagesize</td>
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

###### 系统推荐的人列表

> `/merchant/recommendList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'http://qiniu.com/img/adbXdkjf.png',score:200,slogan:'我的时间，我做主'},{xxx},{xxx}]}`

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
        <td>pagesize</td>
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

###### 给学生评价

> `/merchant/saveComment`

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
        <td>studentid</td>
        <td>学生id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobid</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>score</td>
        <td>评分</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>content</td>
        <td>内容</td>
        <td>否</td>
        <td></td>
    </tr>      
</table>

***

###### 保存个人设置

> `/merchant/saveSetting`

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
