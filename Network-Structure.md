Northeastern Commons is built using a WordPress Multi-Network setup. However, BuddyPress is not being run in Multi-Network mode. This is to allow all activity to flow into one BuddyPress instance so that data can be pulled seamlessly on the base site from all networks. Filters are used to control the BuddyPress content showed depending on the context. You can find these filters [here](https://github.com/NEU-Libraries/humanities-commons/blob/master/humanities-commons.php#L97).

Here is the current network structure for Northeastern Commons (you can find these networks on the [Networks panel](https://northeasterncommons.org/wp/wp-admin/network/admin.php?page=networks) in the WordPress admin):

* [Commons](https://northeasterncommons.org) - Main Site
* [PHD Network](https://phdnetwork.northeasterncommons.org)
* [GSE](https://gse.northeasterncommons.org)
* [NExT](https://next.northeasterncommons.org)
* [GradStudentNetwork](https://gradstudentnetwork.northeasterncommons.org)
* [BARI](https://bari.northeasterncommons.org)

Each of these networks may have multiple group blogs attached to them. These can be found under _Sites_ in the network panel.

### Cookies
Cookies must support subdomains in order to maintain authentication across the different networks. 