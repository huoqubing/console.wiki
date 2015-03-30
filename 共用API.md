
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
        <td>学生/商家</td>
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
        <td>学生/商家</td>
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
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>学生/商家</td>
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
        <td></td>
    </tr>
    <tr>
        <td>type</td>
        <td>类型</td>
        <td>是</td>
        <td>学生/商家</td>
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
        <td>父级id<td>
        <td>是</td>
        <td>省级可传-1</td>
    </tr>
</table>

***
