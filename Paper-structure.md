# Diplomaterv            
- Cél: 65-75 oldal

  ## 1. Bevezetés
    - A téma kontextusának bemutatása (k8s, microservice-ek, konténerek, elosztott rendszerek, nagy feladat a monitorozás + automatizálás)
    - A téma rövid bemutatása (monitorozó eszköz k8s környezetben)
    - A téma relevanciájának indoklása / motivációja (előbbiekből következik, pár mondatban...)

  ## 2. Technológiai, elméleti háttér
    - Golang                                        > 3 oldal
      - A nyelvről általában...
      - Konkurencia kezelés
      - Package management
    - Microservices architektúra
      - Service definíció
      - Servicek önállósága
      - Servicek sokfélesége (BE/FE, nyelvek, környezetek, terhelés)
      - Servicek kommunikációja
      - "Pro/Contra"
        - Pro:
          - Külön service-ek
          - Külön fejleszthetők
          - A legcélszerűbb nyelven
          - Külön tesztelhetők
          - Külön üzemeltethetők -> Skálázódás
        - Contra:
          - Komplexitás mind szoftver, mind infrastruktúra oldalon nő
          - Hálózati terhelés nő a microservicek közötti kommunikáció miatt (Chatty services)
          - Redundáns közös kódrészletek, "ágyúval verébre" keretrendszerek (az erőforrások nagy részét a keretrendszer futtatása viszi el, nem az üzleti logikát megvalósító kód [java spring])
      - Hogyan is kell ezt üzemeltetni? (átvezetés a következő fejezetre)
    - Konténerek - konténerizáció
      - Konténer fogalma, felépítése
      - Konténer vs VM
      - Konténertechnológiák (Docker, CNCF, Kubernetes)
      - Konténerizálás a gyakorlatban
      - Konténerek használata, futtatása, üzemeltetése, menedzsmentje (átvezetés a következő fejezetre)
    - Kubernetes                                    > 5 oldal
      - Mi az a kubernetes?
      - Hogyan lesz egy kubernetes clusterem? (Server -> VM(-ek) -> Node(-ok): Master | Worker -> Cluster
      - Cluster-en belüli erőforrások, logikai egységek/komponensek
        - Namespace
        - Pod
        - Deployment
        - Service
        - Ingress (controller, rule)
      - Automatizáljunk! (átvezetés a következő fejezetre)
    - DevOps                                        > 5 oldal
      - Mi is az a DevOps?
      - Ops oldalról:
        - Infrastruktúra absztrakció, terraform, modern hardware
        - CI/CD Pipeline kialakítása, Runner-ek konfigurációja
      - Dev oldalról:
        - CI/CD pipeline használata
        - Github + Github Actions (funkcionalitás hasonlóan lefedve GitLab-on is, ami hostolható on-prem is)
    - Monitorozás                                   > 5 oldal
      - Monitorozás célja
      - Monitorozás módja
      - Elterjedt monitorozó eszközök:
        - Prometheus
        - Grafana

  ## 3. Tervezés - TOP-DOWN
    - Konténer, futtatókörnyezet kialakítása          > 3 oldal
      - Fejlesztői környezet
      - "Éles" környezet
      - Konténer kialakítása/tervezése
    - CI/CD Pipeline kialakítása                      > 2 oldal
      - Mire kell majd a pipeline (kódminőséget lehetne automatizált tesztekkel fenntartani, javítani itt)
      - Mit fog csinálni
    - Architektúra                                    > 5 oldal
      - tervezési szempontok (bővíthetőség, konfigurálhatóság)
      - architektúra ábra (high level)
      - adatfolyam leírása + ábra (szekvencia diagram)
    - Monitorozás - Top-Down
      - Mi a kívánt adat? (JSON adatmodell)
      - Hogy kell ezt publikálni? (Servers)
        - HTTP server                                 > 3 oldal
          - query endpoints
        - Prometheus server                           > 2 oldal
          - Service-enként Gauge 
      - Aggregator                                    > 2 oldal
      - Processor(s)                                  > 2 oldal
      - Ping service(s)                               > 2 oldal
      - Ping method(s)                                > 2 oldal
      - Konfiguráció                                  > 1 oldal
        - első verzió fájl alapú
        - továbbfejlesztve go-client, kubernetes API és cluster leíró yaml | RBAC használatával
  ## 4. Implementáció - BOTTOM-UP
    - Konténer, futtatókörnyezet kialakítása          > 3 oldal
    - CI/CD Pipeline kialakítása                      > 2 oldal
    - Kawe implementáció: 
      - Ping method(s)                                > 2 oldal
      - Ping service(s)                               > 2 oldal
      - Konfiguráció v1                               > 1 oldal
      - Processor(s)                                  > 2 oldal
      - Aggregator                                    > 2 oldal
      - Server(s):
        - HTTP server                                 > 3 oldal
          - query endpoints
        - Prometheus server                           > 2 oldal
          - Service-enként Gauge 
      - Konfiguráció v2                               > 1 oldal
  ## 5. Verifikáció
    - Tesztelés
      - Üzleti logika tesztelése
      - ??? (Specifikációban megadott egyéb követelményekre vonatkozó tesztek?)

  ## 6. Összegzés
    - A projekt végső állapota, mire használható - röviden
    - Továbbfejlesztési lehetőségek