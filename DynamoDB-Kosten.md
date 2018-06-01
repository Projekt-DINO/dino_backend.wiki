## Kosten
Bei DynamoDB bezahlt man nur für Ressourcen, welche man benutzt. Es gibt keine Mindestkosten. Die Ressourcen werden mittels sogenannten WCU’s und RCU’s berechnet.

**WCU**
Eine WCU ist Schreibkapazitätseinheit. Eine Schreibkapazitätseinheit (WCU) bietet bis zu einem Schreibvorgang pro Sekunde.
**RCU**
Eine Lesekapazitätseinheit (RCU) bietet bis zu einem Lesevorgang pro Sekunde

**Kostenloses Kontinent**
- 25 Schreib- (WCU) und Lesekapazitätseinheiten (RCU) 
- 25 GB indizierter Datenspeicher
- 2,5 Mio. Leseanforderungen pro Monat aus DynamoDB Streams

**Preise zuzüglich MwSt + Umsatzsteuer**
- 0,47 USD pro WCU
- 0,09 USD pro RCU
- 0,25 USD pro GB Festplattenspeicher => Stundensatz

**Berechnung RCU:**

Für Schreibvorgänge erforderliche Kapazitätseinheiten = Anzahl der Elementschreibvorgänge pro Sekunde x Elementgröße in 1-KB-Blöcken

_1 RCU = 1 Schreibvorgang pro Sekunde für ein Element bis zu 1 KB Größe_


**Berechnung WCU:**

Für Lesevorgänge erforderliche Kapazitätseinheiten* = Anzahl der Elementlesevorgänge pro Sekunde x Elementgröße in 4-KB-Blöcken

_ 1 WCU = 1 Lesevorgang pro Sekunde für Elemente bis zu 4 KB Größe _

**Beispiel:** 100 Elemente besitzen eine Größe von jeweils 512 Bytes. Sollen 100 Elemente pro Sekunde aus der Tabelle gelesen werden, müssen 100 WCU bereitgestellt werden. Sind die Elemente größer als 4KB und es sollen 100 Lesevorgänge pro Sekunde vorgenommen: 100 (Lesevorgänge) x 2 (Benötigte Anzahl an 4KB-Speicherblöcken) = 200 RCU


## AutoScaling
AutoScaling ist automatisch aktiviert. Die Zielsetzung zur Ausnutzung der Ressourcen ist auf 70% festgelegt. Berechnet werden bereitgestellte RCU’s und WCU’s:

1.Variiert die Nutzung um die 70% der Zielsetzung findet kein AutoScaling statt.
2. Übersteigt die Nutzung die 70% werden Skalierungsaktivitäten ausgelöst, die bereitgestellte Kapazität erhöht um die tatsächliche Nutzung näher an die Zielnutzung von 70% herangebracht
3. Liegt die Nutzung weit unter 70% werden ebenfalls Sklaierungsaktivitäten ausgelöst, die Kapazitäten reduziert und die Nutzung an die 70% angepasst

**Offizielle Preisdoku:**
https://aws.amazon.com/de/dynamodb/pricing/

**Konstenrechner:**
http://calculator.s3.amazonaws.com/index.html#s=DYNAMODB