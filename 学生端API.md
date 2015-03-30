###### 注册
> `/student/register`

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

> `/student/updateProfile`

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
        <td>realName</td>
        <td>真实姓名</td>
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

> `/student/login`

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

###### 重设密码

> `/student/resetPassword`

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
        <td>newPassword</td>
        <td>新密码</td>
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

###### 验证重设密码所需的验证码

> `/student/checkResetPasswordSmsCode`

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
        <td>smsCode</td>
        <td>短信验证码</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 首页轮播列表

> `/student/advertisementList`

> `POST`

> `{status:0,data:[]}`

***

###### 猜你喜欢列表

> `/student/mayInterestList`

> `POST`

> `{status:0,data:[]}`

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

###### 兼职列表

> `/student/jobList`

> `POST`

> `{status:0,data:[]}`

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
        <td>searchType</td>
        <td>查询类型</td>
        <td>否</td>
        <td></td>
    </tr>
    <tr>
        <td>searchValue</td>
        <td>查询关键字</td>
        <td>否</td>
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

> `/student/jobDetail`

> `POST`

> `{status:0,data:{}}`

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
        <td>jobid</td>
        <td>兼职id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 收藏列表

> `/student/favoriteList`

> `POST`

> `{status:0,data:[]}`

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

###### 删除收藏

> `/student/deleteFavorite`

> `POST`

> `{status:0,data:[]}`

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
        <td>favoriteid</td>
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
        <td>jobid</td>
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
        <td>jobid</td>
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
        <td>cvid</td>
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
        <td>jobid</td>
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

> `{status:0,data:[]}`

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

###### 活动/小派对 详情

> `/student/activityDetail`

> `POST`

> `{status:0,data:{}}`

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
        <td>activityid</td>
        <td>活动id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 派对达人列表

> `/student/topList`

> `POST`

> `{status:0,data:[]}`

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
        <td>全服务器/区域</td>
    </tr>
    <tr>
        <td>regionid</td>
        <td>区域id</td>
        <td>否</td>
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

###### 蛋黄派列表

> `/student/articleList`

> `POST`

> `{status:0,data:[]}`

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

###### 蛋黄派详情

> `/student/articleDetail`

> `POST`

> `{status:0,data:{}}`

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
        <td>articleid</td>
        <td>蛋黄派id</td>
        <td>是</td>
        <td></td>
    </tr>    
    
</table>

***

###### 附近人列表

> `/student/neighbourList`

> `POST`

> `{status:0,data:[]}`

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

###### 好友列表

> `/student/friendList`

> `POST`

> `{status:0,data:[]}`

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
        <td>friendid</td>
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
        <td>friendid</td>
        <td>好友id</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 简历列表

> `/student/cvList`

> `POST`

> `{status:0,data:[]}`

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
        <td>content</td>
        <td>简历内容</td>
        <td>是</td>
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
        <td>cvid</td>
        <td>简历id
        <td>是</td>
        <td></td>
    </tr>    
    <tr>
        <td>content</td>
        <td>简历内容</td>
        <td>是</td>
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
        <td>cvid</td>
        <td>简历id
        <td>是</td>
        <td></td>
    </tr>    
</table>

***

###### 我的兼职列表

> `/student/myJobList`

> `POST`

> `{status:0,data:[]}`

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

###### 我的蛋黄派列表

> `/student/myArticleList`

> `POST`

> `{status:0,data:[]}`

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

> `{status:0,data:[]}`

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

###### 我的评论

> `/student/myCommentList`

> `POST`

> `{status:0,data:[]}`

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

###### 检查更新

> `/student/checkVersion`

> `POST`

> `{status:0,data:{}}`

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
        <td>否</td>
        <td></td>
    </tr>       
</table>

***

###### 用户反馈

> `/student/saveFeedback`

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
        <td>反馈信息</td>
        <td>是</td>
        <td></td>
    </tr>       
</table>

***

###### 关于

> `/student/about`

> `POST`

> `{status:0,data:{}}`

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
</table>

***

###### 我的申请

> `/student/myApplyList`

> `POST`

> `{status:0,data:[]}`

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

> `/student/loginout`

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
       
