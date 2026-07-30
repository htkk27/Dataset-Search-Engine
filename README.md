# 🔍 Information Retrieval & Search Engine Implementation

Αυτό το repository περιέχει την Εργασία Εργαστηρίου Ανάκτησης Πληροφορίας. Αποτελεί μια πλήρη υλοποίηση και συγκριτική αξιολόγηση μιας μηχανής αναζήτησης σε Python.

---

## 🚀 Άμεση Προβολή & Εκτέλεση

Το βασικό Notebook του project είναι το **`search_engine.ipynb`**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/htkk27/Dataset-Search-Engine/blob/main/search_engine.ipynb)

*(Σημείωση: Το notebook περιέχει διαδραστικά γραφικά στοιχεία (ipywidgets) για την εκτέλεση αναζητήσεων, τα οποία λειτουργούν βέλτιστα σε ενεργό περιβάλλον Jupyter/Colab).*

---

## 🛠️ Δομή & Λειτουργικότητα του Project

Το σύστημα αναπτύχθηκε σε 5 βασικά στάδια:

1. **Συλλογή Δεδομένων:** Χρήση των datasets **Reuters-21578** (μέσω NLTK) και **Cranfield** (μέσω ir_datasets).
2. **Προεπεξεργασία Κειμένου:** Lowercasing, αφαίρεση σημείων στίξης, αφαίρεση stopwords και αναγωγή στη ρίζα (Porter Stemming).
3. **Ευρετηρίαση:** Δημιουργία Inverted Index για την ταχύτατη αντιστοίχιση όρων-εγγράφων.
4. **Αλγόριθμοι Αναζήτησης:**
   - **Boolean Retrieval:** Υποστήριξη τελεστών AND, OR, NOT.
   - **Vector Space Model (VSM):** Υλοποίηση με TF-IDF και Cosine Similarity.
   - **Probabilistic Model:** Υλοποίηση του Okapi BM25.
5. **Αξιολόγηση Συστήματος:** Συγκριτική ανάλυση των μοντέλων VSM και BM25 με χρήση των μετρικών *Precision, Recall, F1-Score* και *Mean Average Precision (MAP)*.