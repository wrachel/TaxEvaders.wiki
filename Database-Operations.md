The NSA™®© uses a proprietary, cutting edge, extremely fancy, blazing fast, and hypersecure database access system. Three different databases are used to provide a seamless user experience: `info.db`, `passwords.db`, and `userinfo.db`.

`info.db` stores raw service and password data, which is used for...something. I'm pretty sure it's meant for backup data storage, but it's not actually used right now because of how Reliable and Amazing our service is.

`userinfo.db` stores critical backend user information, such as id-username associations. This is rarely used individually, but instead provides critical mapping capabilities in what has been called "one-to-one operations" and also "really stupid".

`passwords.db` stores id-associated service and password data. This master database stores the information for all users, and each individual user's information is retrieved at runtime.