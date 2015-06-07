###### 注册
> `/merchant/register`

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

> `/merchant/getProfile`

> `POST`

> `{status:0,data:{id:1,name:'商户',description:'一家好公司',contacts:'周先生',contactInfo:'南京市',businessLicencePic:'aaa.png',avatar:'bbb.png',fieldId:'1,3,4'}}`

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
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>contacts</td>
        <td>负责人</td>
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
        <td>address</td>
        <td>地址</td>
        <td>是</td>
        <td></td>
    </tr>            
    <tr>
        <td>businessLicencePic</td>
        <td>营业执照</td>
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
        <td>加密</td>
    </tr>
</table>

***
###### 退出

> `/merchant/logout`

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
###### 已发布的招聘列表

> `/merchant/postedJobList`

> `POST`

> `{status:0,data:[{id:1,title:'照片英才',workTime:'上午 下午',readCount:20,favoriteCount:3,appreciateCount:3,fieldId:'1,2,3',needCount:2,salary:20.5,salaryUnit:'元',address:'南京市秦淮区街道',contacts:'陈小姐',contactInfo:'13711111111',longitude:20.123,latitude:123.032,chargeType:'1,2',isAuction:'N',referPrice:20.0,tag:'danger',beginTime:'1431694082048',endTime:'1431694082048',description:'负责向南京市沿街门面免费投放刊物',require:'身体健康',merchantId:'5',merchantName:'maybeexist',distance:'20.5km'}]}`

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

###### 兼职详情

> `/merchant/jobDetail`

> `POST`

> `{status:0,data:{id:1,title:'照片英才',workTime:'上午 下午',readCount:20,favoriteCount:3,appreciateCount:3,fieldId:'1,2,3',needCount:2,salary:20.5,salaryUnit:'元',address:'南京市秦淮区街道',contacts:'陈小姐',contactInfo:'13711111111',longitude:20.123,latitude:123.032,chargeType:'1,2',isAuction:'N',referPrice:20.0,tag:'danger',beginTime:'1431694082048',endTime:'1431694082048',description:'负责向南京市沿街门面免费投放刊物',require:'身体健康',merchantId:'5',merchantName:'maybeexist',distance:'20.5km'}}`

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

###### 发布或更新招聘

> `传入正确的jobid参数，则更新对于的招聘。否则发布新的招聘`

> `/merchant/saveOrUpdateJob`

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
        <td>否</td>
        <td></td>
    </tr>    
    <tr>
        <td>title</td>
        <td>标题</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域</td>
        <td>是</td>
        <td></td>
    </tr>
  <tr>
        <td>fieldId</td>
        <td>种类</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>merchantId</td>
        <td>商家id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobType</td>
        <td>类型</td>
        <td>是</td>
        <td>暑假工，实习，兼职</td>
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
        <td>结算方式</td>
        <td>否</td>
        <td>1 表示按时结算 ，2表示按日结算，3 表示按周结算 ，4表示按月结算 ，5表示按件结算。多种结算方式并存时，以逗号分隔</td>
    </tr> 
    <tr>
        <td>beginTime</td>
        <td>开始日期</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>endTime</td>
        <td>截止日期</td>
        <td>否</td>
        <td></td>
    </tr>     
    <tr>
        <td>workTime</td>
        <td>兼职时间</td>
        <td>否</td>
        <td></td>
    </tr> 
    <tr>
        <td>description</td>
        <td>兼职描述</td>
        <td>否</td>
        <td></td>
    </tr>     
    <tr>
        <td>require</td>
        <td>兼职要求</td>
        <td>否</td>
        <td></td>
    </tr>                                
</table>

***

###### 删除招聘

> `/merchant/deleteJob`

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
        <td>jobId</td>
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
        <td>jobId</td>
        <td>职位id</td>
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
        <td>jobId</td>
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>auctionId</td>
        <td>竞价id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 简历列表

> `/merchant/cvList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'adbXdkjf.png',score:200,workCount:10,slogan:'我的时间，我做主',school:'苏州大学',profile:'我是一个好学生，希望雇用我'},{xxx},{xxx}]}`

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
        <td>职位id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>apply 申请状态,approve 已通过</td>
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

> `/merchant/cvDetail`

> `POST`

> `{status:0,data:{id:1,phone:'13711111111',nickname:'大将军',realName:'方乐乐',gender:'女',regionId:1,avatar:'adbXdkjf.png',fieldId:'1,3,4'score:200,slogan:'我的时间，我做主',school:'苏州大学',introduce:'我是一个好学生，希望雇用我',experience:'2014.06 在苏州大学兼职派单</br>',email:'xxx@gmail.com',qq:'333333333',age:24,height:178}}`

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
        <td>jobId</td>
        <td>职位id</td>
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

###### 找过的人列表

> `/merchant/employedList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'adbXdkjf.png',score:200,workCount:10,slogan:'我的时间，我做主',school:'苏州大学',profile:'我是一个好学生，希望雇用我'},{xxx},{xxx}]}`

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

###### 系统推荐的人列表

> `/merchant/recommendList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'adbXdkjf.png',score:200,workCount:10,slogan:'我的时间，我做主',school:'苏州大学',profile:'我是一个好学生，希望雇用我'},{xxx},{xxx}]}`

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
        <td>pageize</td>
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


###### 找人列表

> `/merchant/searchList`

> `POST`

> `{status:0,data:[{id:1,phone:'13711111111',nickname:'大将军',gender:'男',avatar:'adbXdkjf.png',score:200,workCount:10,slogan:'我的时间，我做主',school:'苏州大学',profile:'我是一个好学生，希望雇用我'},{xxx},{xxx}]}`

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
        <td>regionId</td>
        <td>区域id</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>fieldId</td>
        <td>类型</td>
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
        <td>studentId</td>
        <td>学生id</td>
        <td>是</td>
        <td></td>
    </tr>
    <tr>
        <td>jobId</td>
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
        <td>是</td>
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

###### 更新营业执照/个人身份证

> `/merchant/updateBusinessLicence`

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
        <td>businessLicence</td>
        <td>营业执照/个人身份证key</td>
        <td>是</td>
        <td></td>
    </tr>       
</table>

***
