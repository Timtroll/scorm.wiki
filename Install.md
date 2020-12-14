## Инсталляция базы данных

##### Обновление конфигурации базы данных

Скрипт должен вызываться из корневой директории командой:  `./script/install.pl` 

##### Опции при вызове:

`--path='./temp_freee.pl'` - обязательная опция, полный путь к пакету с настройками. Файл типа pl, внутри лежит переменная $config_update ( пример содержимого пакета см. ниже )

`--rebuild=1/0` - обязательная опция, при значении 1, база данных будет создана заново, при 0 обновится только конфигурация

`--mode=test` - если эта опция прописана, также будет обновлена конфигурация бд scorm_test, при включённой опции rebuild эта база будет создаваться

`--start=test` - если эта опция прописана, по окончании работы скрипта демон mojo будет запущен на тестовой базе данных ( по умолчанию он запускается на основной )

##### Пример вызова:

```perl ./script/install.pl --rebuild=1 --path=/home/simon/Documents/Other/temp_freee.pl --mode=test --start=test```

##### Пример содержимого пакета с настройками:

```
package temp_freee;
$config_update = {
    'login'                 => 'login',
    'password'              => 'password',
    'expires'               => '6000',
    'pg_main_username'      => 'login',
    'pg_main_password'      => 'password',
    'pg_main_options'       => { 
        'pg_enable_utf8' => 1, 
        'pg_auto_escape' => 1, 
        'AutoCommit' => 1, 
        'PrintError' => 1, 
        'RaiseError' => 1, 
        'pg_server_prepare' => 0 
    },      
    'pg_main_test_username'      => 'login',
    'pg_main_test_password'      => 'password',
    'pg_main_test_options'       =>  { 
        'pg_enable_utf8' => 1, 
        'pg_auto_escape' => 1, 
        'AutoCommit' => 1, 
        'PrintError' => 1, 
        'RaiseError' => 1, 
        'pg_server_prepare' => 0 
    },             
    'export_settings_path'  => '/home/simon/Documents/Git/Scorm/scorm/settings',
    'debug'                 => 1,
    'test'                  => 0
};
return 1;
```