# Compartir el teu espai

Si al projecte sou més d'una persona, pots deixar que altres entren al teu espai: el mateix
terminal, la mateixa carpeta, la mateixa base de dades. Ho fas tu, des de la fitxa de l'espai,
sense demanar res a l'administrador/a.

## Com es comparteix

1. A la fitxa del teu espai, prem **Share**.
2. Afig la persona pel seu nom d'usuari (el de la UJI) amb el rol **Use**.
3. Per a retirar-la: al mateix lloc, lleva-la de la llista i **reinicia l'espai** (*Stop* i
   *Start*): fins que no reinicies, continua podent entrar.

## Què pot fer la persona convidada

| Pot | No pot |
|---|---|
| Veure l'espai a *Workspaces* (filtre *Shared*) i obrir-ne la fitxa | Esborrar l'espai |
| Obrir el **Terminal** del navegador, o entrar per SSH i amb el VS Code del seu ordinador | Obrir **VS Code** ni **JupyterLab** al navegador (li tornen un error 404) |
| Obrir el botó **App** | |
| **Engegar i aturar** l'espai | |
| Canviar els paràmetres de l'espai (port de l'app, qui pot obrir-la): l'espai es reconstrueix | |

VS Code i JupyterLab al navegador només els té el propietari: són apps que viuen a la mateixa
adreça que el tauler de Coder, i Coder no deixa que una persona execute en el seu navegador
el codi de l'espai d'una altra. Qui vulga VS Code pot fer servir el del seu ordinador
([Connectar el teu VS Code](vscode-local.md)): per SSH funciona igual per a tothom.

## Abans de compartir, pensa en això

!!! warning "Dins de l'espai, tots sou la mateixa persona"
    Qui entre al teu espai és l'usuari `teclab`, igual que tu: veu i pot tocar tot
    `/home/teclab`, inclosos l'historial del terminal, la sessió de `gh` (pot fer `git push`
    amb el teu nom) i la credencial de `claude-compte` (pot gastar la teua llicència de
    Claude). Si no vols que això passe, tanca les sessions abans de compartir (`gh auth logout`
    i `claude-compte /logout`) i que cada persona entre amb les seues.

- **La clau del projecte és una**: el que gaste la persona convidada amb la passarel·la
  (`claude`, els exemples, les teues apps) compta al pressupost del projecte, no al seu.
- **Un sol espai, un sol ordinador**: si dues persones treballen alhora, comparteixen la
  CPU i la memòria, i un notebook o una app que llance l'una la veu l'altra.
- **Comparteix amb qui faça falta i retira'l quan acabe.** La llista de *Share* és la
  llista de qui pot entrar.

## Si falla

- **La persona no veu l'espai**: comprova que l'has afegida pel nom d'usuari correcte i que
  mira el filtre *Shared* de *Workspaces* (per defecte es mostren només els seus).
- **Li ix 404 a VS Code o JupyterLab**: és el comportament esperat (taula de dalt).
- **L'has retirada i encara entra**: falta reiniciar l'espai.
