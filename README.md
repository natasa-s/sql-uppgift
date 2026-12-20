# Försäljningsuppföljning på AdventureWorks

Individuell inlämningsuppgift i SQL. Notebooken hämtar försäljningsdata från SQL Server med SQL och Python, och presenterar resultaten i tabeller och diagram.

## Notebook att öppna

`forsaljningsanalys.ipynb`

Notebooken innehåller databasbeskrivning, tre analyser (kategori, månad och region), kontroller och förklaringar.

## Förutsättningar

- SQL Server med databasen `AdventureWorks2025` återställd från `AdventureWorks2025.bak`. Backupfilen ingår inte i repot.
- Python 3.14.10
- Microsoft ODBC Driver 18 for SQL Server. Drivrutinen installeras separat och ingår inte i Pythonpaketen.
- Pythonpaketen i `requirements.txt`: jupyter, ipykernel, pandas, sqlalchemy (version 2.0.x), pyodbc och matplotlib.

## Installation

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Välj sedan den virtuella miljön (`.venv`) som kernel när notebooken öppnas.

## Ställ in den lokala anslutningen

Anslutningen ställs in i notebookens första kodcell. Följande fält fylls i:

| Fält | Värde |
|---|---|
| `server` | Det egna servernamnet, som visas med `SELECT @@SERVERNAME` i SSMS |
| `port` | `None`, om ingen särskild port används |
| `auth` | `"windows"` för Windowsinloggning eller `"sql"` för SQL-inloggning |
| `username` | Fylls bara i vid SQL-inloggning |
| `database` | `AdventureWorks2025` |
| `trust_local_certificate` | Se nedan |

Inga lösenord finns i repot. Vid SQL-inloggning matas lösenordet in i en dold prompt när cellen körs.

I notebooken är `trust_local_certificate = True`, eftersom databasen körs på en lokal SQL Server med ett självsignerat certifikat. Kryptering är fortfarande påslagen. Om servern har ett betrott certifikat kan värdet sättas till `False`.

När anslutningen fungerar skrivs databasnamnet `AdventureWorks2025` ut.

## Köra notebooken

Kör hela notebooken från början (Kernel → Restart & Run All) efter att anslutningen har ställts in.

## Om SQLAlchemy-versionen

SQLAlchemy är begränsad till version 2.0.x (`sqlalchemy>=2.0,<2.1`). I version 2.1 blockerades en kompilerad fil av Windows Application Control på den dator där notebooken utvecklades.