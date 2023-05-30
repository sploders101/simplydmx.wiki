Welcome to the simplydmx wiki!

This is where I will keep notes on architecture & design of the application.

Currently implementing: [Show Controls](https://github.com/sploders101/simplydmx/wiki/Show-Controls)

SimplyDMX currently has support for the following:

* Universes
    * Create
    * Edit
    * Delete
    * Drivers
        * Dummy (null output with inspection via API)
        * sACN/E.131 Multicast
        * Enttex OpenDMX (single interface only w/ auto-discovery)
* Fixtures
    * Create
    * Edit
    * Delete
* Submasters
    * Create
    * Edit
        * Rename
        * Fixture data via visualizer
            * Faders
            * Color pickers
            * Not yet implemented
                * Position
                * Option selectors (ex: gobos & color wheels)
                * Manual data entry
                * Unsetting/removing values
    * Delete