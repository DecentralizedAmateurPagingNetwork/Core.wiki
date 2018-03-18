Ich fasse hier mal zusammen, was ich mir zum Scheduling mit dynamischen Zeitschlitzen ausgedacht habe.

## Datenstuktur
- Es gibt eine NxN Matrix mit Typ boolean mit den Überschneidungen der Sender. Eigentlich reicht eine halbe Matrix, da sie symmtrisch ist. Ob dass den erhöhten Aufwand rechtfertigt, nur die eine Hälfte zu speichern, muss man noch sehen.
- Jeder Sender hat eine Prio-Queue, die entsprechend mit den eingehenden Nachrichten gefüllt wird.
- Jeder Sender hat außerdem einen "AirTime" Zähler in µs, der die Sendezeit dieses Senders in der Vergangenheit akkumuliert. Dieser wird für die Ermittlung der Reihenfolge benutzt.
- Nachrichten werden an Sender nur für die unmittelbare Zukunft (tbd. wie viele Sekunden im Voraus) verteilt. Sowohl der Empfang der Nachricht als auch die erfolgte Aussendung werden quittiert und im DAPNET Core Netz festgehalten. So wird sichergestellt, dass jeder Sender alle Nachrichten sendet, auch wenn er mal kurz weg ist.

## Algorithmus zum Bestimmen, in welcher Reihenfolge