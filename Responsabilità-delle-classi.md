# Responsabilità delle classi

<!-- Una riga per classe/interfaccia. Una responsabilità = un motivo per cambiare. -->

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Cliente` | classe astratta | |
| `Critico`, `Abituale`, `Turista` | sottoclassi | |
| `CriterioGiudizio` | interfaccia | |
| `Correttezza`, `Qualita`, `Abbondanza`, `TempoAttesa` | classi | |
| `Piatto` | classe | |
| `Ingrediente` | classe | |
| `Dispensa` | classe | |
| `Chef` | classe | |
| `Grado` | enum | |
| `Esito` | enum | |

## Note sulle scelte
<!-- Es. perché Grado è un enum e non una gerarchia di sottoclassi (un oggetto non può cambiare classe). -->

`Piatto` registra i fatti della preparazione senza valutarli; la valutazione è responsabilità dei criteri (Correttezza). Se Piatto rifiutasse gli ingredienti sbagliati, avrebbe due responsabilità e lo chef non potrebbe mai sbagliare.
