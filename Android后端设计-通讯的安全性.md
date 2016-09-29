在app后天是设计中,一个很重要的因素是考虑通讯的安全性。
我们需要考虑的要点有：
1.在app和后台中,都不能保存任何用户密码的明文？
2.在app和后台的通讯的过程中,怎么保证用户信息的安全性？
在app中,根据安全考虑,用户的操作分为两类：
1、用户登录注册操作（用户登录操作中,是会出现用户和密码,所以在这个过程中,必须要使用https通讯,保证通讯的安全性。）

2、用户的其他操作（采用公钥和私钥保证安全,其中用户的id是公钥,通过一定的算法对用户的id进行加密得到一个加密字串是私钥
当用户登录或者注册后,通过https把公钥加私钥返回给app客户端）

function generateVerfyCode($apiUrl,$param,$token){
   $param_data="";
   $param_data.=$apiUrl;
   ksort($param);
   foreach($param as $key=>$value){
      $param_data=$params_data.$key.$value;
}
这个方法有个缺点，当别人截获了这个url时可以重复使用，所以有个改进方法是在传递的参数中增加时间戳，当发现这个时间戳离现在的时间已经很久了，就判断这个url已经失效了。但用时间戳怎么保证app的时间和服务器的时间同步？可以在app每次启动和注册登录时和服务器同步时间，然后在app内建一个时钟，时间戳在这个app的内部时钟获取，防止用户修改了手机的时间。
   $param_data=$param_data.$token;
   return  sha1($param_data);
}
echo generateVerfyCode("http://www.test.com/api/home/feed/",array("id"=>1,"page"=>20,"count"=>1),"23423242342432");  
//result 95aa9066d5801815a57bbe537280406b5516cb2a  
