##### Table of Contents
1. [Home](Home)
2. [Installation](Installation)
3. [Configuration](Configuration)
4. [Resources](Resources)
5. [Public Assets](Public-Assets)
6. [Provided Middleware](Provided-Middleware)
7. [Module Composer Support](Composer)
8. [Facade Reference](Facade-Reference)
9. [Artisan Commands](Artisan-Commands)
10. [Release Notes](Release-Notes)

---

##### Facade Reference
- [`all`](Facade-Reference#moduleall)
- [`slugs`](Facade-Reference#moduleslugs)
- [`where`](Facade-Reference#modulewherekey-value)
- [`sortBy`](Facade-Reference#modulesortbykey)
- [`sortByDesc`](Facade-Reference#modulesortbydesckey)
- [`exists`](Facade-Reference#moduleexistsslug)
- [`count`](Facade-Reference#modulecount)
- [`getManifest`](Facade-Reference#modulegetmanifestslug)
- [`get`](Facade-Reference#modulegetproperty-default)
- [`set`](Facade-Reference#modulesetproperty-value)
- [`enabled`](Facade-Reference#moduleenabled)
- [`disabled`](Facade-Reference#moduledisabled)
- [`isEnabled`](Facade-Reference#moduleisenabledslug)
- [`isDisabled`](Facade-Reference#moduleisdisabledslug)
- [`enable`](Facade-Reference#moduleenableslug)
- [`disable`](Facade-Reference#moduledisableslug)

---

##### Artisan Commands

###### Generators
- [`make:module`](Artisan-Commands#makemodule-slug)
- [`make:module:controller`](Artisan-Commands#makemodulecontroller-slug-name)
- [`make:module:migration`](Artisan-Commands#makemodulemigration-slug-table)
- [`make:module:request`](Artisan-Commands#makemodulerequest-slug-name)

###### Module Specific
- [`module:disable`](Artisan-Commands#moduledisable-module)
- [`module:enable`](Artisan-Commands#moduleenable-module)
- [`module:list`](Artisan-Commands#modulelist)
- [`module:migrate`](Artisan-Commands#modulemigrate-module)
- [`module:migrate:refresh`](Artisan-Commands#modulemigraterefresh-module)
- [`module:migrate:reset`](Artisan-Commands#modulemigratereset-module)
- [`module:migrate:rollback`](Artisan-Commands#modulemigraterollback-module)
- [`module:seed`](Artisan-Commands#moduleseed-module)