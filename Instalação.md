O módulo possuí dependência de outro pacote por isso a instalação não deve ser feita manualmente.

Na raiz do site execute:
``` sh
composer require o2ti/social-login
```

Após a instalação habilite o módulo

``` sh
php bin/magento module:enable O2TI_SocialLogin
bin/magento setup:upgrade --keep-generated 
```