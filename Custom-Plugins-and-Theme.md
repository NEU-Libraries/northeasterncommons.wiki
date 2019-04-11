Northeastern Commons is based on Humanities Commons which has a number of custom plugins built to alter the default WordPress and BuddyPress behavior. We have used the HCommons plugins wherever possible to more easily track changes between the projects. In some cases, however, we've forked the plugins to add our own customizations for Northeastern Commons. When doing so, we've maintained the HCommons name and directory structure so that upstream changes can be merged in.

## [Boss Child](https://github.com/NEU-Libraries/boss-child)
The network sites are all using the Boss Child theme. This has been forked from the HCommons repository to include style and functionality changes for Northeastern Commons.

## [Northeastern Commons](https://github.com/NEU-Libraries/northeasterncommons)
This is the base repository for handling all of the base configuration for the Northeastern Commons. This is the Roots structure and also contains the composer.json file that specifies all of the plugins and themes used in the WordPress install. This repository has been forked to update with NEU plugins and server configuration.

## [HC Member Profiles](https://github.com/NEU-Libraries/hc-member-profiles)
This plugin handles the functionality for the custom user profiles including the Academic and Personal Interests. It has been forked from the HC Member Profiles repo to customize the field output for the NEU member profiles and add Personal Interests.

## [HC Custom](https://github.com/NEU-Libraries/hc-custom)
HC Custom handles a variety of different customizations for NEU plugins. It has been forked to add support for member type management in the admin, user registration whitelist, social login customizations, ElasticSearch customizations, and more.

## [Humanities Commons](https://github.com/NEU-Libraries/humanities-commons)
Humanities Commons contains the majority of the customizations used for controlling BuddyPress output and managing Shibboleth SSO. It has been forked to allow for customizations to Shibboleth and network structure.

## [ElasticPress BuddyPress](https://github.com/NEU-Libraries/elasticpress-buddypress)
ElasticPress BuddyPress is an add-on for the ElasticPress plugin. It has been forked to fix a bug that prevented data from being sent properly to the ElasticSearch server.