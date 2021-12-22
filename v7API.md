

## Admin API na /api/admin/v7.0

### Procesy

* GET /api/admin/v7.0/processes/owners
  * vrati vsechny uživatele, kteri spustili nejaky proces (davku)
  * urceno k naslednemu filtrovani davek
* GET /api/admin/v1.0/processes/by_process_id/{process_id}
  * vrati proces vcetne informaci o davce
* GET /api/admin/v6.0/processes/batches
  * vrati davky procesu
  * mozno filtrovat podle vlastnika, timestampu (od-do), stavu davky
* GET /api/admin/v6.0/processes/by_process_uuid/{process_uuid}/logs/out
  * vrátí celý standardní log procesu
* GET /api/admin/v6.0/processes/by_process_uuid/{process_uuid}/logs/err
  * vrátí celý chybový log procesu
* GET /api/admin/v6.0/processes/by_process_uuid/{process_uuid}/logs/out/lines
  * vrátí vybrané řádky standardního logu procesu v JSON
  * ?offset=0&limit=100
* GET /api/admin/v6.0/processes/by_process_uuid/{process_uuid}/logs/err/lines
  * vrátí vybrané řádky chybového logu procesu v JSON
  * ?offset=0&limit=100
* POST /api/admin/v1.0/processes
  * v tele json definujici proces (id, parametry)
  * nepovinny query parametr batch_token
    * pokud pritomen, novy proces se priradi do davky definovane batch_token
* DELETE /api/admin/v1.0/processes/batches/by_first_process_id/{process_id}
  * smaže nejen proces, ale celou dávku, která ho obsahuje
