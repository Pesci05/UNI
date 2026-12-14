- **Intrusione**
- **Intrusione detection**

# Componenti

# Funzionalità
- **Analisi**
- **Rilenvamento delle attività sospette**
- **Allerta dei responsabili della sicurezza**
- **Logging dettagliato delle attività rilevate**

>[!note]
>Queste funzionalità **non devono** essere implementate in ogni IDS. Inoltre ciascun IDS cerca di implementare funzionalità aggiuntive per aumentare le potenzialità

# Problemi
- **Falsi positivi** → IDS segnala erroneamente un’intrusione
- **Falsi negativi** → IDS non segnala un’intrusione 
- Indicatori di prestazione degli IDS:
	- **Accuratezza** → compromessa quando segnala erroneamente un’intrusione
	- **Completezza** → compromessa quando tende a non rilevare attacchi


|                        | **Allarme**          | **Nessun allarme**   |
| ---------------------- | -------------------- | -------------------- |
| **Intrusione**         | ==🟢Vero positivo==  | ==🔴Falso negativo== |
| **Nessuna Intrusione** | ==🔴Falso positivo== | ==🟢Vero negativo==  |

## Base rate fallacy
- $P(I|A)$ è detto **Bayesan detection rate**
- Si calcola con il **teorema di Bayes**

1. **Definizione di probabilità condizionale** 
2. **Numeratore - regola del prodotto**
3. **Denominatore - legge della probabilità totale**

**Alert fatigue**: se la maggior parte degli allarmi è falsa 

### Teorema di Bayes
Sostituendo numeratore e denominatore si ottiene il numeratore di Bayes:
$$
P(I|A) = \frac{P(I)P(A|I)}{}
$$
## Tipi di IDS
- **Metodi di rilevamento**
- **Obiettivo dell’analisi**
- **Tempo di rilevamento**
- **Tipo di reazione**
- **Localizzazione**
- **Metodo di analisi**

 