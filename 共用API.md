###### 获取引导页列表

> `/common/getSplashList`

> `POST`

> `{
       status:0,
       data:[
           {
               id:1,
               type:'android',
               picKey:'abXdfj',
               displayOrder:1
           },
           {
               xxx
           },
           {
               xxx
           }
       ]
   }`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>clientType</td>
        <td>客户端类型</td>
        <td>否</td>
        <td>android/ios6/ios7</td>
    </tr>
</table>

***

###### 获取首页广告列表

> `type字段暂只支持web，即点击后，跳转一web页面`

> `/common/getAdvertisementList`

> `POST`

> `{status:0,data:[{id:1,type:'web', picKey:'abXdfj.png',displayOrder:1,url:'www.baidu.com'},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>regionId</td>
        <td>区域ID</td>
        <td>否</td>
        <td>选取默认广告</td>
    </tr>
</table>

***


###### 设置密码

> `/common/setPassword`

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
        <td>type</td>
        <td>注册类型</td>
        <td>是</td>
        <td>student(学生)/merchant(商家)</td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>验证码</td>
        <td>是</td>
        <td></td>
    </tr>  
    <tr>
        <td>password</td>
        <td>密码</td>
        <td>是</td>
        <td>对称加密</td>
    </tr>    
</table>

***

###### 重设密码

> `/common/resetPassword`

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
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>student(学生)/merchant(商家)</td>
    </tr>
    <tr>
        <td>newPassword</td>
        <td>新密码</td>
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

###### 验证重设密码所需的验证码

> `/common/checkResetPasswordSmsCode`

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
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>student(学生)/merchant(商家)</td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>短信验证码</td>
        <td>是</td>
        <td></td>
    </tr>
</table>

***

###### 获取注册验证码

> `/common/getRegisterSmsCode`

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
        <td>加密</td>
    </tr>
    <tr>
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>student(学生)/merchant(商家)</td>
    </tr>
</table>

***

###### 获取重设密码验证码

> `/common/getResetPswSmsCode`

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
        <td>加密</td>
    </tr>
    <tr>
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>student(学生)/merchant(商家)</td>
    </tr>
</table>

***

###### 获取兼职领域列表

> `/common/getFieldList`

> `GET`

> `{status:0,data:[{id:1,code:XS,name:销售,order:1},{xxx},{xxx}]}`

***

###### 获取区域列表

> `/common/getRegionList`

> `POST`

> `{status:0,data:[{id:1,name:'江苏',parentId:-1},{xxx},{xxx}]}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>parentId</td>
        <td>父级id</td>
        <td>是</td>
        <td>省级可传-1</td>
    </tr>
</table>

***

###### 上传文件

> `返回图片的key，后续可通过/common/getFile/{key} 接口来获取文件`

> `/common/uploadFile`

> `POST`

> `{status:0,data:{key:'xafdsdfs'}}`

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
        <td>客户类型</td>
        <td>是</td>
        <td>student(学生)/merchant(商家)</td>
    </tr>       
    <tr>
        <td>file</td>
        <td>文件</td>
        <td>是</td>
        <td></td>
    </tr>           
</table>

***

###### 获取文件

> `根据文件key值来获取图片,该url最后部分为文件key`

> `/common/getFile/{key}`

> `GET`

> `返回文件流`

***

###### 检查更新

> `/common/checkVersion`

> `POST`

> `{status:0,data:{isNeed:'Y',type:'android',type:'url',url:'xxxx.apk'}}`

<table>
    <tr>
        <th>名称</th>
        <th>描述</th>
        <th>必填</th>
        <th>备注</th>
    </tr>
    <tr>
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/student(学生)</td>
    </tr>
    <tr>
        <td>clientType</td>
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

###### 用户反馈

> `/common/saveFeedback`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/student(学生)</td>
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

> `/common/about`

> `POST`

> `{status:0,data:{title:'关于3.1版本',content:'新版本优点'}}`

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
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/student(学生)</td>
    </tr>      
    <tr>
        <td>type</td>
        <td>客户端类型</td>
        <td>是</td>
        <td>ios6/ios7/android</td>
    </tr>       
</table>

***

###### 更新头像

> `/common/updateAvatar`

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
        <td>type</td>
        <td>客户类型</td>
        <td>是</td>
        <td>merchant(企业)/student(学生)</td>
    </tr>    
    <tr>
        <td>avatar</td>
        <td>头像图片key</td>
        <td>是</td>
        <td></td>
    </tr>       
</table>

***
