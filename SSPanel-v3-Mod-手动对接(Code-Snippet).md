# TrimePay SSPanel-v3-mod 对接教程

> Code Snippet for SSPanel V3 Mod.

## 需要修改&新增的文件

- config/routes.php
- resources/views/material/user/trimepay.tpl
- resources/views/material/user/pay_succss.tpl
- App/Utils/Pay.php



## 安装

1. 下载接口，并把其中的文件夹复制到网站根目录合并。

2. 在 config/route.php 中进行如下修改

   ```php
   // Run Slim Routes for App
   $app->run();
   ```

   请在以上代码之前加入下列代码：

   ```php
   $app->group('/user/payment', function () {
       $this->post('/purchase', 'App\Services\Payment:purchase');
       $this->get('/return', 'App\Services\Payment:returnHTML');
   })->add(new Auth());
   $app->group('/payment', function () {
       $this->post('/notify', 'App\Services\Payment:notify');
       $this->post('/status', 'App\Services\Payment:getStatus');
   });
   ```

3. 在 app/Utils/pay.php 中进行如下修改

   ```php
   public static function getHTML($user)
   {
       $driver = Config::get("payment_system");
       switch ($driver) {
       	...
       	...
       }
       return null;
   }
   ```

   a) 在文件中定位到上述代码，并在 … 处新增如下 case 语句

   ```php
   case 'trimepay':
       return Payment::purchaseHTML();
   ```

   b) 在 `namespace App\Utils` 之后加入

   `use App\Services\Payment;`

## 配置

1. 在 config/.config.php 中新增如下代码

   ```php
   #Trimepay
   $System_Config['payment_system']='trimepay';
   $System_Config['trimepay_secret']='';           //AppSecret
   $System_Config['trimepay_appid']='';            //AppID
   ```

1. 在对应字段填写您的 AppID 与 AppSecret。