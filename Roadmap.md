Maio Roadmap
============

Roadmap for v0.0.2
------------------

* ~Bump version~
* Upgrade project for `Python>=3.6.0` and `Django>=1.11.0` running latest `uwsgi`
* Rework config
* Write developer docs
* Integrate pylint; write docs
* Integrate with CI server; write docs
* Develop unit tests; write docs
* Modularize `maio_core`; write docs
* Scrap the UI, figure out if continue to use Bootstrap as the UI, or to use jQueryUI.
  * Develop/Pick theme
* Integrate Sass and manipulate theme
* Given new UI elements, begin design of new interface, don't change views

Roadmap for _future_
--------------------

* Rework `maio_core`
  * Design architecture of Maio
    * `manage.py` command line interfaces
    * `cron` interfaces
    * Support for dynamic, cached, configuration
      * Bare minimum system settings in `settings.py`
      * Rest of the config to be stored in DB and integrated with a dynamic caching mechanism
        * Cache maintenance should be able to be remotely called
      * System configuration available in admin
      * Maio configuration available in admin
      * Group configuration available in admin
      * User configuration available in admin
    * Support for dynamic, cached, localstorage
      * Design file metadata format
    * Design, and packageize, models and rework database
    * Design `Volume Groups` and `Volumes`; create configuration
      * A Volume Group hosts configuration and permission settings for one or more Volumes
      * A Volume is the storage medium to store ingested files
        * Most likely just a the raw filesystem, so nginx can access it quickly
        * Quotas
      * Support for replication
      * Support for load balancing
    * Maintenance subsystem
      * `cron` tasks for maintenance of
        * Database tasks
        * Volume group and volume tasks
        * Log files
        * Run reports
    * Reporting subsystem
      * System, group, user, and file statistical reports
    * Command line support through `manage.py` of
      * Volume Group, Volume, System, Group, User, and Files management
    * Rest API?
    * Python API?
    * App, Module, and Plugin architecture
      * Apps extend and manipulate Maio on the _backend_, Django App style
        * They are just Django Apps
        * Manipulate the database
        * Hook into middleware
        * Hook into the command line
        * Hook into cache
        * Hook into cron
        * Hook into logger
        * Hook into URLs
        * Hook into views
        * Hook into templates, template tags and filters
        * Hook into static media (css, js, etc)
        * `maio_core` app
          * Core modules, views, urls
          * Images app
            * Refactor `getimages.py` script into Images app
          * Tags app
          * Playlists app
          * Feed app
      * Modules manipulate and extend Maio on the front end, or UI, JavaScript and jQuery style
        * Static media (css, js)
        * `maio_core` module
          * Theme
          * UI Widgets
          * JS objects and Callbacks
          * Sass source, CSS compiled
      * Plugins are how non-`maio_core` Apps and Modules get turned on and off
        * Standard plugin interface for Maio Apps
        * Standard plugin interface for Maio Modules