# AMS dispatcher configuration

This module packages the dispatcher configuration that Flow Manager deploys to AMS
(Adobe Managed Services) dispatchers. The ZIP is built from `src/` as-is.

`../dispatcher` contains the AEM as a Cloud Service layout. It is kept for upstream
sync only and is not part of the reactor: it has no `conf/httpd.conf`,
`conf.modules.d` or AMS variables, so deploying it to an AMS dispatcher fails with
`Config variables are not defined: DOCROOT` and `No MPM loaded`.

The layout in `src/` matches the AMS baseline running on the target dispatchers
(see `conf.d/variables/ams_default.vars` for the Apache variables such as
`DOCROOT`). WKND-specific configuration lives in:

- `conf.d/available_vhosts/wknd.vhost` (enabled via `conf.d/enabled_vhosts/wknd.vhost`)
- `conf.dispatcher.d/available_farms/wknd.farm` (enabled via `conf.dispatcher.d/enabled_farms/wknd.farm`)
- `conf.d/rewrites/rewrite.rules`, `conf.d/variables/custom.vars`, `conf.d/variables/global.vars`
- `conf.dispatcher.d/{cache,clientheaders,filters,virtualhosts}/*.any` (non-`ams_*` files)

## Immutable files

The files below are immutable on AMS dispatchers. Deployments skip them, and the
Maven enforcer rejects local changes. Copy a file under a new name to customize it.

```
conf.d/000_init_ootb_vars.conf
conf.d/001_init_ams_vars.conf
conf.d/available_vhosts/000_unhealthy_author.vhost
conf.d/available_vhosts/000_unhealthy_publish.vhost
conf.d/available_vhosts/aem_author.vhost
conf.d/available_vhosts/aem_flush.vhost
conf.d/available_vhosts/aem_flush_author.vhost
conf.d/available_vhosts/aem_health.vhost
conf.d/available_vhosts/aem_publish.vhost
conf.d/available_vhosts/ams_lc.vhost
conf.d/dispatcher_vhost.conf
conf.d/logformat.conf
conf.d/mimetypes3d.conf
conf.d/mod_security.conf
conf.d/remoteip.conf
conf.d/rewrites/base_rewrite.rules
conf.d/rewrites/xforwarded_forcessl_rewrite.rules
conf.d/security.conf
conf.d/variables/ootb.vars
conf.d/whitelists/000_base_whitelist.rules
conf.d/whitelists/997_adobe_whitelist.rules
conf.d/whitelists/998_new_relic_whitelist.rules
conf.d/whitelists/999_cm_whitelist.rules
conf.dispatcher.d/available_farms/000_ams_catchall_farm.any
conf.dispatcher.d/available_farms/001_ams_author_flush_farm.any
conf.dispatcher.d/available_farms/001_ams_publish_flush_farm.any
conf.dispatcher.d/available_farms/002_ams_author_farm.any
conf.dispatcher.d/available_farms/002_ams_lc_farm.any
conf.dispatcher.d/available_farms/002_ams_publish_farm.any
conf.dispatcher.d/cache/ams_author_cache.any
conf.dispatcher.d/cache/ams_author_invalidate_allowed.any
conf.dispatcher.d/cache/ams_publish_cache.any
conf.dispatcher.d/cache/ams_publish_invalidate_allowed.any
conf.dispatcher.d/clientheaders/ams_author_clientheaders.any
conf.dispatcher.d/clientheaders/ams_common_clientheaders.any
conf.dispatcher.d/clientheaders/ams_lc_clientheaders.any
conf.dispatcher.d/clientheaders/ams_publish_clientheaders.any
conf.dispatcher.d/dispatcher.any
conf.dispatcher.d/filters/ams_author_filters.any
conf.dispatcher.d/filters/ams_lc_filters.any
conf.dispatcher.d/filters/ams_publish_filters.any
conf.dispatcher.d/renders/ams_author_renders.any
conf.dispatcher.d/renders/ams_lc_renders.any
conf.dispatcher.d/renders/ams_publish_renders.any
conf.dispatcher.d/vhosts/ams_author_vhosts.any
conf.dispatcher.d/vhosts/ams_lc_vhosts.any
conf.dispatcher.d/vhosts/ams_publish_vhosts.any
conf.modules.d/02-dispatcher.conf
conf.modules.d/10-mod_security.conf
conf/httpd.conf
```

## Enabled vhosts and farms

```
conf.d/enabled_vhosts/aem_author.vhost -> ../available_vhosts/aem_author.vhost
conf.d/enabled_vhosts/aem_flush.vhost -> ../available_vhosts/aem_flush.vhost
conf.d/enabled_vhosts/aem_flush_author.vhost -> ../available_vhosts/aem_flush_author.vhost
conf.d/enabled_vhosts/aem_publish.vhost -> ../available_vhosts/aem_publish.vhost
conf.d/enabled_vhosts/wknd.vhost -> ../available_vhosts/wknd.vhost
conf.dispatcher.d/enabled_farms/000_ams_catchall_farm.any -> ../available_farms/000_ams_catchall_farm.any
conf.dispatcher.d/enabled_farms/001_ams_author_flush_farm.any -> ../available_farms/001_ams_author_flush_farm.any
conf.dispatcher.d/enabled_farms/001_ams_publish_flush_farm.any -> ../available_farms/001_ams_publish_flush_farm.any
conf.dispatcher.d/enabled_farms/002_ams_author_farm.any -> ../available_farms/002_ams_author_farm.any
conf.dispatcher.d/enabled_farms/002_ams_publish_farm.any -> ../available_farms/002_ams_publish_farm.any
conf.dispatcher.d/enabled_farms/wknd.farm -> ../available_farms/wknd.farm
```
