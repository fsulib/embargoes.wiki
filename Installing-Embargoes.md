# Installing with Git
To quickly install the Embargoes module, go to `web/modules/contrib/` directory of your Drupal 8.x instance and git clone the Embargoes GitHub repository with `git clone https://github.com/fsulib/embargoes`.

# Installing with Composer
Installing Embargoes via Composer is a bit tricky since Embargoes is not on [Packagist](https://packagist.org/)... [yet](https://github.com/bryjbrown/embargoes/issues/8). If you would like to include Embargoes in your site's `composer.json` file, add the following:

Under the `repositories` section, add:
```
        {
            "name": "fsulib/embargoes",
            "type": "vcs",
            "url": "git@github.com:fsulib/embargoes.git"
        }
```

and under the `require` section, add:
```
       "fsulib/embargoes": "dev-master"
```

This will ensure that Composer not only knows to install Embargoes, but where to find it the next time you run `composer install`. Please note that `composer install` will default to using your `composer.lock` file if it is present, to avoid this delete the `composer.lock` file and run `composer install` again. This will target `composer.json` instead, and add any new packages that were not already present. It will also generate a new `composer.lock` file that stores the commit hash of the latest commit to Embargoes from whenever you ran `composer install`, so also note that it will continue to install that version of Embargoes until you run `composer update`.

# Enabling Embargoes
Once Embargoes has been downloaded, it can be enabled just like any other Drupal module by going to `/admin/modules`, checking the box next to Embargoes, and clicking "Install".

On installation, Embargoes will create two new configuration entities, "Embargoes" and "IP Range", as well as a new table in the database called `embargoes_log` which is used for keeping track of embargo events. These entities (and all of their instantiations) along with the database table will be deleted when uninstalling Embargoes.
 