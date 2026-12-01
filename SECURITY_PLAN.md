# MultiShop — Security Incident Plan (chhota, aasan)

Agar kabhi shak ho ke koi data leak ya hack hua hai, ye 5 kaam is tarteeb se karein.

## 1. Pehle 1 ghante me (rokna)
1. Firebase Console > Authentication > Users: shak wale accounts ko **Disable** karein.
2. Firebase Console > Firestore > Rules: dekhein ke rules wohi hain jo `firestore.rules` me hain (koi `if true` nahi).
3. GitHub repo > Commits: dekhein ke `index.html` me koi anjaan badlav to nahi. Ho to purane sahi commit par wapas jayein.
4. GitHub aur Google ka password badlein, 2-step verification check karein.
5. Admin ka password badlein.

## 2. Pehle 24 ghante me (samajhna)
- Firebase > Firestore > Usage: reads/writes me achanak barhotri?
- Authentication > Users: nakli ya naye accounts?
- App ke Admin panel > Errors: ajeeb errors?
- Likh lein: kya hua, kab pata chala, kis dukaan ka data, kitna data.

## 3. 72 ghante ke andar (batana)
- Jis dukandar ka data mutasir hua usko WhatsApp/phone par batayein:
  kya hua, kaun sa data, aap ne kya kiya, wo kya karein (password badlein).
- Saaf likhein. Chhupayein nahi. Jhooth na likhein.

## 4. Theek karna
- Masle ki wajah dhoondein (kamzor password? chori phone? galat rule? chori account?).
- Rules/code theek karke nayi `index.html` / rules publish karein.
- Mutasir dukandaaron ke password badalwayein.

## 5. Baad me seekhna
- Ek line likhein: kya hua aur aage kaise rokenge.
- Ye plan update karein.

## Zaroori rabte
- Firebase Console: https://console.firebase.google.com
- GitHub repo Settings > Security
- Security masla batane ka raasta dukandaaron ke liye: app > Settings > Support
