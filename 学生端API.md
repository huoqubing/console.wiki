###### 注册
> `/student/register`

> `POST`

> `{status:0,msg:注册成功}`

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

> `{status:0,msg:更新成功}`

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
