## Exemple de diagramme avec Mermaid directement dans le wiki de GitHub ! 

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

## Test de diagramme de mathématiques.

 ```mermaid
   graph LR
      A["$$x^2$$"] -->|"$$\sqrt{x+3}$$"| B("$$\frac{1}{2}$$")
      A -->|"$$\overbrace{a+b+c}^{\text{note}}$$"| C("$$\pi r^2$$")
      B --> D("$$x = \begin{cases} a &\text{if } b \\ c &\text{if } d \end{cases}$$")
      C --> E("$$x(t)=c_1\begin{bmatrix}-\cos{t}+\sin{t}\\ 2\cos{t} \end{bmatrix}e^{2t}$$")
  ```