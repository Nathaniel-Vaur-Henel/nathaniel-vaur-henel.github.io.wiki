Exemple de diagrammes avec Mermaid directement dans le wiki de GitHub ! 

```mermaid
graph TD
    A[Je lis des blogs] --> B{celui de Nathaniel ?}
    B -->|Oui| C{Je continue de le lire car j'aime}
    B -->|Non| X[Qu'est ce que tu fais ici ?]
    X -->|essaie encore| A
    C -->|Oui| D[Je le partage]
    D -->|Et aussi| E[Je commente]
    C -->|Non| X
```