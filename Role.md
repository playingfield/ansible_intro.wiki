**Roles** contain Tasks modelling desired states
* Tasks call idempotent Modules with Parameters
* Everything is sequentially ordered!
* Handlers can be notified by tasks & will run at the end, once
* A Role can be developed, tested & versioned independently