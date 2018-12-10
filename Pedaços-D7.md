### Core
Mòdul             | Codi     | Autor        | Descripció
----------------- | -------- | ------------ | --------------------------------------------------------------
Text | XN-TXT001 | @fcasanellas | Comptabilitza la llargada dels camps de text sense etiquetes HTML
Text | XN-TXT002 | @fcasanellas | Limitació de caràcters no afecta a Entitats Administradores
Node | XN-ND001 | @fcasanellas | Permet definir el tipus de camp en els filtres
Node | XN-ND002 | @fcasanellas | Oculta el filtratge per idioma ja que de moment només s'utilitza el català (TMP)
Node | XN-ND003 | @fcasanellas | Permet exportar a CSV els continguts filtrats
Node | XN-ND004 | @fcasanellas | Ordena per creació enlloc de per actualització
Node | XN-ND005 | @fcasanellas | Mostra la data de creació enlloc de la d'actualització
Node | XN-ND006 | @fcasanellas | Node_access breaks any query that has node table appearing twice with a left join
Node | XN-ND007 | @fcasanellas | Recupera codi per a afegir filters a la filtra de contingut via hook_node_admin_filter_query_alter 
Comment | XN-CM001 | @fcasanellas | No retorna cap cadena quan no hi ha comentaris

### Terceres parts
Mòdul             | Codi     | Autor        | Descripció
----------------- | -------- | ------------ | --------------------------------------------------------------
Megamenu | XN-MM001 | @fcasanellas | Modifica posició dels menús
Simplenews | XN-SN001 | @fcasanellas | Personalització dels missatges de confirmació
Simplenews | XN-SN002 | @fcasanellas | Trigger d'enviament
Simplenews | XN-SN003 | @fcasanellas | Elimina el pas previ a la pagina de confirmació
Simplenews | XN-SN005 | @fcasanellas | Permet reenviar un butlletí de prova
Simplenews | XN-SN009 | @fcasanellas | Permet que simplenews_subscribe_user retorni $subscription
Simplenews | XN-SN010 | @fcasanellas | Mostra el valor de sent_subscriber_count a admin/content/simplenews
Simplenews | XN-SN011 | @fcasanellas | Mail UNIQUE a la taula simplenews_mail_spool
Webform Simplenews | XN-WSN001 | @fcasanellas | Actualitza el mòdul a les funcionalitats de D7
Simplenews Statistics | XN-SNS001 | @fcasanellas | Diverses correccions
Simplenews Statistics | XN-SNS002 | @fcasanellas | Afegeix "Total clicks" a les vistes
Google Analytics Counter | XN-GAC001 | @fcasanellas | Afegeix un recompte de visites "recents"
Computed Field | XN-CF001 | @fcasanellas | Evita l'error quan no s'ha definit un tipus de display
Mime Mail Compress | XN-MM001 | @fcasanellas | Evita que s'eliminin els elements amb display:none
Media Browser Plus | XN-MBP001 | @fcasanellas | Elimina la selecció de directori en el primer pas
### Pedaços externs
* [proposal: hook_node_filters](https://www.drupal.org/node/241964)
* [node_access breaks any query that has node table appearing twice with a left join](https://www.drupal.org/node/1349080)
* [array_flip() [function.array-flip] issue in DrupalDefaultEntityController](https://www.drupal.org/files/entity-array_flip_warning-1102570-95.patch)
* [Xml stops working Uncaught exception 'XMLSitemapGenerationException' error](https://www.drupal.org/files/xmlsitemap-1435264-7.x-remove-getstatus_0.patch)
* [Remove JS helper functions](https://www.drupal.org/files/issues/Issue_2454933.patch)
* [Field Group Table - tableDrag - drag n drop rows](https://www.drupal.org/files/issues/field_group_multiple-tabledrag-1608208-6.patch)
* [Media Browser Plus - Clicking media root folder keeps loading ajax](https://www.drupal.org/files/issues/media_browser_plus-2860418.patch)

