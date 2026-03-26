<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Database Diritto</title>
    <style>
        /* Stile iOS-like */
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #f2f2f7; /* Grigio chiaro tipico di iOS */
            margin: 0;
            padding: 0;
            color: #1c1c1e;
        }

        .header {
            position: sticky;
            top: 0;
            background-color: rgba(242, 242, 247, 0.85);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            padding: 20px 16px 10px 16px;
            z-index: 100;
            border-bottom: 1px solid #e5e5ea;
        }

        h1 {
            font-size: 28px;
            font-weight: 700;
            margin: 0 0 15px 0;
            letter-spacing: -0.5px;
        }

        .search-container {
            position: relative;
        }

        #searchBar {
            width: 100%;
            box-sizing: border-box;
            padding: 12px 16px 12px 36px;
            font-size: 17px;
            background-color: #e3e3e8;
            border: none;
            border-radius: 10px;
            outline: none;
            -webkit-appearance: none; /* Rimuove lo stile predefinito di Safari */
        }

        #searchBar::placeholder {
            color: #8e8e93;
        }

        /* Icona lente di ingrandimento base (SVG) */
        .search-icon {
            position: absolute;
            left: 10px;
            top: 50%;
            transform: translateY(-50%);
            width: 16px;
            height: 16px;
            fill: #8e8e93;
        }

        .results {
            padding: 16px;
            padding-bottom: 50px;
        }

        .card {
            background-color: #ffffff;
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 12px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }

        .question {
            font-size: 17px;
            font-weight: 600;
            margin-bottom: 8px;
            line-height: 1.3;
        }

        .answer {
            font-size: 16px;
            color: #34c759; /* Verde iOS per indicare la risposta corretta */
            font-weight: 500;
            line-height: 1.3;
        }

        .no-results {
            text-align: center;
            color: #8e8e93;
            margin-top: 40px;
            font-size: 17px;
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>Diritto Processuale</h1>
        <div class="search-container">
            <svg class="search-icon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M15.5 14h-.79l-.28-.27A6.471 6.471 0 0 0 16 9.5 6.5 6.5 0 1 0 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/></svg>
            <input type="text" id="searchBar" placeholder="Cerca le prime parole..." autocomplete="off">
        </div>
    </div>

    <div class="results" id="resultsContainer">
        </div>

    <script>
        // === IL TUO DATABASE DELLE DOMANDE ===
        // Qui puoi incollare il resto delle tue domande. 
        // Assicurati di seguire il formato: { q: "Domanda", a: "Risposta" },
        const database = [
            { 
                q: "A chi spetta l'onere della prova della fondatezza della domanda?", 
                a: "All'attore" 
            },
            { 
                q: "A norma dell'articolo 165 c.p.c. entro quanti giorni dalla notificazione della citazione al convenuto l'attore deve costituirsi in giudizio:", 
                a: "10 giorni" 
            },
            { 
                q: "A norma dell'articolo 166 c.p.c. quanti giorni prima dell'udienza di comparizione fissata nell'atto di citazione il convenuto deve costituirsi in giudizio:", 
                a: "20 giorni" 
            },
            { 
                q: "A quale funzione del processo assolve l'ordinanza di un giudice:", 
                a: "Ordinatoria" 
            },
            { 
                q: "Ai fini del rigetto della domanda è richiesto al giudice l'accertamento:", 
                a: "Che non esista un fatto costitutivo o vi sia almeno un fatto estintivo modificativo impeditivo" 
            },
            { 
                q: "Ai sensi del primo comma dell'art. 163 c.p.c. la domanda si propone mediante citazione a comparire:", 
                a: "A udienza fissa" 
            }
        ];

        const searchBar = document.getElementById('searchBar');
        const resultsContainer = document.getElementById('resultsContainer');

        function renderResults(query) {
            resultsContainer.innerHTML = '';
            
            // Pulisce la query per non avere problemi con maiuscole/minuscole
            const lowerQuery = query.toLowerCase().trim();

            // Filtra le domande. Usa 'startsWith' se vuoi cercare SOLO le prime parole,
            // oppure 'includes' se vuoi cercare la parola in qualsiasi punto della domanda.
            // Qui ho impostato 'includes' perché di solito perdona i piccoli errori di battitura.
            const filteredData = database.filter(item => 
                item.q.toLowerCase().includes(lowerQuery)
            );

            if (filteredData.length === 0) {
                resultsContainer.innerHTML = '<div class="no-results">Nessuna domanda trovata.</div>';
                return;
            }

            // Crea le schede per ogni risultato
            filteredData.forEach(item => {
                const card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div class="question">${item.q}</div>
                    <div class="answer">R: ${item.a}</div>
                `;
                resultsContainer.appendChild(card);
            });
        }

        // Ascolta ogni tasto premuto nella barra di ricerca
        searchBar.addEventListener('input', (e) => {
            renderResults(e.target.value);
        });

        // Mostra tutte le domande all'avvio
        renderResults('');
    </script>
</body>
</html>

