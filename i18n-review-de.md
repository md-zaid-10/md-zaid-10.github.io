# German translations: review sheet

Every German string on the site, next to its English source. Generated from `index.html`; edit the strings there.
Placeholders in curly braces (`{n}`, `{label}`, `{n:4806}`, `{pct:86}`) are filled in by the page; keep them as they are.
"one / other" rows are singular and plural forms.

Not translated on purpose: tool and technology names, project names, your name, the publication title and journal,
certification names, company names, course names, the case-study text and the hidden draft notes
(those dialogs show "Dieser Beitrag ist auf Englisch."), code inside the notes, the labels inside the
architecture diagrams, and the PDF CV. The three published post-mortem notes are translated in full (last section).

## UI labels (`i18n.de`)

| Key | English | German | Note |
| --- | --- | --- | --- |
| `skip` | Skip to content | Zum Inhalt springen |  |
| `brand.aria` | {name}, back to top | {name}, zurück nach oben | Screen-reader name of the top-left name link. |
| `nav.label` | Primary | Hauptnavigation |  |
| `nav.work` | Work | Projekte |  |
| `nav.experience` | Experience | Erfahrung |  |
| `nav.writing` | Writing | Notizen |  |
| `nav.menu` | Menu | Menü |  |
| `search` | Search | Suche |  |
| `lang.group` | Language | Sprache |  |
| `theme.toLight` | Switch to light theme | Zum hellen Design wechseln |  |
| `theme.toDark` | Switch to dark theme | Zum dunklen Design wechseln |  |
| `theme.tipLight` | Light theme | Helles Design |  |
| `theme.tipDark` | Dark theme | Dunkles Design |  |
| `clock.title` | Local time in {place} · {rel} | Ortszeit in {place} · {rel} |  |
| `clock.same` | same time as you | gleiche Zeitzone |  |
| `clock.ahead` | {h}h ahead of you | +{h} Std. Zeitverschiebung | Tooltip on the clock; avoids addressing the reader. |
| `clock.behind` | {h}h behind you | −{h} Std. Zeitverschiebung |  |
| `social.email` | Email | E-Mail |  |
| `hero.contact` | Get in touch | Kontakt aufnehmen |  |
| `hero.copied` | Copied! | Kopiert! |  |
| `hero.cv` | Resume / CV | Lebenslauf |  |
| `hero.download` | Download CV | Herunterladen |  |
| `hv.tag` | Architecture | Architektur |  |
| `hv.read` | Read the case study | Fallstudie lesen |  |
| `stack.aria` | Stack | Stack |  |
| `work.title` | Selected work | Ausgewählte Projekte |  |
| `work.lede` | Each card shows the problem, what I built and what came out of it. Open one for the architecture and the decisions behind it. | Jede Karte zeigt Problem, Umsetzung und Ergebnis. Ein Klick öffnet Architektur und Designentscheidungen. |  |
| `work.count` | one: {n} project / other: {n} projects | one: {n} Projekt / other: {n} Projekte |  |
| `work.filters` | Filter projects | Projekte filtern |  |
| `work.showing` | one: Showing {n} project. / other: Showing {n} projects. | one: {n} Projekt wird angezeigt. / other: {n} Projekte werden angezeigt. |  |
| `work.showingIn` | one: Showing {n} project in {label}. / other: Showing {n} projects in {label}. | one: {n} Projekt in {label} wird angezeigt. / other: {n} Projekte in {label} werden angezeigt. |  |
| `work.more` | More on GitHub | Mehr auf GitHub |  |
| `card.stack` | Stack | Stack |  |
| `card.details` | View details | Details ansehen |  |
| `card.live` | Live demo | Live-Demo |  |
| `card.liveAria` | Live demo of {title} (opens in a new tab) | Live-Demo von {title} (öffnet in neuem Tab) |  |
| `card.oss` | Open source | Open Source |  |
| `gh.on` | on GitHub | auf GitHub |  |
| `gh.total` | one: contribution in the last year / other: contributions in the last year | one: Beitrag im letzten Jahr / other: Beiträge im letzten Jahr |  |
| `gh.count` | one: {n} contribution / other: {n} contributions | one: {n} Beitrag / other: {n} Beiträge |  |
| `gh.cell` | one: {n} contribution on {date} / other: {n} contributions on {date} | one: {n} Beitrag am {date} / other: {n} Beiträge am {date} |  |
| `gh.aria` | GitHub contribution calendar: {total} in the last year. | GitHub-Beitragskalender: {total} im letzten Jahr. |  |
| `gh.less` | Less | Weniger |  |
| `gh.more` | More | Mehr |  |
| `exp.title` | Experience | Praxiserfahrung | "Praxiserfahrung" fits internships better than "Berufserfahrung". |
| `exp.lede` | Two internships in India: an NLP model that became a first-author paper, and Python data and API work. | Zwei Praktika in Indien: ein NLP-Modell, aus dem eine Publikation in Erstautorschaft wurde, sowie Datenverarbeitung und APIs mit Python. |  |
| `exp.count` | one: {n} role / other: {n} roles | one: {n} Station / other: {n} Stationen | "Station" as in CV stations; alternative: "Position". |
| `bg.title` | Background | Werdegang |  |
| `bg.lede` | Degrees, the paper, certifications and languages. I work in English; my German is A2 and improving. | Studium, Publikation, Zertifikate und Sprachen. Ich arbeite auf Englisch; Deutsch spreche ich auf A2-Niveau und lerne auf B1 hin. |  |
| `bg.tabs` | Background | Werdegang |  |
| `bg.inProgress` | {degree} in progress | {degree} laufend |  |
| `bg.degrees` | one: {n} degree / other: {n} degrees | one: {n} Abschluss / other: {n} Abschlüsse |  |
| `tab.education` | Education | Studium | "Studium", not "Ausbildung": in Germany "Ausbildung" means vocational training. |
| `tab.publications` | Publications | Publikationen |  |
| `tab.certifications` | Certifications | Zertifikate |  |
| `tab.languages` | Languages | Sprachen |  |
| `tab.volunteering` |  & volunteering |  & Ehrenamt |  |
| `edu.coursework` | Relevant coursework | Ausgewählte Module |  |
| `pub.type` | Journal article | Fachartikel |  |
| `pub.read` | Read the paper | Artikel lesen |  |
| `pub.notes` | Read the engineering notes | Technische Notizen lesen |  |
| `vol.title` | Volunteering | Ehrenamt |  |
| `lang.native` | Native | Muttersprache |  |
| `lang.learning` | {level} · working towards {target} | {level} · {target} in Vorbereitung |  |
| `lang.ariaNative` | Native speaker | Muttersprache |  |
| `lang.aria` | CEFR level {level} | GER-Niveau {level} |  |
| `lang.ariaTarget` | CEFR level {level}, working towards {target} | GER-Niveau {level}, Ziel {target} |  |
| `stack.title` | Toolkit | Tech-Stack |  |
| `stack.lede` | The tools I reach for most, grouped by where they sit in the stack. | Die Tools, mit denen ich am häufigsten arbeite – geordnet nach ihrer Rolle im Stack. |  |
| `stack.aside` | {core} core · {total} total | {core} Kern-Tools · {total} insgesamt |  |
| `stack.showAll` | Show all {n} tools | Alle {n} Tools anzeigen |  |
| `writing.title` | Engineering notes | Technische Notizen |  |
| `writing.lede` | Post-mortems from my projects: the system and what went wrong, how the cause was found, and the fix with its trade-offs. | Post-Mortems aus meinen Projekten: das System und was schiefging, wie die Ursache gefunden wurde, und die Lösung mit ihren Abwägungen. |  |
| `writing.langNote` | — (German mode only) | Die Beiträge sind auf Englisch. | Shown only while a published note has no German version. |
| `writing.count` | one: {n} note / other: {n} notes | one: {n} Notiz / other: {n} Notizen |  |
| `writing.min` | {n} min read | {n} Min. Lesezeit |  |
| `writing.minShort` | {n} min | {n} Min. |  |
| `contact.title` | Looking for an AI/ML working student? | KI/ML-Werkstudent gesucht? | Addresses no one directly; the German copy uses "Sie" or impersonal phrasing throughout. |
| `contact.lineOpen` | I'm based in Berlin. Send me the job description and I'll point you to the project closest to it. | Ich wohne in Berlin. Schicken Sie mir die Stellenbeschreibung, und ich zeige Ihnen das Projekt, das am besten dazu passt. |  |
| `contact.line` | Questions about a project, or an idea to discuss? I'd like to hear about it. | Fragen zu einem Projekt oder eine Idee? Ich freue mich über eine Nachricht. |  |
| `contact.email` | Email me | E-Mail schreiben |  |
| `contact.copyAria` | Copy {email} | {email} kopieren |  |
| `footer.note` | Hand-built with HTML, CSS and vanilla JavaScript. No framework and no build step. Set in Hanken Grotesk, Inter and JetBrains Mono. | Von Hand gebaut mit HTML, CSS und Vanilla JavaScript – ohne Framework und ohne Build-Schritt. Gesetzt in Hanken Grotesk, Inter und JetBrains Mono. |  |
| `footer.press` | Press | Mit |  |
| `footer.anywhere` | anywhere | überall das Befehlsmenü öffnen |  |
| `footer.top` | Back to top | Nach oben |  |
| `pal.dialog` | Command menu | Befehlsmenü |  |
| `pal.placeholder` | Type a command or search… | Befehl eingeben oder suchen … |  |
| `pal.input` | Search commands | Befehle durchsuchen |  |
| `pal.list` | Commands | Befehle |  |
| `pal.navigate` | navigate | navigieren |  |
| `pal.select` | select | auswählen |  |
| `pal.close` | close | schließen |  |
| `pal.g.nav` | Navigation | Navigation |  |
| `pal.g.projects` | Projects | Projekte |  |
| `pal.g.actions` | Actions | Aktionen |  |
| `pal.g.writing` | Writing | Notizen |  |
| `pal.goto` | Go to {label} | {label} anzeigen |  |
| `pal.s.work` | Work | Projekte |  |
| `pal.s.experience` | Experience | Berufserfahrung |  |
| `pal.s.education` | Education | Ausbildung |  |
| `pal.s.publications` | Publications | Publikationen |  |
| `pal.s.certifications` | Certifications | Zertifikate |  |
| `pal.s.community` | Languages & volunteering | Sprachen & Ehrenamt |  |
| `pal.s.stack` | Toolkit | Tech-Stack |  |
| `pal.s.writing` | Writing | Notizen |  |
| `pal.s.contact` | Contact | Kontakt |  |
| `pal.copyEmail` | Copy email address | E-Mail-Adresse kopieren |  |
| `pal.cv` | Open resume preview | Lebenslauf öffnen |  |
| `pal.download` | Download CV (PDF) | Lebenslauf herunterladen (PDF) |  |
| `pal.github` | Open GitHub | GitHub öffnen |  |
| `pal.linkedin` | Open LinkedIn | LinkedIn öffnen |  |
| `pal.mail` | Send an email | E-Mail schreiben |  |
| `pal.lang` | Switch to Deutsch | Switch to English | Deliberately English: the way back for visitors who don't read German. |
| `pal.empty` | No commands match “{q}”. | Keine Befehle für „{q}“ gefunden. |  |
| `pal.emptyHint` | Try a project name, a section or “theme”. | Projektname, Abschnitt oder „Design“ versuchen. |  |
| `pal.kw` | — (German mode only) | projekte erfahrung ausbildung lebenslauf kontakt design hell dunkel sprache |  |
| `toast.emailCopied` | Email copied to clipboard | E-Mail-Adresse kopiert |  |
| `contact.popLabel` | Email address | E-Mail-Adresse | “Get in touch” panel. |
| `contact.copyAddress` | Copy address | Adresse kopieren |  |
| `contact.copiedStatus` | Email address copied to the clipboard. | E-Mail-Adresse in die Zwischenablage kopiert. |  |
| `contact.copyFailed` | Couldn’t copy automatically. The address is selected: press Ctrl+C or ⌘C. | Automatisches Kopieren nicht möglich. Die Adresse ist markiert: Strg+C oder ⌘C drücken. |  |
| `toast.openMail` | Open mail app | Mail-App öffnen |  |
| `toast.linkCopied` | Link copied to clipboard | Link kopiert |  |
| `code.copy` | Copy | Kopieren |  |
| `code.copied` | Copied | Kopiert |  |
| `code.failed` | Failed | Fehler |  |
| `code.copyAria` | Copy code | Code kopieren |  |
| `note.english` | — (German mode only) | Dieser Beitrag ist auf Englisch. |  |
| `cs.label` | Case study | Fallstudie |  |
| `cs.close` | Close case study | Fallstudie schließen |  |
| `cs.prevAria` | Previous project: {title} | Vorheriges Projekt: {title} |  |
| `cs.nextAria` | Next project: {title} | Nächstes Projekt: {title} |  |
| `cs.prevTip` | Previous  ← | Zurück  ← |  |
| `cs.nextTip` | Next  → | Weiter  → |  |
| `cs.repo` | GitHub repository | GitHub-Repository |  |
| `cs.demo` | Live demo | Live-Demo |  |
| `cs.fig` | System architecture | Systemarchitektur |  |
| `cs.problem` | Problem statement | Problemstellung |  |
| `cs.arch` | System architecture | Systemarchitektur |  |
| `cs.decisions` | Key technical decisions | Wichtige technische Entscheidungen |  |
| `cs.outcomes` | Engineering outcomes | Ergebnisse |  |
| `cs.stack` | Stack | Stack |  |
| `cs.more` | More projects | Weitere Projekte |  |
| `cs.prev` | Previous | Zurück |  |
| `cs.next` | Next | Weiter |  |
| `rd.label` | Engineering notes | Technische Notizen |  |
| `rd.close` | Close note | Notiz schließen |  |
| `rd.copyLink` | Copy link to this note | Link zu dieser Notiz kopieren |  |
| `rd.copyTip` | Copy link | Link kopieren |  |
| `rd.more` | More notes | Weitere Notizen |  |
| `rd.older` | Older | Älter |  |
| `rd.newer` | Newer | Neuer |  |
| `cv.dialog` | Resume preview | Lebenslauf-Vorschau |  |
| `cv.label` | Resume | Lebenslauf |  |
| `cv.updated` | Updated {date} | Stand: {date} |  |
| `cv.open` | Open | Öffnen |  |
| `cv.openAria` | Open CV (PDF) in a new tab | Lebenslauf (PDF) in neuem Tab öffnen |  |
| `cv.download` | Download CV (PDF) | PDF herunterladen |  |
| `cv.frame` | {name} — CV (PDF) | {name} — Lebenslauf (PDF) |  |
| `cv.close` | Close resume | Lebenslauf schließen |  |
| `cv.fallback` | Your browser can't show the PDF here. Open it in your PDF viewer or download it. | Dieser Browser kann das PDF hier nicht anzeigen. Es lässt sich im PDF-Viewer öffnen oder herunterladen. |  |
| `cv.openPdf` | Open PDF | PDF öffnen |  |
| `cv.downloadShort` | Download | Herunterladen |  |
| `date.present` | Present | heute |  |
| `dg.rag` | Architecture: a follow-up question is rewritten into a standalone question using the session's chat history, matched against PDF chunks in Chroma, and answered by GPT-OSS 20B on Groq. | Architektur: Eine Rückfrage wird mithilfe des Gesprächsverlaufs der Sitzung zu einer eigenständigen Frage umformuliert, mit PDF-Abschnitten in Chroma abgeglichen und von GPT-OSS 20B auf Groq beantwortet. |  |
| `dg.agent` | Architecture: a tool-calling agent on GPT-OSS 120B routes each question to Wikipedia, ArXiv or a FAISS retriever over the LangSmith docs, and loops on tool results until it can answer. | Architektur: Ein Tool-Calling-Agent auf GPT-OSS 120B leitet jede Frage an Wikipedia, ArXiv oder einen FAISS-Retriever über die LangSmith-Dokumentation weiter und wertet die Tool-Ergebnisse aus, bis er antworten kann. |  |
| `dg.pipeline` | Architecture: raw data versioned with DVC flows through preprocess, train (grid search) and evaluate stages; runs and the registered model are tracked in MLflow on DagsHub, and dvc repro reruns only the stages whose inputs changed. | Architektur: Mit DVC versionierte Rohdaten durchlaufen die Stufen Preprocessing, Training (Grid Search) und Evaluation; Läufe und das registrierte Modell werden in MLflow auf DagsHub erfasst, und dvc repro führt nur Stufen mit geänderten Eingaben erneut aus. |  |
| `dg.sequence` | Architecture: tokens are embedded, passed through recurrent LSTM or GRU cells, and a softmax predicts the next word. | Architektur: Tokens werden eingebettet und durch rekurrente LSTM- oder GRU-Zellen geführt; ein Softmax sagt das nächste Wort vorher. |  |
| `dg.ann` | Architecture: customer features are encoded and scaled, passed through dense layers of 64 and 32 units, and a sigmoid output gives the churn probability. | Architektur: Kundenmerkmale werden kodiert und skaliert, durch Dense-Schichten mit 64 und 32 Units geführt, und ein Sigmoid-Ausgang liefert die Abwanderungswahrscheinlichkeit. |  |
| `dg.grounded` | Architecture: a question is matched against 7,770 NASA passages with keyword and embedding search, an LLM drafts a summary, and a checker withholds it unless every number and citation appears in NASA's text. Below, the flame map shows burn rates from labeled BASS-II steps across the tested oxygen range. | Architektur: Eine Frage wird per Stichwort- und Embedding-Suche mit 7.770 NASA-Passagen abgeglichen, ein LLM entwirft eine Zusammenfassung, und eine Prüfung hält sie zurück, wenn eine Zahl oder Quelle nicht in NASAs Text steht. Darunter zeigt die Flammenkarte Brennraten aus gelabelten BASS-II-Schritten über den getesteten Sauerstoffbereich. |  |
| `dg.similarity` | Architecture: overview, genres, keywords, top cast and director become one tag string per movie, which is vectorised and compared with cosine similarity to return the five closest movies. | Architektur: Handlung, Genres, Keywords, Hauptbesetzung und Regie werden pro Film zu einem Tag-String zusammengefasst, vektorisiert und per Kosinus-Ähnlichkeit verglichen, um die fünf ähnlichsten Filme zu finden. |  |

## Skill and tag terms (`i18n.de.terms`)

| Key | English | German | Note |
| --- | --- | --- | --- |
| `terms["LLM Applications"]` | LLM Applications | LLM-Anwendungen |  |
| `terms["AI Agents"]` | AI Agents | KI-Agenten |  |
| `terms["Model Evaluation"]` | Model Evaluation | Modellevaluierung |  |
| `terms["Multi-threading"]` | Multi-threading | Multithreading |  |
| `terms["Vector Search"]` | Vector Search | Vektorsuche |  |

## Content (`de` fields in `PORTFOLIO_DATA`)

| Key | English | German | Note |
| --- | --- | --- | --- |
| `meta.title` | Mohammedzaid Bhatti — M.Sc. AI Student · RAG, LLM Agents & Applied ML | Mohammedzaid Bhatti — Masterstudent KI · RAG, LLM-Agenten & angewandtes ML | "Masterstudent KI" replaces the earlier "AI/ML Engineer" title. |
| `meta.description` | M.Sc. AI student at BTU Cottbus building RAG pipelines, tool-calling agents and applied ML apps. Open to Werkstudent and internship roles in Germany. | Masterstudium KI an der BTU Cottbus: RAG-Pipelines, Agenten mit Tool-Calling und angewandtes ML als lauffähige Apps. Offen für Werkstudenten- und Praktikumsstellen. |  |
| `profile.location` | Cottbus, Germany | Cottbus, Deutschland |  |
| `profile.timezoneAbbr[0]` | CET | MEZ |  |
| `profile.timezoneAbbr[1]` | CEST | MESZ |  |
| `profile.headline` | I build ML and LLM systems, from the data to the deployed app. | Ich entwickle ML- und LLM-Systeme – von den Daten bis zur fertigen App. |  |
| `profile.intro` | M.Sc. AI student at BTU Cottbus. Retrieval pipelines, tool-calling agents and classical ML models, deployed as apps people can use. | Masterstudium Künstliche Intelligenz an der BTU Cottbus. Retrieval-Pipelines, Agenten mit Tool-Calling und klassische ML-Modelle, bereitgestellt als Anwendungen, die man direkt nutzen kann. |  |
| `profile.bio[0]` | I build LLM and ML applications end to end: retrieval over documents, agents that choose their own tools, models trained on labeled data, and the app or API that puts them in front of users. | Ich entwickle LLM- und ML-Anwendungen von Anfang bis Ende: Retrieval über Dokumente, Agenten, die ihre Tools selbst wählen, Modelle auf gelabelten Daten und die App oder API, über die Nutzer sie verwenden. | New: not shown on the site yet (resume summary). |
| `profile.bio[1]` | M.Sc. Artificial Intelligence student at BTU Cottbus (since October 2025) with a B.Tech in AI from Parul University. I work in English (C1); my German is A2 and I'm learning B1. | Masterstudium Künstliche Intelligenz an der BTU Cottbus (seit Oktober 2025), B.Tech in KI an der Parul University. Ich arbeite auf Englisch (C1); mein Deutsch liegt bei A2, ich lerne auf B1 hin. | New: not shown on the site yet (resume summary). |
| `profile.availability.label` | Open to Werkstudent & AI/ML Internship Roles | Offen für Werkstudenten- und Praktikumsstellen im KI/ML-Bereich |  |
| `profile.availability.region` | Germany | Deutschland |  |
| `skills[Programming].group` | Programming | Programmierung |  |
| `skills[Generative AI & LLMs].group` | Generative AI & LLMs | Generative KI & LLMs |  |
| `skills[Backend, Data & MLOps].group` | Backend, Data & MLOps | Backend, Daten & MLOps |  |
| `skills[Databases & Retrieval].group` | Databases & Retrieval | Datenbanken & Retrieval |  |
| `skills[Developer Tools].group` | Developer Tools | Entwicklungstools |  |
| `toolkit[LLM & Agents].group` | LLM & Agents | LLMs & Agenten |  |
| `toolkit[Machine learning].group` | Machine learning | Machine Learning |  |
| `projectFilters[all].label` | All | Alle |  |
| `projectFilters[llm].label` | LLM & Agents | LLMs & Agenten |  |
| `projects[conversational-rag-assistant].summary` | **Problem:** follow-ups like “what about the second one?” break single-shot RAG over PDFs. **Built:** a LangChain chain that rewrites each follow-up into a standalone question from the chat history, retrieves from Chroma and answers with GPT-OSS 20B on Groq, with separate memory per session. **Result:** an open-source Streamlit app that runs locally with your own Groq API key. | **Problem:** Rückfragen wie „Und was ist mit dem zweiten?“ bringen einfaches RAG über PDFs aus dem Tritt. **Umsetzung:** Eine LangChain-Kette formuliert jede Rückfrage anhand des Gesprächsverlaufs zu einer eigenständigen Frage um, sucht in Chroma und antwortet mit GPT-OSS 20B über Groq, mit eigenem Verlauf pro Sitzung. **Ergebnis:** eine Open-Source-App mit Streamlit, die lokal mit eigenem Groq-API-Key läuft. |  |
| `projects[conversational-rag-assistant].metric` | History-Aware RAG over PDFs | RAG mit Gesprächsverlauf für PDFs |  |
| `projects[agentic-search-engine].summary` | **Problem:** no single source answers every question, and querying all of them floods the prompt. **Built:** a LangChain tool-calling agent on Groq (GPT-OSS 120B) that chooses between Wikipedia, ArXiv and a FAISS retriever over the LangSmith docs, or answers directly. **Result:** in the saved notebook run, a LangSmith question goes to the docs retriever, an arXiv ID to ArXiv, and a general ML question is answered without a tool. | **Problem:** Keine einzelne Quelle beantwortet jede Frage, und alle gleichzeitig abzufragen überflutet den Prompt. **Umsetzung:** Ein LangChain-Agent mit Tool-Calling auf Groq (GPT-OSS 120B) wählt zwischen Wikipedia, ArXiv und einem FAISS-Retriever über die LangSmith-Dokumentation oder antwortet direkt. **Ergebnis:** Im gespeicherten Notebook-Lauf geht eine LangSmith-Frage an den Doku-Retriever, eine arXiv-ID an ArXiv, und eine allgemeine ML-Frage wird ohne Tool beantwortet. |  |
| `projects[agentic-search-engine].metric` | Tool-Calling Agent | Tool-Calling-Agent |  |
| `projects[ml-pipeline-dvc-mlflow].summary` | **Problem:** experiments in notebooks are hard to reproduce: data, parameters and results drift apart between runs. **Built:** a three-stage DVC pipeline (preprocess → train → evaluate) for a random forest on the Pima Indians Diabetes data ({n:768} patients), with a 24-configuration grid search, MLflow tracking, and data, models and runs hosted on DagsHub. **Result:** `dvc repro` reruns only the stages whose inputs changed; the tuned model reaches about {pct:75} test accuracy (majority class: {pct:65.1}), and every run is public in MLflow. | **Problem:** Experimente in Notebooks sind schwer reproduzierbar: Daten, Parameter und Ergebnisse laufen zwischen den Läufen auseinander. **Umsetzung:** Eine dreistufige DVC-Pipeline (Preprocessing → Training → Evaluation) für einen Random Forest auf dem Pima-Indians-Diabetes-Datensatz ({n:768} Patientinnen), mit Grid Search über 24 Konfigurationen, Tracking in MLflow sowie Daten, Modellen und Läufen auf DagsHub. **Ergebnis:** `dvc repro` führt nur Stufen mit geänderten Eingaben erneut aus; das abgestimmte Modell erreicht rund {pct:75} Testgenauigkeit (Mehrheitsklasse: {pct:65.1}), und jeder Lauf ist öffentlich in MLflow einsehbar. | "Patientinnen": the Pima dataset contains only women. |
| `projects[ml-pipeline-dvc-mlflow].metric` | DVC + MLflow · DagsHub | DVC + MLflow · DagsHub |  |
| `projects[flamescope].summary` | **Problem:** NASA's ISS combustion results are spread across {n:66567} files, and Moon habitats may run at more oxygen than those experiments tested. **Built:** in a team of three, I labeled {n:408} airflow steps from {n:129} runs, trained the flammability model, and built and deployed the web app. **Result:** a live dashboard with a flame map from {n:196} labeled steps; the team's retrieval passes 26 of 26 test cases. | **Problem:** NASAs Ergebnisse zu Verbrennungsexperimenten auf der ISS verteilen sich auf {n:66567} Dateien, und Mondhabitate könnten mit mehr Sauerstoff betrieben werden, als diese Experimente getestet haben. **Umsetzung:** Im Dreierteam habe ich {n:408} Strömungsphasen aus {n:129} Versuchen gelabelt, das Entflammbarkeitsmodell trainiert sowie die Web-App gebaut und bereitgestellt. **Ergebnis:** ein öffentliches Dashboard mit einer Flammenkarte aus {n:196} gelabelten Phasen; das Retrieval des Teams besteht 26 von 26 Testfällen. |  |
| `projects[flamescope].metric` | NASA Space Apps 2026 | NASA Space Apps 2026 | Proper name, unchanged. |
| `projects[hamlet-gpt].summary` | **Problem:** next-word prediction learned from a single text of about 30,000 words of archaic verse. **Built:** LSTM and GRU language models in TensorFlow, trained on Hamlet from the NLTK Gutenberg corpus and served as a Streamlit app. **Result:** a live demo; the LSTM reaches about {pct:46} training but only about {pct:5} validation accuracy, so one play is not enough data to generalise. | **Problem:** Wortvorhersage, gelernt aus einem einzigen Text von rund 30.000 Wörtern in altertümlichen Versen. **Umsetzung:** LSTM- und GRU-Sprachmodelle mit TensorFlow, trainiert auf „Hamlet“ aus dem NLTK-Gutenberg-Korpus und als Streamlit-App bereitgestellt. **Ergebnis:** Live-Demo; das LSTM erreicht rund {pct:46} Trainings-, aber nur rund {pct:5} Validierungsgenauigkeit: Ein einzelnes Stück reicht zum Generalisieren nicht aus. |  |
| `projects[hamlet-gpt].metric` | LSTM & GRU Sequence Model | LSTM- & GRU-Sequenzmodell |  |
| `projects[ann-churn-classifier].summary` | **Problem:** predict which bank customers will leave, from demographic and account data ({n:10000} records). **Built:** a Keras network (64 → 32 → 1) with early stopping, with its encoders and scaler saved alongside it so the Streamlit app transforms input the same way as in training. **Result:** about {pct:86} validation accuracy and two live apps, one for churn and one for salary regression. | **Problem:** Vorhersagen, welche Bankkunden abwandern, auf Basis von Demografie- und Kontodaten ({n:10000} Datensätze). **Umsetzung:** Ein Keras-Netz (64 → 32 → 1) mit Early Stopping; Encoder und Scaler werden mit dem Modell gespeichert, damit die Streamlit-App Eingaben genau wie im Training transformiert. **Ergebnis:** rund {pct:86} Validierungsgenauigkeit und zwei Live-Apps, eine für Abwanderung und eine für Gehaltsregression. |  |
| `projects[ann-churn-classifier].metric` | ~{pct:86} validation accuracy | ~{pct:86} Validierungsgenauigkeit |  |
| `projects[movie-recommender].summary` | **Problem:** recommend films without any user ratings. **Built:** tags from plot, genres, keywords, the top three cast members and the director, a {n:5000}-term CountVectorizer, and a cosine-similarity matrix over {n:4806} TMDB films. **Result:** the five most similar films for any title, in a Streamlit app that runs locally. | **Problem:** Filme empfehlen, ganz ohne Nutzerbewertungen. **Umsetzung:** Tags aus Handlung, Genres, Keywords, den drei Hauptdarstellern und der Regie, ein CountVectorizer mit {n:5000} Begriffen und eine Kosinus-Ähnlichkeitsmatrix über {n:4806} TMDB-Filme. **Ergebnis:** die fünf ähnlichsten Filme zu jedem Titel in einer lokal laufenden Streamlit-App. |  |
| `projects[movie-recommender].metric` | {n:4806} movies · cosine similarity | {n:4806} Filme · Kosinus-Ähnlichkeit |  |
| `experience[YBI Foundation].role` | Data Science and AI/ML Intern | Praktikum Data Science & KI/ML | Gender-neutral: the internship is named, not the person (avoids Praktikant/Praktikantin). |
| `experience[YBI Foundation].location` | New Delhi, India | Neu-Delhi, Indien |  |
| `experience[YBI Foundation].bullets[0]` | **Sentiment model:** built a binary sentiment classifier for financial news headlines with a stacked LSTM (128 → 64 units), reaching **{pct:75} test accuracy** on {n:4100}+ headlines. | **Sentiment-Modell:** Binären Sentiment-Klassifikator für Finanzschlagzeilen mit gestapeltem LSTM (128 → 64 Units) entwickelt: **{pct:75} Testgenauigkeit** auf über {n:4100} Schlagzeilen. |  |
| `experience[YBI Foundation].bullets[1]` | **NLP pipeline:** tokenisation, a {n:5000}-word vocabulary, padding to 250 tokens and trainable 128-dimensional embeddings. | **NLP-Pipeline:** Tokenisierung, Vokabular mit {n:5000} Wörtern, Padding auf 250 Tokens und trainierbare 128-dimensionale Embeddings. |  |
| `experience[YBI Foundation].bullets[2]` | **Evaluation & paper:** precision, recall and F1 with error analysis; published as **first author in IJIRT (2025)**. | **Evaluation & Publikation:** Precision, Recall und F1 mit Fehleranalyse; Veröffentlichung **in Erstautorschaft in IJIRT (2025)**. |  |
| `experience[TM Software Information].role` | Python Developer Intern | Praktikum Python-Entwicklung | Gender-neutral, as above. |
| `experience[TM Software Information].location` | Godhra, India | Godhra, Indien |  |
| `experience[TM Software Information].bullets[0]` | **Data analysis:** SQL queries to extract and aggregate data, analysed with pandas and Matplotlib. | **Datenanalyse:** SQL-Abfragen zur Extraktion und Aggregation von Daten, ausgewertet mit pandas und Matplotlib. |  |
| `experience[TM Software Information].bullets[1]` | **Automation:** Python scripts that took over recurring data-processing and cleaning tasks. | **Automatisierung:** Python-Skripte für wiederkehrende Aufgaben der Datenverarbeitung und -bereinigung. |  |
| `experience[TM Software Information].bullets[2]` | **APIs:** Flask and Django REST APIs connecting in-house applications to SQL and NoSQL data, including testing and debugging. | **APIs:** REST-APIs mit Flask und Django, die interne Anwendungen an SQL- und NoSQL-Daten anbinden, inklusive Tests und Debugging. |  |
| `education[Brandenburg University of Technology (BTU Cottbus-Senftenberg)].school` | Brandenburg University of Technology (BTU Cottbus-Senftenberg) | Brandenburgische Technische Universität Cottbus-Senftenberg |  |
| `education[Brandenburg University of Technology (BTU Cottbus-Senftenberg)].location` | Cottbus, Germany | Cottbus, Deutschland |  |
| `education[Parul University].location` | Vadodara, India | Vadodara, Indien |  |
| `publications[Deep Learning for Financial Sentiment: An LSTM Approach to News Analysis].role` | First author | Erstautorschaft | Gender-neutral: avoids Erstautor/Erstautorin. |
| `publications[Deep Learning for Financial Sentiment: An LSTM Approach to News Analysis].description` | A stacked-LSTM approach to binary sentiment classification of financial news headlines, covering preprocessing, model design and evaluation with precision, recall and F1. | Ein Ansatz mit gestapelten LSTMs zur binären Sentiment-Klassifikation von Schlagzeilen aus Finanznachrichten – von der Vorverarbeitung über das Modelldesign bis zur Evaluation mit Precision, Recall und F1. |  |
| `languages[English].name` | English | Englisch |  |
| `languages[German].name` | German | Deutsch |  |
| `volunteering[WeAreDevelopers Summit].role` | Volunteer | Ehrenamtliches Engagement | Gender-neutral: avoids Ehrenamtlicher/Ehrenamtliche. |
| `volunteering[WeAreDevelopers Summit].location` | Berlin, Germany | Berlin, Deutschland |  |
| `volunteering[WeAreDevelopers Summit].description` | Managed a volunteer team covering speakers and operations. | Ein ehrenamtliches Team für Speaker-Betreuung und Organisation geleitet. |  |

## Engineering notes (`writing[].de`)

The German text of each published note, block by block. Code blocks are shared and not translated.

### `churn-ann-baselines`

| Field | English | German | Note |
| --- | --- | --- | --- |
| `title` | Post-mortem: two Keras models, one baseline | Post-Mortem: zwei Keras-Modelle, eine Baseline |  |
| `summary` | The churn classifier scores 86% accuracy, but 80% of customers never leave. The salary model's MAE of 50,458 is slightly worse than always guessing the mean. What a baseline shows that a training curve doesn't. | Der Churn-Klassifikator erreicht 86 % Genauigkeit – aber 80 % der Kunden kündigen ohnehin nie. Der MAE des Gehaltsmodells von 50.458 ist sogar etwas schlechter, als immer den Mittelwert zu schätzen. Was eine Baseline zeigt, das eine Trainingskurve nicht zeigt. |  |
| `tags` | Post-mortem, Keras, Model evaluation, Tabular ML | Post-Mortem, Keras, Modellevaluation, Tabellarische Daten |  |
| `body[0].h` | Context & bottleneck | Ausgangslage & Engpass |  |
| `body[1].p` | Two small Keras networks on the Bank Customer Churn dataset of 10,000 customers: a classifier for `Exited` and a regressor for `EstimatedSalary`. Both notebooks drop the identifier columns, label-encode `Gender`, one-hot encode `Geography`, split 80/20 with `random_state=42` and standardise the features. Both models are `Dense(64) → Dense(32)` with early stopping (patience 10, best weights restored), and each is served in its own Streamlit app. | Zwei kleine Keras-Netze auf dem Bank-Customer-Churn-Datensatz mit 10.000 Kunden: ein Klassifikator für `Exited` und ein Regressor für `EstimatedSalary`. Beide Notebooks entfernen die ID-Spalten, kodieren `Gender` per Label-Encoding und `Geography` per One-Hot-Encoding, teilen die Daten 80/20 mit `random_state=42` und standardisieren die Features. Beide Modelle sind `Dense(64) → Dense(32)` mit Early Stopping (Patience 10, beste Gewichte werden wiederhergestellt); jedes läuft in einer eigenen Streamlit-App. |  |
| `body[2].p` | The reported results were about 86% validation accuracy for churn and a test MAE of 50,458 for salary. On their own, neither number says whether the model learned anything. | Die gemeldeten Ergebnisse: rund 86 % Validierungsgenauigkeit für Churn und ein Test-MAE von 50.458 für das Gehalt. Für sich genommen sagt keine der beiden Zahlen, ob das Modell überhaupt etwas gelernt hat. |  |
| `body[3].h` | Investigation & root cause | Analyse & Ursache |  |
| `body[4].p` | The check is the same for both models: what does the simplest possible predictor score on the same test split? Re-created with scikit-learn's dummy estimators and the notebooks' split (`random_state=42`, 2,000 test rows): | Der Test ist für beide Modelle derselbe: Was erreicht der einfachste denkbare Prädiktor auf demselben Test-Split? Nachgebaut mit den Dummy-Schätzern von scikit-learn und dem Split der Notebooks (`random_state=42`, 2.000 Testzeilen): |  |
| `body[6].list[0]` | **Churn:** 393 of the 2,000 test customers left, so predicting “stays” for everyone already scores **80.4%**. The network's 86% is a real gain of about 6 points, but much smaller than the headline suggests. | **Churn:** 393 der 2.000 Testkunden sind abgewandert. Wer für alle „bleibt“ vorhersagt, erreicht bereits **80,4 %**. Die 86 % des Netzes sind ein echter Gewinn von rund 6 Prozentpunkten – aber deutlich weniger, als die Zahl allein vermuten lässt. |  |
| `body[6].list[1]` | **Salary:** always predicting the training mean gives a test MAE of **49,781**. The network's 50,458 is slightly worse than that constant. | **Gehalt:** Immer den Mittelwert des Trainingssets vorherzusagen ergibt einen Test-MAE von **49.781**. Die 50.458 des Netzes liegen sogar leicht darüber. |  |
| `body[7].p` | The salary result has a clear cause in the data. `EstimatedSalary` is spread almost evenly between 11.58 and 199,992: its deciles sit about 20,000 apart. For an even spread over a 200,000-wide range, the average distance from the middle is 50,000, which is almost exactly the model's error. The training log agrees: over the last epochs, training and validation MAE stay flat at about 49,400 and 50,460. The features carry almost no information about salary, so the network can do little better than a constant. | Das Gehaltsergebnis hat eine klare Ursache in den Daten. `EstimatedSalary` ist nahezu gleichmäßig zwischen 11,58 und 199.992 verteilt: Die Dezile liegen jeweils rund 20.000 auseinander. Bei einer Gleichverteilung über eine Spanne von 200.000 beträgt der mittlere Abstand zur Mitte 50.000 – fast genau der Fehler des Modells. Das Trainingslog bestätigt das: In den letzten Epochen bleiben Trainings- und Validierungs-MAE flach bei etwa 49.400 und 50.460. Die Features enthalten kaum Information über das Gehalt, also kann das Netz kaum mehr leisten als eine Konstante. |  |
| `body[8].h` | Fix & trade-offs | Lösung & Abwägungen |  |
| `body[9].p` | What worked: | Was funktioniert hat: |  |
| `body[10].list[0]` | **Shipping the preprocessors with the models.** The fitted encoders and scaler are pickled next to each `.h5` file, so the apps transform user input exactly like the training data. That removes a common source of train/serve skew. | **Preprocessing mit dem Modell ausliefern.** Die angepassten Encoder und der Scaler liegen als Pickle neben jeder `.h5`-Datei, sodass die Apps Eingaben exakt wie die Trainingsdaten transformieren. Das beseitigt eine häufige Ursache für Training-Serving-Skew. |  |
| `body[10].list[1]` | **Early stopping with restored weights.** Training stops after 10 epochs without improvement and keeps the best epoch, not the last. | **Early Stopping mit wiederhergestellten Gewichten.** Das Training stoppt nach 10 Epochen ohne Verbesserung und behält die beste Epoche, nicht die letzte. |  |
| `body[10].list[2]` | **Pinning Python 3.11.** TensorFlow 2.15 doesn't install on newer versions, so the pin prevents a broken setup. | **Python 3.11 festgeschrieben.** TensorFlow 2.15 lässt sich auf neueren Versionen nicht installieren; die feste Version verhindert ein kaputtes Setup. |  |
| `body[11].p` | What didn't, and the trade-offs: | Was nicht funktioniert hat – und die Abwägungen: |  |
| `body[12].list[0]` | **The salary model can't be fixed by tuning.** More layers or epochs won't find a signal that isn't in the features. The options are to report it as a negative result, which the README does, or to predict a target the features actually explain. | **Das Gehaltsmodell lässt sich nicht durch Tuning retten.** Mehr Schichten oder Epochen finden kein Signal, das in den Features nicht steckt. Die Optionen: es als negatives Ergebnis berichten, wie es die README tut, oder eine Zielgröße wählen, die die Features tatsächlich erklären. |  |
| `body[12].list[1]` | **Accuracy is the wrong headline for churn.** With a 20% positive class, the useful numbers are precision and recall for churners, or ROC-AUC. These haven't been measured yet; they are the next thing to add. | **Accuracy ist für Churn die falsche Kennzahl.** Bei 20 % positiver Klasse zählen Precision und Recall für abwandernde Kunden oder ROC-AUC. Diese Werte sind noch nicht gemessen; sie sind der nächste Schritt. |  |
| `body[13].note` | Lesson: report every metric next to its baseline. It takes four lines of code and puts both results in context immediately. | Fazit: Jede Kennzahl gehört neben ihre Baseline. Das kostet vier Zeilen Code und ordnet beide Ergebnisse sofort ein. |  |
| `body[14].p` | Code: [ANN-Churn-Classifier on GitHub](https://github.com/md-zaid-10/ANN-Churn-Classifier) | Code: [ANN-Churn-Classifier auf GitHub](https://github.com/md-zaid-10/ANN-Churn-Classifier) |  |

### `movie-recommender-silent-bugs`

| Field | English | German | Note |
| --- | --- | --- | --- |
| `title` | Post-mortem: three silent bugs in a movie recommender | Post-Mortem: drei stille Fehler in einem Filmempfehlungssystem |  |
| `summary` | A merge that invented rows, a stemmer that never reached the model, and a 185 MB matrix that blocks free hosting. None of them raised an error. How each one shows up, and what fixing it costs. | Ein Merge, der Zeilen erfindet, ein Stemmer, der nie beim Modell ankommt, und eine 185-MB-Matrix, die kostenloses Hosting verhindert. Keiner der Fehler wirft eine Exception. Woran man sie erkennt und was die Behebung jeweils kostet. |  |
| `tags` | Post-mortem, Recommender systems, pandas, scikit-learn | Post-Mortem, Empfehlungssysteme, pandas, scikit-learn |  |
| `body[0].h` | Context & bottleneck | Ausgangslage & Engpass |  |
| `body[1].p` | A content-based recommender on the TMDB 5000 dataset. Each film gets one tag string built from its overview, genres, keywords, top three cast members and director. `CountVectorizer(max_features=5000, stop_words='english')` turns the tags into vectors, cosine similarity between all pairs gives the five nearest films for any title, and a Streamlit app loads the pickled film list and similarity matrix. | Ein inhaltsbasiertes Empfehlungssystem auf dem Datensatz TMDB 5000. Jeder Film erhält einen Tag-String aus Handlung, Genres, Keywords, den drei Hauptdarstellern und der Regie. `CountVectorizer(max_features=5000, stop_words='english')` wandelt die Tags in Vektoren um, die Kosinus-Ähnlichkeit zwischen allen Paaren liefert zu jedem Titel die fünf ähnlichsten Filme, und eine Streamlit-App lädt die gespeicherte Filmliste und die Ähnlichkeitsmatrix. |  |
| `body[2].p` | The recommendations look plausible: pick “Batman Begins” and you get other Batman and superhero films. That is the problem. None of the bugs below raises an error or produces an obviously wrong result. | Die Empfehlungen wirken plausibel: Zu „Batman Begins“ kommen andere Batman- und Superheldenfilme. Genau das ist das Problem – keiner der folgenden Fehler wirft eine Exception oder liefert ein offensichtlich falsches Ergebnis. |  |
| `body[3].h` | Investigation & root cause | Analyse & Ursache |  |
| `body[4].p` | Each bug shows up in a number or a cell order the notebook already displays: | Jeder Fehler steckt in einer Zahl oder einer Zellreihenfolge, die das Notebook bereits zeigt: |  |
| `body[5].list[0]` | **The merge creates rows that shouldn't exist.** `tmdb_5000_movies.csv` has 4,803 films, but merging it with the credits file on `title` returns 4,809 rows. Three titles appear twice: “The Host”, “Batman” and “Out of the Blue”. A merge on a non-unique key pairs each copy with both credit rows, so each title becomes four rows, and two of them combine one film's plot with the other film's cast and director. Dropping the three films without an overview leaves 4,806 rows, the mismatched pairs included. The app then looks films up by title and always takes the first match. | **Der Merge erzeugt Zeilen, die es nicht geben dürfte.** `tmdb_5000_movies.csv` enthält 4.803 Filme, der Merge mit der Credits-Datei über `title` liefert aber 4.809 Zeilen. Drei Titel kommen doppelt vor: „The Host“, „Batman“ und „Out of the Blue“. Ein Merge über einen nicht eindeutigen Schlüssel kombiniert jede Kopie mit beiden Credit-Zeilen; aus jedem Titel werden vier Zeilen, und zwei davon verbinden die Handlung des einen Films mit Besetzung und Regie des anderen. Nach dem Entfernen der drei Filme ohne Handlungstext bleiben 4.806 Zeilen – die falschen Paare eingeschlossen. Die App sucht Filme anschließend über den Titel und nimmt immer den ersten Treffer. |  |
| `body[5].list[1]` | **The stemmer never reaches the model.** The vectors are built first; the Porter stemmer runs on the tags afterwards, and `CountVectorizer` is never re-run. “love”, “loved” and “loving” stay three separate features. | **Der Stemmer kommt nie beim Modell an.** Die Vektoren werden zuerst gebaut; der Porter-Stemmer läuft erst danach über die Tags, und `CountVectorizer` wird nicht erneut ausgeführt. „love“, „loved“ und „loving“ bleiben drei getrennte Features. |  |
| `body[7].list[0]` | **The artefact outgrows the hosting.** A 4,806 × 4,806 matrix of 64-bit floats is 184.8 MB. That is over GitHub's 100 MB file limit, so `similarity.pkl` is git-ignored and has to be generated locally, and it is too large for most free hosting tiers. A deployment would have to rebuild it at start-up or download it from external storage. | **Das Artefakt sprengt das Hosting.** Eine 4.806 × 4.806-Matrix aus 64-Bit-Floats belegt 184,8 MB. Das liegt über GitHubs Dateigrenze von 100 MB, daher steht `similarity.pkl` in der `.gitignore` und muss lokal erzeugt werden – und für die meisten kostenlosen Hosting-Angebote ist die Datei zu groß. Ein Deployment müsste sie beim Start neu berechnen oder aus externem Speicher laden. |  |
| `body[8].h` | Fix & trade-offs | Lösung & Abwägungen |  |
| `body[9].p` | What worked from the start: | Was von Anfang an funktioniert hat: |  |
| `body[10].list[0]` | **Names as single tokens.** `Sam Worthington` becomes `SamWorthington`, so two actors who share a first name don't count as a match. | **Namen als einzelne Tokens.** Aus `Sam Worthington` wird `SamWorthington`, damit zwei Schauspieler mit demselben Vornamen nicht als Treffer zählen. |  |
| `body[10].list[1]` | **Precompute, then look up.** A request only sorts one precomputed row instead of computing similarities on the spot. | **Vorberechnen, dann nachschlagen.** Eine Anfrage sortiert nur eine vorberechnete Zeile, statt Ähnlichkeiten live zu berechnen. |  |
| `body[11].p` | Still open, with the cost of each fix: | Noch offen – mit den Kosten der jeweiligen Lösung: |  |
| `body[12].list[0]` | **Merge on the TMDB id instead of the title.** Both files carry it, so the invented rows disappear. The app then needs the id or the release year to tell films with the same name apart. | **Über die TMDB-ID statt über den Titel mergen.** Beide Dateien enthalten sie, die erfundenen Zeilen verschwinden. Die App braucht dann die ID oder das Erscheinungsjahr, um gleichnamige Filme zu unterscheiden. |  |
| `body[12].list[1]` | **Re-run the vectorizer after stemming.** One line of code, but it changes the vocabulary and therefore every recommendation, so the results need a fresh review. | **Den Vectorizer nach dem Stemming erneut ausführen.** Eine Zeile Code, die aber das Vokabular und damit jede Empfehlung verändert – die Ergebnisse müssen danach neu geprüft werden. |  |
| `body[12].list[2]` | **Store only the nearest neighbours.** The 5 closest films per movie as 32-bit indices take about 96 KB (4,806 × 5 × 4 bytes) instead of 185 MB. The price is flexibility: showing 10 recommendations or changing the similarity measure means recomputing. | **Nur die nächsten Nachbarn speichern.** Die 5 ähnlichsten Filme pro Film als 32-Bit-Indizes belegen rund 96 KB (4.806 × 5 × 4 Byte) statt 185 MB. Der Preis ist Flexibilität: 10 Empfehlungen anzeigen oder das Ähnlichkeitsmaß ändern heißt neu berechnen. |  |
| `body[13].note` | Lesson: silent bugs live in the numbers nobody checks. Comparing row counts before and after every merge, and file sizes before every commit, catches all three of these in seconds. | Fazit: Stille Fehler stecken in den Zahlen, die niemand prüft. Zeilenzahlen vor und nach jedem Merge und Dateigrößen vor jedem Commit zu vergleichen, deckt alle drei in Sekunden auf. |  |
| `body[14].p` | Code: [Movie-Recommender-ML-Project on GitHub](https://github.com/md-zaid-10/Movie-Recommender-ML-Project) | Code: [Movie-Recommender-ML-Project auf GitHub](https://github.com/md-zaid-10/Movie-Recommender-ML-Project) |  |

### `hamlet-lstm-overfitting`

| Field | English | German | Note |
| --- | --- | --- | --- |
| `title` | Post-mortem: an LSTM that memorised Hamlet | Post-Mortem: ein LSTM, das „Hamlet“ auswendig gelernt hat |  |
| `summary` | 46% training accuracy, 5% validation accuracy, and a validation loss worse than guessing uniformly. Reading the gap, the early-stopping callback that was never connected, and what the deployed demo still does well. | 46 % Trainingsgenauigkeit, 5 % Validierungsgenauigkeit und ein Validierungs-Loss, der schlechter ist als gleichverteiltes Raten. Wie sich die Lücke lesen lässt, warum Early Stopping nie aktiv war und was die Demo trotzdem gut kann. |  |
| `tags` | Post-mortem, LSTM, TensorFlow, Overfitting | Post-Mortem, LSTM, TensorFlow, Overfitting |  |
| `body[0].h` | Context & bottleneck | Ausgangslage & Engpass |  |
| `body[1].p` | HamletGPT is a next-word model trained on a single text: Shakespeare's “Hamlet” from the NLTK Gutenberg corpus, about 30,000 words. The Keras tokenizer finds 4,818 distinct words. Every line becomes a set of n-gram prefixes, pre-padded to 14 tokens; the first 13 are the input and the last one is the target. The model is a 100-dimensional embedding, two stacked LSTMs (150 and 100 units) with dropout 0.2, and a softmax over 4,818 words: 1,219,418 parameters. It runs as a Streamlit app. | HamletGPT ist ein Modell zur Wortvorhersage, trainiert auf einem einzigen Text: Shakespeares „Hamlet“ aus dem NLTK-Gutenberg-Korpus, rund 30.000 Wörter. Der Keras-Tokenizer findet 4.818 verschiedene Wörter. Jede Zeile wird zu einer Reihe von N-Gramm-Präfixen, vorne auf 14 Tokens aufgefüllt; die ersten 13 sind die Eingabe, das letzte ist das Ziel. Das Modell besteht aus einem 100-dimensionalen Embedding, zwei gestapelten LSTMs (150 und 100 Units) mit Dropout 0,2 und einem Softmax über 4.818 Wörter: 1.219.418 Parameter. Es läuft als Streamlit-App. |  |
| `body[2].p` | After 50 epochs the training accuracy reached about 46%; the validation accuracy stayed around 5%. | Nach 50 Epochen lag die Trainingsgenauigkeit bei rund 46 %, die Validierungsgenauigkeit bei etwa 5 %. |  |
| `body[3].h` | Investigation & root cause | Analyse & Ursache |  |
| `body[4].p` | The epoch log shows the problem more clearly than the final accuracy. Over the last epochs the training loss keeps falling, from 2.63 to 2.45, while the validation loss keeps rising, from 11.27 to 11.70. The model improves on the sequences it has seen and gets worse on everything else. | Das Epochen-Log zeigt das Problem deutlicher als die Endgenauigkeit. In den letzten Epochen sinkt der Trainings-Loss weiter von 2,63 auf 2,45, während der Validierungs-Loss von 11,27 auf 11,70 steigt. Das Modell wird auf bekannten Sequenzen besser und auf allem anderen schlechter. |  |
| `body[5].p` | A reference point shows how far off that is. A model that spreads its probability evenly over all 4,818 words has a cross-entropy of ln 4818 ≈ 8.48. A validation loss of 11.7 is worse than that: on unseen text the model is not just wrong, it is confidently wrong. | Ein Referenzwert zeigt, wie weit das danebenliegt. Ein Modell, das seine Wahrscheinlichkeit gleichmäßig auf alle 4.818 Wörter verteilt, hat eine Kreuzentropie von ln 4818 ≈ 8,48. Ein Validierungs-Loss von 11,7 liegt darüber: Auf ungesehenem Text liegt das Modell nicht nur falsch, es ist sich dabei auch noch sicher. |  |
| `body[6].p` | Three causes: | Drei Ursachen: |  |
| `body[7].list[0]` | **Too many parameters for the data.** 644 batches of 32 per epoch means about 20,600 training sequences for 1.2 million parameters, roughly 60 parameters per example. | **Zu viele Parameter für zu wenig Daten.** 644 Batches à 32 pro Epoche ergeben rund 20.600 Trainingssequenzen für 1,2 Millionen Parameter – etwa 60 Parameter pro Beispiel. |  |
| `body[7].list[1]` | **Early stopping was never applied.** The notebook defines an `EarlyStopping` callback, but `model.fit()` never receives it. All 50 epochs ran, and the saved model comes from the final epoch, after the validation loss had been rising. | **Early Stopping war nie aktiv.** Das Notebook definiert einen `EarlyStopping`-Callback, übergibt ihn aber nie an `model.fit()`. Alle 50 Epochen liefen durch, und das gespeicherte Modell stammt aus der letzten Epoche, nachdem der Validierungs-Loss bereits gestiegen war. |  |
| `body[7].list[2]` | **The split isn't reproducible.** `train_test_split` runs without a `random_state`, so every rerun evaluates on a different 20%. | **Der Split ist nicht reproduzierbar.** `train_test_split` läuft ohne `random_state`, jede Wiederholung evaluiert also auf anderen 20 %. |  |
| `body[9].h` | Fix & trade-offs | Lösung & Abwägungen |  |
| `body[10].p` | What worked is the delivery. The app runs on Streamlit Community Cloud with `tensorflow-cpu` on Python 3.11, which keeps the install small enough for the free tier. It shows the top-k candidates with their probabilities and a temperature control for generation, and its output does sound like Shakespeare, because “Hamlet” is exactly what the model memorised. Asked to continue “To be or not to be”, it suggests “considered”. | Funktioniert hat die Auslieferung. Die App läuft auf Streamlit Community Cloud mit `tensorflow-cpu` unter Python 3.11; das hält die Installation klein genug für die kostenlose Stufe. Sie zeigt die Top-k-Kandidaten mit Wahrscheinlichkeiten und einen Temperatur-Regler für die Textgenerierung, und die Ausgaben klingen tatsächlich nach Shakespeare – denn genau „Hamlet“ hat das Modell auswendig gelernt. Auf „To be or not to be“ schlägt es „considered“ vor. |  |
| `body[11].p` | Not fixed yet, with the trade-off of each step: | Noch nicht behoben – mit der Abwägung zu jedem Schritt: |  |
| `body[12].list[0]` | **Connect early stopping** with a patience of 3–5. Free, and it keeps the weights from before the validation loss climbs, but it only limits the damage; it adds no data. | **Early Stopping anschließen**, mit einer Patience von 3–5. Kostet nichts und behält die Gewichte von vor dem Anstieg des Validierungs-Loss, begrenzt aber nur den Schaden; mehr Daten bringt es nicht. |  |
| `body[12].list[1]` | **Train on more text**, for example all of Shakespeare's plays. This addresses the root cause; the cost is a larger vocabulary, a bigger output layer and longer training. | **Auf mehr Text trainieren**, etwa auf allen Stücken Shakespeares. Das behebt die eigentliche Ursache; der Preis sind ein größeres Vokabular, eine größere Ausgabeschicht und längeres Training. |  |
| `body[12].list[2]` | **More dropout or other regularisation.** Quick to try, but with one play as training data it can only slow memorisation down. | **Mehr Dropout oder andere Regularisierung.** Schnell ausprobiert, kann bei einem einzigen Stück als Trainingsdaten das Auswendiglernen aber nur verlangsamen. |  |
| `body[13].note` | The deployed model is still the overfitted one. The README reports the 5% validation accuracy right next to the demo link, so the limitation is visible instead of hidden. | Das ausgelieferte Modell ist weiterhin das überangepasste. Die README nennt die 5 % Validierungsgenauigkeit direkt neben dem Demo-Link – die Einschränkung ist sichtbar statt versteckt. |  |
| `body[14].p` | Code: [HamletGPT-Next-Word-Prediction on GitHub](https://github.com/md-zaid-10/HamletGPT-Next-Word-Prediction) | Code: [HamletGPT-Next-Word-Prediction auf GitHub](https://github.com/md-zaid-10/HamletGPT-Next-Word-Prediction) |  |
