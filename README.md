Hacks : un Firefox plus rapide et respectueux de la vie privée
================================================

De nombreux utilisateurs se plaignent de la lenteur relative de Firefox par rapport à d’autres navigateurs, notamment vis à vis de Google Chrome. Concernant les extensions, elles peuvent vous pénaliser. Elles peuvent aussi décharger les pages visitées en les vidant de publicités à l’image de l’extension uBlock Origin. Sachez qu’il existe de très nombreux hacks pour accélérer Firefox et le rendre plus respectueux de votre vie privée.

A partir de la barre de navigation, tapez about:config pour accéder à la configuration de Firefox. Toutes les modifications apportées seront stockées dans le fichier prefs.js de votre profil Firefox.

* * *

Choisir le nombre de processus
------------------------------

Ajustez manuellement le nombre de process au nombre de coeurs logiques:

dom.ipc.processCount > 16
browser.preferences.defaultPerformanceSettings.enabled > false

Activer Webrender
-----------------

Webrender est un moteur de rendu écrit en Rust. Il permet d’améliorer les performances d’affichage de vos pages.

gfx.webrender.all > true
gfx.webrender.software > true

Privilégier l'usage de la mémoire
---------------------------------

A la condition de disposer de beaucoup de mémoire… Et pensez à aller contrôler la consommation de RAM en tapant dans la barre d’adresses de Firefox about:memory > Show memory reports > Measure.

browser.cache.memory.max_entry_size > -1
browser.privatebrowsing.forceMediaMemoryCache > true
media.memory_cache_max_size > -1
browser.cache.disk.enable > false

La gestion du cache disque
--------------------------

Je vous ai détaillé une procédure pour créer une Ram Drive sous Windows. Il s’agit d’utiliser une partie de votre mémoire vive pour la mise en cache des pages.

browser.cache.check_doc_frequency -> 2 (Recharge à partir du cache : à manier avec précaution)
browser.cache.disk.capacity -> 1024000 (256000 par défaut)
browser.cache.disk.max_entry_size -> -1
C’est le mécanisme de rechargement à partir du cache qui donne l’illusion aux utilisateurs que Google Chrome est plus rapide que Firefox.

Ne pas sauvegarder les informations de session
----------------------------------------------

Firefox procède à la sauvegarde régulière des informations de session.

browser.sessionstore.interval > 3600000

La vitesse d'affichage
----------------------

J’avais essayé de bricoler les réglages relatifs à l’accélération vidéo. Vous pouvez rencontrer de l’instabilité suite au changement de ces paramètres !

layers.acceleration.force-enabled ->true
gfx.canvas.accelerated.force-enabled > true
nglayout.initialpaint.delay > 0
nglayout.initialpaint.delay_in_oopif > 0
media.hardware-video-decoding.enabled > true

Désaciver WebGL
---------------

Si vous n’avez pas besoin de la 3D…

webgl.force-enabled > false
webgl.msaa-force > false

Déchargement automatique des onglets inactifs
---------------------------------------------

La multiplication d’onglets engendre l’exécution en arrière-plan de nombreux scripts.

browser.tabs.unloadOnLowMemory > true
browser.low_commit_space_threshold_percent > 100
browser.tabs.min_inactive_duration_before_unload > 3600000

Optimiser la gestion du DNS
---------------------------

Firefox gère de manière autonome la mise en cache des requêtes DNS. J’avais estimé, sur une journée, à 2000 le nombre de requêtes DNS effectués par mon navigateur. Je fixe en général la durée d’expiration de mes entrées à 4 heures environ, soit 14400 secondes.

network.dnsCacheEntries -> 2000 (800 par défaut)
network.dnsCacheExpiration -> 14400 (60 par défaut)
network.dnsCacheExpirationGracePeriod -> 14400 (60 par défaut)

Une meilleure gestion des referers
----------------------------------


La modification des valeurs de ces trois directives a pour objet de restreindre les informations envoyées au site visité.

network.http.referer.XOriginPolicy -> 2 
network.http.referer.XOriginTrimmingPolicy -> 2

Isolation
---------

permissions.isolateBy.userContext > true
privacy.antitracking.isolateContentScriptResources > true
privacy.firstparty.isolate > true
privacy.firstparty.isolate.block_post_message > true
privacy.firstparty.isolate.use_site > true

Réduire les échanges avec Pocket
--------------------------------

browser.newtabpage.activity-stream.discoverystream.saveToPocketCard.enabled > false
browser.newtabpage.activity-stream.discoverystream.sendToPocket.enabled > false
browser.newtabpage.activity-stream.section.highlights.includePocket > false 
extensions.pocket.bffRecentSaves > false
extensions.pocket.showHome > false
services.sync.prefs.sync.browser.newtabpage.activity-stream.section.highlights.includePocket > false
En plus de l’extension I still don’t care about cookies, Cookie Autodelete, je vous recommande ces quelques réglages !

network.cookie.noPersistentStorage > true

Préférer IPv6
-------------

Le protocole IPv6 dispose de caractéristiques qui le rend plus véloce en matière de navigation Internet.

network.dns.preferIPv6 > True


Minimiser le tracking
---------------------

Même si les éditeurs se foutent de la directive Do not Track envoyée par le navigateur, Firefox a D’autres cordes à son arc.

privacy.antitracking.isolateContentScriptResources > true
privacy.antitracking.testing > true
privacy.bounceTrackingProtection.enableTestMode > true
privacy.bounceTrackingProtection.hasMigratedUserActivationData > true
privacy.trackingprotection.enabled > true
privacy.trackingprotection.socialtracking.enabled > true


Prefetch et prédiction
----------------------

Censé accélérer votre navigation, le mécanisme de prédiction et d’anticipation de résolution DNS appelé DNS prefetch permet de fournir de précieuses informations au gestionnaire de votre serveur DNS. Ce mécanisme est susceptible de lui envoyer des données de votre navigation, alors même que vous utilisez un bloqueur.

dom.prefetch_dns_for_anchor_http_document > false
network.dns.disablePrefetch > true
network.dns.disablePrefetchFromHTTPS > true
network.prefetch-next > false
network.predictor.enabled > false
browser.places.speculativeConnect.enabled > false
browser.urlbar.speculativeConnect.enabled > false
dom.script_loader.external_scripts.speculative_omt_parse.enabled > false
network.http.speculative-parallel-limit > 0

L'expérience utilisateur
------------------------

Firefox collecte l’expérience utilisateur. C’est mal ! ;+) Je vous conseille de désactiver l’envoi de vos données personnelles de navigation personnelles.

app.normandy.enabled > false
app.normandy.first_run > false
beacon.enabled > false

Dégoogliser Firefox
-------------------

Dans la console about:config, tapez le mot google et enlevez toutes les valeurs contenant des liens vers les services de l’éditeur du moteur de recherche affichées dans la partie droite de la console. J’avais évoqué de ce sujet dans un article au titre évocateur

Désactiver le punycode
----------------------

J’ai exprimé toute ma colère vis à vis de Mozilla qui jette les internautes dans les bras de webmasters de sites frauduleux.

network.IDN_show_punycode -> true

Désactiver la géolocalisation
-----------------------------

Cela n’empêchera pas les sites que vous vous visitez de vous géolocaliser à partir de votre adresse Ip.

geo.enabled -> false
geo.provider.ms-windows-location -> false

Désactiver la télémétrie et le reporting
----------------------------------------

Qu’elle vienne de Mozilla ou d’ailleurs, de Microsoft ou de Google, je suis totalement opposé à envoyer mes données d’utilisation de mon navigateur, des logiciels que j’utilise et de mon système d’exploitation. Il y a lieu, si vous voulez préserver votre vie privée, de désactiver l’envoi de données à partir de Firefox.

browser.contentblocking.report.lockwise.enabled > false
browser.contentblocking.report.show_mobile_app > false
dom.ipc.reportProcessHangs > false
layout.css.report_errors > false
security.csp.reporting.enabled > false
toolkit.telemetry.reportingpolicy.firstRun > false
datareporting.healthreport.uploadEnabled > false
datareporting.policy.dataSubmissionEnabled > false
datareporting.usage.uploadEnabled > false
browser.newtabpage.activity-stream.feeds.telemetry > false
browser.newtabpage.activity-stream.telemetry > false
browser.search.serpEventTelemetryCategorization.enabled > false
identity.fxaccounts.telemetry.clientAssociationPing.enabled > false
network.trr.confirmation_telemetry_enabled > false
nimbus.telemetry.targetingContextEnabled > false
toolkit.telemetry.archive.enabled > false
toolkit.telemetry.bhrPing.enabled > false
toolkit.telemetry.firstShutdownPing.enabled > false
toolkit.telemetry.newProfilePing.enabled > false
toolkit.telemetry.shutdownPingSender.enabled > false
toolkit.telemetry.unified > false
toolkit.telemetry.updatePing.enabled > false

Désactiver l'OCSP
-----------------

C’est quand j’ai vu tout un tas de requête au niveau de mon DNS allant vers ocsp.pki.goog que j’ai compris à quoi pouvait servir ce protocole OCSP sensé sécuriser votre navigation en contrôlant les certificats des sites visités. En fait, c’est avant tout, une fois encore, un n-ième outil de tracking. Il y a donc lieu de le désactiver.

privacy.partition.network_state.ocsp_cache > false
privacy.partition.network_state.ocsp_cache.pbmode > false
security.OCSP.enabled > 0
security.ssl.enable_ocsp_must_staple > false
security.ssl.enable_ocsp_stapling > false

Désactiver le safebrowsing
--------------------------

Le safebrowsing était issu d’un partenariat entre Google et Firefox. Pour Google, il s’agissait d’un merveilleux moyen de collecter des informations sur votre navigation. Même pris en charge désormais directement par Mozilla, il y a lieu de désactiver cette fonctionnalité, sans état d’âme.

browser.safebrowsing.allowOverride > false
browser.safebrowsing.blockedURIs.enabled > false
browser.safebrowsing.downloads.enabled > false
browser.safebrowsing.downloads.remote.block_dangerous > false
browser.safebrowsing.downloads.remote.block_dangerous_host > false
browser.safebrowsing.downloads.remote.block_potentially_unwanted > false
browser.safebrowsing.downloads.remote.block_uncommon > false
browser.safebrowsing.downloads.remote.enabled > false
browser.safebrowsing.malware.enabled > false
browser.safebrowsing.only_top_level > false
browser.safebrowsing.phishing.enabled > false
services.sync.prefs.sync.browser.safebrowsing.downloads.enabled > false
services.sync.prefs.sync.browser.safebrowsing.downloads.remote.block_potentially_unwanted > false
services.sync.prefs.sync.browser.safebrowsing.malware.enabled > false
services.sync.prefs.sync.browser.safebrowsing.phishing.enabled > false

Vider le cache lié au mode offline
----------------------------------

Pour la vie privée, c’est pas top de laisser des données stockées sur votre machine, alors que vous n’êtes pas connecté.

privacy.clearOnShutdown.offlineApps > true

Eviter la fermeture au dernier onglet
-------------------------------------

C’est un comportement désagréable du navigateur : il se décharge de la mémoire à la fermeture du dernier onglet. Pour corriger ça…

browser.tabs.closeWindowWithLastTab -> false

Portail captif
---------------

network.captive-portal-service.enabled > false

Désactiver WebRTC
-----------------

media.aboutwebrtc.auto_refresh.peerconnection_section > false
media.peerconnection.allow_old_setParameters > false
media.peerconnection.description.legacy.enabled > false
media.peerconnection.enabled > false
media.peerconnection.ice.obfuscate_host_addresses > false
media.peerconnection.ice.tcp > false
media.peerconnection.mtransport_process > false
media.peerconnection.scripttransform.enabled > false
media.peerconnection.turn.disable > true
media.peerconnection.use_document_iceservers> false
media.peerconnection.video.use_dd > false
media.peerconnection.video.use_rtx > false
media.peerconnection.video.vp9_enabled > false
media.aboutwebrtc.auto_refresh.user_modified_config_section > false
media.webrtc.capture.allow-directx > false
media.webrtc.codec.video.av1.enabled > false
media.webrtc.simulcast.av1.enabled > false
media.webrtc.simulcast.h264.enabled > false
media.webrtc.tls_tunnel_for_all_proxy > false
privacy.webrtc.allowSilencingNotifications > false
privacy.webrtc.showIndicatorsOnMacos14AndAbove > false

Activer query stripping
-------------------------

privacy.query_stripping.enabled > true
privacy.query_stripping.enabled.pbmode > true
privacy.query_stripping.strip_on_share.enableTestMode > true

Vie privée: en vrac
-------------------

Ces hacks sont détaillés sur la page du Wiki de Mozilla consacrée à la vie privée.

dom.battery.enabled -> false
media.navigator.enabled -> false 
media.peerconnection.enabled
browser.display.use_document_fonts -> false (Empêche de fournir la liste des fontes utilisées)
security.csp.enable -> false

La prise d'empreintes
---------------------

Vous pouvez éviter les mécanismes dits de prise d’empreintes.

privacy.fingerprintingProtection > true
privacy.resistFingerprinting > true
privacy.resistFingerprinting.block_mozAddonManager > true
privacy.resistFingerprinting.pbmode > true
privacy.resistFingerprinting.randomization.canvas.use_siphash > true
privacy.resistFingerprinting.randomization.daily_reset.enabled > true
privacy.resistFingerprinting.randomization.daily_reset.private.enabled > true

Isolation des iframes
---------------------

fission.disableSessionHistoryInParent > true
fission.enforceBlocklistedPrefsInSubprocesses > true
fission.processPrivateWindowSiteNames > true
fission.processProfileName > true
fission.processSiteNames > true

Désactiver le DoH
-----------------

network.trr.mode > 5

Désactiver les stats
--------------------

media.video.dropped_frame_stats.enabled > false
media.video_stats.enabled > false

Désactiver les fonctions expérimentales
---------------------------------------

browser.preferences.experimental > false
browser.preferences.experimental.hidden > true

Des onglets verticaux
---------------------

sidebar.verticalTabs > true

Désactiver Firefox View
------------------------

Pour accéder à votre historique de navigation, tapez dans la barre d’adresses about:firefoxview.

browser.firefox-view.virtual-list.enabled > false
services.sync.prefs.sync.browser.firefox-view.feature-tour > false
browser.sessionstore.closedTabsFromAllWindows > false
browser.sessionstore.closedTabsFromClosedWindows > false
browser.sessionstore.persist_closed_tabs_between_sessions > false
browser.sessionstore.restore_on_demand > false
browser.sessionstore.restore_tabs_lazily > false
browser.sessionstore.resume_from_crash > false


Désactiver les suggestions
--------------------------

browser.search.suggest.enabled > false
browser.urlbar.quicksuggest.rustEnabled > false
browser.urlbar.richSuggestions.featureGate > false
browser.urlbar.richSuggestions.tail > false
browser.urlbar.showSearchSuggestionsFirst > false
browser.urlbar.suggest.addons > false
browser.urlbar.suggest.calculator > false
browser.urlbar.suggest.clipboard > false
browser.urlbar.suggest.engines > false
browser.urlbar.suggest.fakespot > false
browser.urlbar.suggest.history > false
browser.urlbar.suggest.mdn > false
browser.urlbar.suggest.openpage > false
browser.urlbar.suggest.quickactions > false
browser.urlbar.suggest.quicksuggest.nonsponsored > true
browser.urlbar.suggest.quicksuggest.sponsored > true
browser.urlbar.suggest.recentsearches > false
browser.urlbar.suggest.remotetab > false
browser.urlbar.suggest.searches > false
browser.urlbar.suggest.topsites > false
browser.urlbar.suggest.trending > false
browser.urlbar.suggest.weather > false
browser.urlbar.suggest.yelp > false


Détection des attaques MITM
----------------------------

security.pki.mitm_detected > true



La collecte des sites TLS
-------------------------

network.stricttransportsecurity.preloadlist > false

Désactiver les services de synchronisation
------------------------------------------

Si vous ne disposez pas de compte Mozilla, allez dans about:config et tapez services.sync. Passez tous les paramètres à false.














