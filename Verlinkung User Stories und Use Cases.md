### Namensschema
Wenn eine Use Case oder Userstory im Tracker angelegt wird und diese jemandem zugewiesen wurde, erstellt diese Person eine neue Branch (vom master aus) welche folgendes Namensschema besitzt: 
- Bei Use Case: **usecase-[ISSUE_ID]**
- Bei User Story: **story-[ISSUE_ID]**

### Commits innerhalb dieser Branches
Commits innerhalb brauchen nicht die Issue in der Commitmessage referenzieren, da die ganze Branch ja den Vortschritt dokumentiert. Sobald jedoch die Use Case/User Story fertig gestellt ist, sollte entweder der letzte Commit oder der Merge auf die Master-Branch auf die Issue im Tracker verweisen.