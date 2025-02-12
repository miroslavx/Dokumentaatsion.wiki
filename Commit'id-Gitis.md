---
# 🎨 Commit'id Gitis
---

## 📌 Miks commit'id on olulised?
Commit on Giti töövoogude keskne element, mis salvestab muudatused repositooriumis. See tagab:

- **Versiooni ajaloo säilitamise** 🏛️
- **Täpse koodi jälgimise** 🔍
- **Võimaluse taastada varasemaid versioone** 🔄

## 🛠️ Kuidas teha commit’i?
1. **Lisa failid järgitavaks**:  
   ```bash
   git add .
   ```
2. **Loo commit koos kirjeldusega**:  
   ```bash
   git commit -m "Selge ja konkreetne sõnum"
   ```
3. **Saada muudatused GitHubi**:  
   ```bash
   git push origin peaharu
   ```

## 🔹 Hea commit-sõnumi struktuur
✔️ Lühike ja informatiivne pealkiri (kuni 50 tähemärki)  
✔️ Vajadusel detailsem kirjeldus  
✔️ Konkreetne tegevus: „Lisa funktsioon X“, mitte „Muudatused“  

## 🎯 Näide heast commit’ist
```
feat: Lisatud kasutaja autentimine

- Kasutaja saab sisse logida ja välja logida
- Parooli turvaline krüptimine
- Lisatud testid autentimisloogikale
```