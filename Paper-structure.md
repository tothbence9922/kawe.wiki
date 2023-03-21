# Diplomaterv            
- Cél: 65-75 oldal

  ## 1. Bevezetés
  - 1-2 oldal
  - Tartalom:
    - A téma kontextusának bemutatása (k8s, microservice-ek, konténerek, elosztott rendszerek, nagy feladat a monitorozás + automatizálás)
    - A téma rövid bemutatása (monitorozó eszköz k8s környezetben)
    - A téma relevanciájának indoklása / motivációja (előbbiekből következik, pár mondatban...)

  ## 2. Technológiai háttér
  - 18 oldal
  - Tartalom:
    - Technológiák
      - Golang                                        > 3 oldal
      - Kubernetes                                    > 5 oldal
        - Microservices architektúra
        - Konténerek - konténerizáció
      - DevOps                                        > 5 oldal
        - CI/CD
        - Github + Github Actions
      - Monitorozás                                   > 5 oldal
        - Prometheus
        - Grafana

  ## 3. Tervezés - TOP-DOWN
  - 24 oldal
  - Tartalom:
    - Architektúra                                    > 5 oldal
    - Konténer, futtatókörnyezet kialakítása          > 3 oldal
    - CI/CD Pipeline kialakítása                      > 2 oldal
    - Monitoring: 
      - Konfiguráció                                  > 1 oldal
      - Ping method(s)                                > 2 oldal
      - Ping service(s)                               > 2 oldal
      - Processor(s)                                  > 2 oldal
      - Aggregator                                    > 2 oldal
      - Server(s):
        - HTTP server                                 > 3 oldal
          - query endpoints
        - Prometheus server                           > 2 oldal
          - Service-enként Gauge 

  ## 4. Implementáció - BOTTOM-UP
  - 19 oldal
  - Tartalom:
    - Konténer, futtatókörnyezet kialakítása          > 3 oldal
    - CI/CD Pipeline kialakítása                      > 2 oldal
    - Monitoring: 
      - Konfiguráció                                  > 1 oldal
      - Ping method(s)                                > 2 oldal
      - Ping service(s)                               > 2 oldal
      - Processor(s)                                  > 2 oldal
      - Aggregator                                    > 2 oldal
      - Server(s):
        - HTTP server                                 > 3 oldal
          - query endpoints
        - Prometheus server                           > 2 oldal
          - Service-enként Gauge 

  ## 5. Verifikáció
  - 5 oldal
  - Tartalom:
    - Tesztelés
      - Üzleti logika tesztelése
      - ??? (Specifikációban megadott egyéb követelményekre vonatkozó tesztek?)

  ## 6. Összegzés
  - 1-2 oldal
  - Tartalom:
    - A projekt végső állapota, mire használható - röviden
    - Továbbfejlesztési lehetőségek

# Diplomatervezés Feladatok
- [x] Kubernetes client-go kutatás és implementáció
- [x] K8s API server kommunikáció
- [x] Auto Target Discovery implementáció
- [x] Monitorozási konfiguráció fejlesztése
- [x] Monitorozási metódusok fejlesztése -> db, % szabályok
- [x] Query endpointok fejlesztése ( API )
- [ ] Monitorozási konfigurációs API fejlesztése
- [ ] HELM Chart létrehozása

# Feladatkiírás pontjai - Diplomamunkában szerepelnie kell
- [ ] Ismerje meg a Kubernetes alapvető felépítését és a feladat szempontjából releváns erőforrásait. Mutassa be, hogyan használhatóak ezen erőforrások a feladat megoldásához.
  - [ ] Kubernetes felépítése
  - [ ] Api Server
  - [ ] RBAC
    - [ ] ServiceAccount
    - [ ] ClusterRole
    - [ ] ClusterRoleBinding
  - [ ] Deployment
  - [ ] Service
  - [ ] Ingress controller, rules
- [ ] Tervezze meg a monitorozó alkalmazást és mutassa be a használt architektúrát, valamint a releváns technológiákat.
  - [ ] Architektúra
  - [ ] Technológiák
    - [ ] Golang
    - [ ] K8s client-go
    - [ ] Prometheus
    - [ ] Grafana
- [ ] Implementálja az alkalmazást.
- [ ] Valósítsa meg az aggregált elérhetőség és minimum X darab elérhetőség szabályrendszereket.
  - [ ] Aggregált elérhetőség
  - [ ] Minimum X darab elérhetőség
- [ ] Tegye lehetővé a dinamikus konfigurálást a service-eken elhelyezett annotációk és a Kubernetes API segítségével.
  - [ ] Periodicitás konfigurálása
  - [ ] Vonatkozó szabály (min X, aggregált igen/nem) konfigurálása
- [ ] Mutassa be a rendszer működését.
  - [ ] Deployment
  - [ ] Start configuration
  - [ ] On-the-fly configuration
  - [ ] Collecting data
  - [ ] Publishing data
    - [ ] Http
    - [ ] Prometheus
