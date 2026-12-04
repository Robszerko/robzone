# RobZone

A RobZone alkalmazás böngészőből ezen a címen érhető el:

**https://robzone-player.tkpflix.workers.dev**

A webes felületet a meglévő Cloudflare Workers `robzone-player` szolgálja ki a GitHub-adattár `main/index.html` fájljából. Az audio-kompatibilitási útvonal külön Worker-en keresztül kapcsolódik a meglévő Oracle VPC-szolgáltatáshoz.

A projekt frissítése a `main` ágra történő feltöltés után a meglévő Worker gyorsítótárának frissülésével jelenik meg. Új fizetős tárhely vagy külön domain nem szükséges.
