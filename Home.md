# Some nstructions to install

* versions
  * php8.1
  * npm 14
* npm install node-sass@latest
* Download prestashop dev release 8.0.3
* unpacking
* launch into root make
* install prestashop
* create folder src/ShoppyGo
* Bundle download https://github.com/ShoppyGo/MarkerplaceBundle.git
* unpack to src/ShoppyGo
* download of https://github.com/ShoppyGo/PrestaShop.git
* unpack in the root of prestashop
* run composer dump-autoload -o --no-dev in root
* module download https://github.com/ShoppyGo/shoppygomarketplacedashboard.git
* unpack to modules/
* in modules/shoppygomarketplacedashboard run composer install --no-dev -o
* Downloading https://github.com/ShoppyGo/shoppygomarketplaceproduct-.git
* unpack to modules/
* in modules/shoppygomarketplaceshipping run composer install --no-dev -o
* downloading https://github.com/ShoppyGo/shoppygomarketplaceshipping.git
* unpack to modules/
* in modules/shoppygomarketplaceproduct run composer install --no-dev -o
* download latest release of ps_distributionapiclient from https://github.com/PrestaShop/ps_distributionapiclient/releases; unpack to modules/ overwriting; run nle module composer install --no-dev -o
* ShoppyGo installation:
* bin/console shoppygo:setup:database --create
* bin/console shoppygo:setup:marketplace --menu
* bin/console pre:mod install shoppygomarketplacedashboard
* bin/console pre:mod install shoppygomarketplaceshipping
* bin/console pre:mod install shoppygomarketplaceproduct
* clear physical cache rm -r var/cache/*