# 1. Special configs

# 2. Speed up tips

# 3. Cache Management

# 4. How to close your site

* in var/config/engine.php

`'site_close'    => 0` # set to 1 to close access to the site

* in lib/Pi/Application/Boostrap/Resource/Permission.php

`'check_close' => false` #deactive the site close for admins, set to 1 for close to all users