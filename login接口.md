1. 登录接口：/api/user/login
2. 请求方式：post
3. 请求参数示例：

    {

        username: 123456789,

        password: 123456789   

     }
4. 返回示例：

   登录成功：

          {

              status: 1,
              
              account: '张三',

              message: '登录成功！'
          }

    登录失败：

          {

               status: 0,

               message: '登录失败！'(对应登录失败信息)

          }




