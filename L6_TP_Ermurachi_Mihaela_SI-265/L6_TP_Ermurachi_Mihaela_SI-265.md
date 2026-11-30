# Laboratorul 6. GitHub, pas cu pas

**Disciplina:** Tehnici de programare (UTM, FCIM)

| | |
|---|---|
| **Nume complet** | Ermurachi Mihaela |
| **Grupa** | SI-265 |
| **Username GitHub** | `<username-ul-tău>` |
| **Depozit exercițiu 1** | https://github.com/`<username-ul-tău>`/exercitiu-git |
| **Depozit exercițiu 2** | https://github.com/`<username-ul-tău>`/exercitiu-2 |

---

## Schema logică a algoritmului de lucru cu git

Fluxul pe care l-am urmat la fiecare sesiune de lucru, de la `git pull` până la `git push`:

```mermaid
flowchart TD
    A(["Start: încep lucrul la proiect"]) --> B["git pull: aduc schimbările de pe GitHub"]
    B --> C["Editez fișierele în editor"]
    C --> D["git status și git diff: văd ce s-a schimbat"]
    D --> E{"Schimbarea este corectă?"}
    E -- "nu" --> F["git restore fișier: revin la ultimul commit"]
    F --> C
    E -- "da" --> G["git add fișier: pun fișierul în fotografie"]
    G --> H["git commit -m mesaj: fac fotografia"]
    H --> I["git push: trimit commit-urile pe GitHub"]
    I --> J{"Push respins: rejected, fetch first?"}
    J -- "da" --> B
    J -- "nu" --> K(["Stop: calculatorul și GitHub sunt la fel"])
```

Cele patru locuri prin care trece un fișier:

```mermaid
flowchart LR
    W["Folderul de lucru (calculator)"] -- "git add" --> S["Zona de pregătire (staging)"]
    S -- "git commit" --> L["Depozitul local (istoria)"]
    L -- "git push" --> G["GitHub (origin)"]
    G -- "git pull" --> W
    G -- "git clone (prima dată)" --> W
```

---

## Ce am exersat la fiecare pas

| Pas | Ce am exersat |
|---|---|
| **A1. Contul GitHub** | Am creat contul (sau m-am autentificat în cel existent), am ales un username profesional și am notat că GitHub poate cere autentificare în doi pași (2FA), pe care o activez cu o aplicație de autentificare. |
| **A2. Git pe calculator** | Am verificat versiunea cu `git --version` și m-am prezentat o singură dată cu `git config --global` (nume, e-mail identic cu cel din GitHub, ramura `main`, `pull.rebase false`), apoi am verificat setările cu `git config --global --list`. |
| **A3. Primul depozit pe GitHub** | Am creat în browser depozitul public `exercitiu-git`, cu fișierul README.md bifat. |
| **A4. `git clone`** | Am adus depozitul pe calculator cu `git clone` și am lucrat din interiorul folderului `exercitiu-git`, fiindcă git știe despre ce depozit vorbesc doar de acolo. |
| **A5. `status`, `add`, `commit`** | Am creat `salut.py` din editor, am văzut fișierul „Untracked” cu `git status`, l-am pus în fotografie cu `git add` și am făcut commit-ul „Adaug salut.py”. |
| **A6. `git push`** | Am trimis commit-ul pe GitHub și m-am autentificat prima dată; am verificat în browser că `salut.py` a apărut în depozit. |
| **A7. `git pull`** | Am editat README.md direct pe GitHub, apoi am adus schimbarea pe calculator cu `git pull` (Fast-forward). Regula: înainte de lucru `git pull`, după lucru `git push`. |
| **A8. `.gitignore`** | Am creat mediul virtual `.venv`, am văzut cu `git status --short` că git îl observă, apoi l-am exclus prin `.gitignore` (`.venv/` și `__pycache__/`) și am trimis regula pe GitHub. |
| **A9. `git log` și `git diff`** | Am citit istoria cu `git log --oneline`, am văzut o schimbare înainte de commit cu `git diff` (rândurile cu `+` sunt adăugate) și am anulat-o cu `git restore salut.py`. |
| **A10. Al doilea depozit, de pe calculator** | Am pornit invers: `git init` local, README.md, primul commit, apoi am creat `exercitiu-2` pe GitHub (fără README) și l-am legat cu `git remote add origin`, `git branch -M main` și `git push -u origin main`. |

*(A11 și A12: verificarea finală a celor două depozite în browser și tabelul de erori, folosit când a fost cazul.)*

---

## Istoria commit-urilor din `exercitiu-git`

Ieșirea comenzii `git log --oneline`, copiată din terminalul meu:

```
<lipește aici rezultatul comenzii git log --oneline>
```

---

## Explicații scurte ale comenzilor de bază

- **`git add`** pune fișierul în zona de pregătire: alege ce intră în următoarea fotografie.
- **`git commit -m "..."`** face fotografia proiectului la acel moment, cu un mesaj care spune ce s-a schimbat.
- **`git push`** trimite commit-urile de pe calculator pe GitHub (`origin`).
- **`git pull`** aduce pe calculator ce s-a schimbat pe GitHub; dacă push-ul e respins („fetch first”), fac întâi `git pull`, apoi `git push`.
- **`git diff`** arată ce s-a schimbat în fișiere înainte de commit; **`git restore`** întoarce fișierul la ultimul commit.
- **`.gitignore`** listează ce nu trebuie urmărit de git (de exemplu `.venv/`, cu mii de fișiere care nu au ce căuta în depozit).
- **`git push -u origin main`** leagă ramura locală de cea de pe GitHub o singură dată; după aceea ajunge `git push`.

---

## Surse și ajutor folosit

Am urmat fișa de laborator. Pentru pregătirea structurii acestui raport și a unui script Python care rulează în ordine comenzile git din pașii A2–A10 am folosit asistența unui model AI (Claude); scriptul l-am rulat eu, pe calculatorul meu, iar pașii din browser (crearea depozitelor, editarea README.md, autentificarea) i-am făcut eu. `<modifică această propoziție dacă lucrurile au stat altfel>`

---

## Predare

- Depozit privat: https://github.com/`<username-ul-tău>`/TP_Ermurachi_Mihaela_SI-265 (colaborator adăugat: `cristiangonceari-dotcom`)
- Ultimul commit trimis: `<codul scurt, din git rev-parse --short HEAD>`
