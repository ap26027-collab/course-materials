# Εβδομάδα 4 · Ομαδική εργασία (3%), προθεσμία Δευτέρα 21 Δεκεμβρίου, 23:59

**Ιδέα:** μέχρι τώρα οι εγγραφές σας ήταν μέσα στον κώδικα (`app/records.py`). Τα πραγματικά προγράμματα τις διαβάζουν από **αρχείο**. Αυτή την εβδομάδα τις μεταφέρετε στο `data/records.csv` και γράφετε τον κώδικα που τις φορτώνει και τις αποθηκεύει, σε **ένα κοινό αρχείο**, το `app/storage.py`. Επειδή δύο άτομα γράφουν στο ίδιο σημείο του ίδιου αρχείου, θα συναντήσετε ένα **merge conflict**, επίτηδες, και θα το λύσετε.

**Δεν χρειάζεται να έχετε τελειώσει την εβδομάδα 3.** Τα αρχεία αυτής της εβδομάδας δεν αγγίζουν τα `app/filters.py`, `app/stats.py`, `app/groups.py`. Η εβδομάδα 3 παραδίδεται κανονικά έως Τετάρτη 16/12, 23:59.

**AI αυτή την εβδομάδα: μόνο εξηγεί.** Τη συνάρτησή σας τη γράφετε **εσείς**. Το AI μπορεί να εξηγήσει ένα λάθος ή μια γραμμή, ή να προτείνει ένα test που λείπει. Δεν γράφει ούτε τον κώδικα ούτε τα tests. Το AI θα γράφει ομαδικό κώδικα από τα tests σας από την εβδομάδα 5.

## Ποια συνάρτηση γράφει ο καθένας

| Μέλος | Συνάρτηση στο `app/storage.py` | Tests |
|---|---|---|
| 1 | `load_records(path)`: επιστρέφει λίστα από λεξικά, με τους αριθμούς μετατρεμμένους (`int` ή `float`)· **παραλείπει** γραμμές όπου ο αριθμός δεν μετατρέπεται | `tests/test_load.py` |
| 2 | `save_records(records, path)`: γράφει την κεφαλίδα και μία γραμμή ανά εγγραφή· επιστρέφει πόσες εγγραφές έγραψε | `tests/test_save.py` |
| 3 (αν υπάρχει) | `add_record(path, record)`: προσθέτει μία εγγραφή στο τέλος του αρχείου, χωρίς να το ξαναγράψει | `tests/test_add.py` |

Η πρώτη γραμμή (κεφαλίδα) του `data/records.csv`:

| Θέμα | Κεφαλίδα |
|---|---|
| Room booking | `room,day,start,end` |
| Library loans | `title,member,days_kept` |
| Energy use | `building,month,kwh` |
| Cafeteria | `item,quantity,price` |
| Airline | `flight,to,seats,booked` |
| Child benefit | `applicant,children,income,status` |

## Βήμα 1 · Προετοιμασία (ένα μέλος, 10′)

1. `main` → Sync → νέο branch, π.χ. `add-records-csv`.
2. Φτιάξτε το `data/records.csv`: η κεφαλίδα και οι εγγραφές του `SAMPLE` σας, μία ανά γραμμή, π.χ. για library:
   ```
   title,member,days_kept
   Dune,maria,20
   Emma,nikos,5
   Ulysses,maria,14
   ```
3. Φτιάξτε το `app/storage.py` με **μόνο**:
   ```python
   """Load and save the team's records in data/records.csv."""
   import csv
   ```
4. Commit → Publish Branch → pull request → review από το άλλο μέλος → merge → **όλοι Sync** στο `main`.

## Βήμα 2 · Η συνάρτησή σας: δύο commits, πρώτα τα tests

1. `main` → **Sync** → **νέο branch**, π.χ. `add-load-records`. Ποτέ commit στο `main` του team repo.
2. **Ο σκελετός.** Στο **τέλος** του `app/storage.py` γράψτε **μόνο** την πρώτη γραμμή, το docstring και `...`:
   ```python
   def load_records(path):
       """Return the records in the CSV file at path; skip rows whose numbers cannot be converted."""
       ...
   ```
3. **Τα tests.** Στο αρχείο tests σας γράψτε **τουλάχιστον 3**: μια κανονική περίπτωση, ένα όριο (π.χ. αρχείο μόνο με κεφαλίδα), μια χαλασμένη γραμμή. Κάθε test παίρνει `tmp_path` και φτιάχνει το δικό του μικρό αρχείο:
   ```python
   from app.storage import load_records

   def test_bad_row_is_skipped(tmp_path):
       data = tmp_path / "records.csv"
       data.write_text("title,member,days_kept\nDune,maria,20\nEmma,nikos,ten\n", encoding="utf-8")
       assert load_records(data) == [{"title": "Dune", "member": "maria", "days_kept": 20}]
   ```
4. `python -m pytest -v` → τα tests σας **αποτυγχάνουν** (ο σκελετός επιστρέφει `None`). Αυτό περιμένουμε.
5. **Commit 1 = σκελετός + tests μαζί** (π.χ. `Add tests for load_records`) → **Publish Branch** (push). **Δεν ανοίγετε pull request ακόμα.**

## Βήμα 3 · Ο κώδικας: από εσάς

6. Αντικαταστήστε το `...`. Χρήσιμα: `csv.DictReader` για διάβασμα, `csv.DictWriter` με `writeheader()` και `writerow()` για γράψιμο, `open(path, "a", ...)` για προσθήκη στο τέλος, πάντα `encoding="utf-8", newline=""`. Μετατροπή με `int()` / `float()` μέσα σε `try`/`except ValueError`.
7. `python -m pytest -v` μέχρι να γίνουν όλα πράσινα.
8. **Commit 2 = ο κώδικας** (π.χ. `Implement load_records`) → **Sync Changes** → **τώρα** pull request. Συμπληρώστε:
   - *What does this change do?* π.χ. Adds `load_records(path)` in `app/storage.py`.
   - *How did you check it works?* π.χ. `python -m pytest -v` → 4 passed· tests: κανονικό αρχείο, μόνο κεφαλίδα, χαλασμένη γραμμή.
   - *AI log:* τι ρωτήσατε το AI (π.χ. «εξήγησε αυτό το ValueError») ή «No AI used».

## Βήμα 4 · Review

Ο/η συνεργάτης αλλάζει στο branch σας, τρέχει `python -m pytest -v` και γράφει σχόλιο με:
- **(α)** την τελευταία γραμμή του pytest, π.χ. `6 passed`, και
- **(β)** ένα συγκεκριμένο σημείο: μια ερώτηση για μια γραμμή ή ένα test που λείπει.

Σκέτο «LGTM» δεν μετράει. Μετά **Approve** και merge με **Create a merge commit**, **όχι** «Squash and merge»: το squash ενώνει τα δύο commits σε ένα και χάνεται η σειρά tests → κώδικας, που βαθμολογείται.

## Βήμα 5 · Το merge conflict (το δεύτερο pull request)

Το πρώτο pull request γίνεται merge κανονικά. Το δεύτερο δείχνει **«This branch has conflicts that must be resolved»**: και οι δύο προσθέσατε γραμμές στο ίδιο σημείο του `app/storage.py`. Ο/η συγγραφέας του δεύτερου:

1. Στο τερματικό, στο branch σας: `git fetch origin` και μετά `git merge origin/main`.
2. Στο VS Code, στο `app/storage.py`, πατήστε **Accept Both Changes**. Σβήστε ό,τι γραμμή `<<<<<<<`, `=======`, `>>>>>>>` έμεινε και ελέγξτε ότι το αρχείο διαβάζεται σωστά (ένα `import csv` στην αρχή, οι δύο συναρτήσεις ολόκληρες).
3. `python -m pytest -v`: **όλα** τα tests, και του/της συνεργάτη, πράσινα.
4. Commit (το VS Code προτείνει «Merge…») → Sync Changes. Το pull request ενημερώνεται· νέο review και merge.

Ένα conflict δεν είναι λάθος: είναι το Git που ζητά από έναν άνθρωπο να αποφασίσει. Τα tests σας λένε αν η απόφαση ήταν σωστή.

## Παραδοτέο, Δευτέρα 21/12, 23:59

- `data/records.csv` και `app/storage.py` στο `main`.
- Μία συνάρτηση ανά μέλος, merged, με **3+ tests** σε **commit πριν από τον κώδικα** (commit 1: σκελετός + tests, commit 2: κώδικας, merge χωρίς squash).
- Ένα pull request όπου λύθηκε merge conflict (και οι δύο συναρτήσεις υπάρχουν, όλα τα tests πράσινα).
- Κάθε pull request με συμπληρωμένη περιγραφή και AI log.
- Κάθε μέλος έκανε ένα review με τη γραμμή του pytest και ένα συγκεκριμένο σημείο.
