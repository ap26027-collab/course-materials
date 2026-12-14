# Εβδομάδα 4 · Οδηγός εργαστηρίου, βήμα βήμα

**Τρίτη 15 Δεκεμβρίου** · **Εργαστήριο:** `week4_lab.ipynb` · **Το AI γράφει κώδικα μόνο στο Μέρος B, από tests που γράψατε εσείς πρώτα· αλλού μόνο εξηγεί** · **Άσκηση:** `week04/` στο `ex-<username>`

| Μέρος | Χρόνος | AI | Πού |
|---|---|---|---|
| **A** Γρήγορος έλεγχος, αλλαγή κώδικα, λάθη και αρχεία | 60′ | Όχι | Χαρτί, notebook, `ex-<username>` |
| **B** Τα δικά σας tests, ο κώδικας του AI | 25′ | Γράφει, με AI log | Notebook |
| **C** Ομάδα: εγγραφές σε αρχείο CSV και το πρώτο σας merge conflict | 65′ | Μόνο εξηγεί (tutor), με AI log | `team-<όνομα>` |

## Πριν ξεκινήσετε

1. Κατεβάστε το [`week4_lab.ipynb`](week4_lab.ipynb) (**Download raw file**) στον φάκελο εργαστηρίων σας και ανοίξτε το (**Select Kernel › Python 3.14**).
2. `ex-<username>` και `team-<όνομα>`: **Sync** (pull).

## Μέρος A · Χωρίς AI (60′)

**A0, αν δεν έχετε ακόμα κώδικα εβδομάδας 3** (προθεσμία Τετάρτη): ανοίξτε το `week02/exercises.py`· ο διδάσκων σας δίνει κανόνα για μία από εκείνες τις συναρτήσεις.

| Ενότητα | Τι κάνετε | Πώς ξέρετε ότι τελειώσατε |
|---|---|---|
| **Γρήγορος έλεγχος** (10′) | Φύλλο με τρεις ερωτήσεις, σε χαρτί. Χωρίς βαθμό. | Το παραδώσατε |
| **A0** Αλλαγή κώδικα (10′) | Στο **δικό σας** `week03/exercises.py`, αλλάξτε μία συνάρτηση για τον νέο κανόνα που σας δίνει ο διδάσκων + ένα `assert`. | Το `assert` περνάει |
| **A1** Προβλέψεις P1–P6 | Μερικά κελιά σταματούν με λάθος: προβλέψτε **ποιο** λάθος. | Έξι προβλέψεις + «γιατί» |
| **A2** F1–F3 | Λάθη (`raise`), μέτρηση λέξεων σε αρχείο, προσθήκη γραμμής σε αρχείο. | Κάθε κελί ελέγχου τυπώνει `FN passed` |

## Μέρος B · Τα δικά σας tests, ο κώδικας του AI (25′)

Το **μόνο** σημείο σήμερα όπου το AI γράφει κώδικα.

1. **Γράψτε πρώτα τα tests** στο κελί των tests: τα δύο που υπάρχουν και **τουλάχιστον δύο δικά σας** (λάθος πλήθος μερών στη γραμμή, αρνητικά kWh). Τρέξτε: `NameError`, αναμενόμενο.
2. **Ζητήστε από το AI** τη συνάρτηση: επικολλήστε το docstring και τα tests σας με «Write parse_reading so that these tests pass».
3. **Επικολλήστε τον κώδικά του** στο κελί κώδικα, τρέξτε, μετά ξανά τα tests.
4. **Διαβάστε κάθε γραμμή.** Τι δεν ελέγχουν τα tests σας; Προσθέστε ένα test γι' αυτό.
5. **AI log:** τι έγραψε το AI, ποιο test σας έπιασε τι, τι αλλάξατε.

## Μέρος C · Ομάδα: εγγραφές σε CSV, και το πρώτο merge conflict (65′)

**Δεν χρειάζεται να έχετε τελειώσει την εβδομάδα 3.** Τα αρχεία αυτής της εβδομάδας (`data/records.csv`, `app/storage.py`, νέα tests) δεν αγγίζουν της εβδομάδας 3. Η εβδομάδα 3 παραδίδεται κανονικά έως Τετάρτη 16/12.

**AI στο Μέρος C: μόνο εξηγεί.** Τη συνάρτηση τη γράφετε εσείς· το AI μπορεί να εξηγήσει ένα λάθος ή μια γραμμή, ή να προτείνει ένα test που λείπει. Το AI γράφει ομαδικό κώδικα από την εβδομάδα 5.

Κεφαλίδες (`header`) του `data/records.csv`: room booking `room,day,start,end` · library `title,member,days_kept` · energy `building,month,kwh` · cafeteria `item,quantity,price` · airline `flight,to,seats,booked` · child benefit `applicant,children,income,status`.

**C1 · Προετοιμασία (μαζί, 10′):** ένα μέλος ανοίγει pull request με το `data/records.csv` (οι εγγραφές του `SAMPLE`) και ένα `app/storage.py` που έχει μόνο `import csv` και ένα docstring. Review, merge, και **όλοι Sync**.

**C2 · Κάθε μέλος, στο δικό του branch:**

| Μέλος | Συνάρτηση στο `app/storage.py` | Tests |
|---|---|---|
| 1 | `load_records(path)` | `tests/test_load.py` |
| 2 | `save_records(records, path)` | `tests/test_save.py` |

1. `main` → **Sync** → νέο branch, π.χ. `add-load-records`. Ποτέ commit στο `main` του team repo.
2. **Ο σκελετός:** στο **τέλος** του `app/storage.py` γράψτε **μόνο** την πρώτη γραμμή της συνάρτησης, το docstring και `...` ως σώμα.
3. **Τα tests:** **τουλάχιστον 3** με `tmp_path` (δείτε το παράδειγμα στο notebook), ένα με χαλασμένη γραμμή.
4. `python -m pytest -v` → τα tests σας **αποτυγχάνουν** (ο σκελετός επιστρέφει `None`). Αναμενόμενο.
5. **Commit 1 = σκελετός + tests μαζί** (π.χ. `Add tests for load_records`) → **Publish Branch**. **Όχι pull request ακόμα.**
6. **Ο κώδικας:** αντικαταστήστε το `...`. Τον γράφετε **εσείς**· το AI μόνο εξηγεί.
7. `python -m pytest -v` → πράσινα → **Commit 2 = ο κώδικας** (π.χ. `Implement load_records`) → Sync. **Τώρα** pull request: περιγραφή (τι κάνει, πώς το ελέγξατε: π.χ. `4 passed`) και AI log (τι ρωτήσατε, ή «κανένα»).
8. **Review:** ο/η συνεργάτης αλλάζει στο branch σας, τρέχει `python -m pytest -v` και γράφει (α) την τελευταία γραμμή του pytest και (β) ένα συγκεκριμένο σημείο. Όχι σκέτο «LGTM». Μετά **Approve** και merge με **Create a merge commit**, **όχι** «Squash and merge»: το squash ενώνει τα δύο commits σε ένα και χάνεται η σειρά tests → κώδικας που βαθμολογείται.

**C3 · Το merge conflict (το δεύτερο pull request)**

Το πρώτο pull request γίνεται merge κανονικά. Το δεύτερο θα δείξει **«This branch has conflicts that must be resolved»**. Ο/η συγγραφέας του:

1. Στο τερματικό, στο branch σας: `git fetch origin` και μετά `git merge origin/main`
2. Στο VS Code, στο `app/storage.py`, πατήστε **Accept Both Changes**· σβήστε ό,τι γραμμή `<<<<<<<`, `=======`, `>>>>>>>` έμεινε.
3. `python -m pytest -v`: **όλα** τα tests, και του/της συνεργάτη, πράσινα.
4. Commit → Sync Changes. Το pull request ενημερώνεται· νέο review και merge.

Ένα conflict δεν είναι λάθος: το Git ζητά από έναν άνθρωπο να αποφασίσει.

**Ομαδικό παραδοτέο (3%), έως Δευτέρα 21 Δεκεμβρίου 23:59:** `data/records.csv` και `app/storage.py` στο `main`· μία συνάρτηση ανά μέλος με 3+ tests πριν από τον κώδικα (commit 1: σκελετός + tests, commit 2: κώδικας, merge χωρίς squash)· ένα conflict λυμένο· σε κάθε pull request περιγραφή, AI log και review με τη γραμμή του pytest και ένα συγκεκριμένο σημείο.

## Η άσκηση της εβδομάδας (ατομική, 4%)

1. `ex-<username>` → **Sync**. Νέος φάκελος `week04/`.
2. Ασκήσεις 1–5 στο `week04/exercises.py`. Άσκηση 6: πρώτα το `c_to_f` στο `week04/units.py`, μετά το `convert_all`.
3. **Άσκηση 7:** το `week04/ai_code.py` σκάει σε πραγματικά αρχεία. Tests με `tmp_path` στο `week04/test_ai_code.py`, μετά διόρθωση.
4. `python -m pytest tests/test_week04.py -v` → Commit → Sync Changes.

**Προθεσμία: Δευτέρα 21 Δεκεμβρίου, 23:59.** Το AI μπορεί να εξηγήσει, όχι να γράψει.
