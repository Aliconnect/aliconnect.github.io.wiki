# Get started
<!-- DOCGEN START -->
Volgend artikel [Develop PHP](Develop-PHP)  
Voorgaand artikel [Develop Make installable app](Develop-Make-installable-app)  
Hoofd artikel [Develop](Develop)  
<!-- DOCGEN END -->
1. [Login on aliconnect](https://login.aliconnect.nl)
1. [Create personal domain](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/register_your_personal_domain/)
1. [Create api-key](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/get_access_without_a_user/get_api_key/)
1. Setup a NodeJS Web server

# Build control application


# Server

```php
<?php
class aim {
	public function test(){
		return "Result";
	}
}

ini_set( "soap.wsdl_cache_enabled", 0 );
ini_set( 'soap.wsdl_cache_ttl', 0 );
$server = new SoapServer(NULL, [
	'uri' => 'http://localhost/sample/soap/server.php'
]);
$server->setClass(aim);
$server->handle();
die();
```

# Client

```php
<?php
$aim = new SoapClient(null,$options = [
	'location' 	=> 'http://localhost/sample/soap/server.php', // url of the soap server
	'uri' 		=> 'http://localhost/sample/soap/client.php', // url of the soap client
	//'uri' => ($_SERVER[HTTPS]==off ? "http" : "https")."://".$_SERVER[SERVER_NAME].$_SERVER[URL], // url of the client || current file "http://localhost/sample/connect/php/"
	// 'login' => 'test',//self::$config[client_id], // user name or client_id
	// 'password' => $_COOKIE["access_token"], // user password or access_token
]);
//die(json_encode($options));
$result = $aim->test();
die($result);
//var_dump($aim);

```
