# Symfony.

###### [SYMFONY CLI]

Downloading and installing symfony cli:

    wget https://get.symfony.com/cli/installer -O - | bash

Globally:

    sudo mv /home/$USER/.symfony/bin/symfony /usr/local/bin/symfony


### BUILD

**Standart build command:**

    symfony new <PROJECT_NAME> --full
    symfony new <PROJECT_NAME> --version=4.4

**Without Symfony CLI, using composer:**

    composer create-project symfony/website-skeleton <PROJECT_NAME>
    composer create-project symfony/website-skeleton:"^4.4" <PROJECT_NAME>

**Starting local (symfony cli) server: **`symfony server:start`

## BEGINNING

### DIGGING DEEPER

**Inside container:**

composer require logger
composer require twig
composer require annotations
composer require symfony/orm-pack
composer require --dev symfony/maker-bundle

    php bin/console doctrine:database:create
    php bin/console doctrine:database:create
    php bin/console fos:user:create dev dev.it@mail.org devdev --super-admin

    php bin/console about

Outside container:    

    docker exec -t php-fpm bash -c 'php bin/console fos:user:create dev dev.it@mail.org devdev --super-admin'

Show report: `symfony check:security` [Symfony Security Check Report]



-----------------------------------------------------------------------------------------------------------------------
    
symfony new <PROJECT_NAME> --demo

-----------------------------------------------------------------------------------------------------------------------
			
			----------------------------------------------------
			php bin/console doctrine:migrations:list
			php bin/console doctrine:migrations:diff
			php bin/console doctrine:migrations:migrate
			----------------------------------------------------
			php bin/console make:entity --regenerate --overwrite
			If you make some changes and want to regenerate all getter/setter methods, also pass --overwrite.
			----------------------------------------------------
			php bin/console doctrine:query:sql "SELECT * FROM user"
			send manual\custom sql query 
			----------------------------------------------------
			composer require doctrine/annotations symfony/validator
			composer require symfony/webpack-encore-bundle
-----------------------------------------------------------------------------------------------------------------------



[PERMISSION]
******************************************************************
HTTPDUSER=$(ps axo user,comm | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1) && \
sudo setfacl -dR -m u:"$HTTPDUSER":rwX -m u:$(whoami):rwX var && \
sudo setfacl -R -m u:"$HTTPDUSER":rwX -m u:$(whoami):rwX var 
******************************************************************

docker exec -t php-fpm bash -c 'php bin/console fos:user:create dev development.it@mail.org devdev --super-admin'

run.sh

***

> # shellcheck disable=SC2239
> #!bin/bash
> # (run.sh file) Symfony 4.4 LTS file permissions

> HTTP_USER=$(ps axo user,comm | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1)
> echo 'Fill your currently system users password'
> sudo -S setfacl -dR -m u:"$HTTP_USER":rwX -m u:"$(whoami)":rwX var
> sudo -S setfacl -R -m u:"$HTTP_USER":rwX -m u:"$(whoami)":rwX var

***


 