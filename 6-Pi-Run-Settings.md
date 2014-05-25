# 1. Special configs

# 2. Speed up tips

# 3. Cache Management

# 4. How to close your site

* in var/config/engine.php

`'site_close'    => 0`
setting to 1 the site_close value closes completely the access the site, even the admin side

* in lib/Pi/Application/Boostrap/Resource/Permission.php

`'check_close' => false` #deactive the site close for admins 