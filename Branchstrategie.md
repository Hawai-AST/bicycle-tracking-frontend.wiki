# Guidelines für das Arbeiten mit Branches
Über den kompletten Zeitraum sollten zwei Branches die ganze Zeit verfügbar sein:
- stable
- master

Master ist hierbei nun der aktuelle Status der Applikation, welcher nur vollständig implementierte Features, Userstories bzw. Use Cases beinhaltet. Sobal die Applikation eine bestimmten Stand an Qualität für die aktuell fertiggestellten Features erreicht ist, wird der Stand auf die Stable branch gemerged und somit aktualisiert. Man sollte also jederzeit eine komplett funktionierende Version in der Stable-Branch vorfinden. Bei der Master-Branch sollte dies auch weitesgehend der Fall sein, es ist jedoch nicht garantiert (ggf. auftretend durch fehlerhaftes Mergen, änderungen des Buildes, etc.). 

## Merge Rechte
### Master
Jeder darf nach der erfolgreichen Bearbeitung eines Issues in den Master mergen.

### Stable
In den Stable Branch darf nur der Architekt nach vorheriger Prüfung des Codes mergen.

## Userstories & Use Cases
Sowohl einzelne Userstories als auchUse Cases bekommen ihre eigene Branch so lange sie nicht den Status der Fertigstellung erreicht haben. Für die Namenskonvetionen siehe [Userstories und Use Cases](Verlinkung-Userstories-und-Usecases).