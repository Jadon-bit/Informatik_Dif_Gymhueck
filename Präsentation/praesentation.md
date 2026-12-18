---
marp: true
paginate: true
title: Titel, Liste und Farbe
style: |
  section {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    padding: 40px;
    background: #fff8e7;
    font-family: Arial, Helvetica, sans-serif;
    box-sizing: border-box;
  }

  /* Spezielles Layout für diese Folien-Klasse */
  section.regel-folie h1 {
    color: #9b2c2c;
    text-align: center;
    margin: 0;
  }

  section.regel-folie ul {
    width: 78%;
    padding: 18px 30px 18px 50px;
    border-left: 8px solid #e09f3e;
    background: white;
    text-align: left;
    box-sizing: border-box;
    border-radius: 0 8px 8px 0;
  }

  section.regel-folie ul li {
    margin-bottom: 8px;
  }

  .fusszeile {
    width: 100%;
    padding-top: 12px;
    border-top: 1px solid #9b2c2c;
    text-align: center;
    font-size: 0.7rem;
    color: #9b2c2c;
  }
---


# Meine Leitfrage für die Messenger und drei Kritieren.
<!-- _class: regel-folie -->

- Wie kann man so sicher wie möglich Nachrichten und Anrufe tätigen, ohne was zu bezahlen?

- Kriterium 1: Wie macht der Anbieter Geld? Mit Verkauf, mit meinen Daten, Spenden oder Abos.

- Kriterium 2: Was macht der Anbieter mit meinen Daten? Werden sie geschützt oder verkauft.

- Kriterium 3: Was brauche ich, um mich anzumelden?
---


# Warum diese drei Kritieren
<!-- _class: regel-folie -->

- Warum Kriterium 1: Es ist mir wichtig, weil ich, wenn ich nicht mit Geld bezahle, bei Unternehmen, die Profit als Ziel haben, sehr wahrscheinlich mit meinen Daten bezahle.

- Warum Kriterium 2: Ich möchte, dass meine Daten sicher sind und nicht von meinem Anbieter verkauft werden können oder meine Daten von Leuten geleakt werden können.

- Warum Kriterium 3: Weil Leute meine Anmeldedaten nutzen könnten, um z. B. Phishing und Identitätsvortäuschung zu begehen, oder der Messenger sie verkauft.
---


# Wie machen die Apps Geld?
<!-- _class: regel-folie -->

- Threema: Sie machen Geld durch einmalige Bezahlungen ihrer Privatnutzer und Abos für Unternehmen [Preis Quelle¹](https://threema.com/en/pricing)
- WhatsApp: Sie macht Geld durch ihre Business-API und Nutzung der Daten ihrer Nutzer für z. B. Meta AI und zielgerichtete Werbung.[Preis Quelle¹](https://www.whatsapp.com/legal/privacy-policy-eea?lang=de#privacy-policy-information-you-and-we-share) [Preis Quelle²](https://whatsappbusiness.com/products/platform-pricing/)
- Signal: Sie machen Geld durch Spenden und ihre Premium-Funktionen. Diese sind das Securebackup und die nummernlose Anmeldung. [Preis Quelle¹](https://aboutsignal.com/de/blog/wie-verdient-signal-geld-das-umsatzmodell-von-signal/) [Preis Quelle²](https://aboutsignal.com/news/signal-registration-without-a-phone-number-now-available/)


---


# Wie viel kosten die Apps?
<!-- _class: regel-folie -->

- Threema: kostet einmalig 6,49 Euro für Privatnutzer und für Firmen kostet es je nach Abo monatlich Geld.[Preis Quelle¹](https://threema.com/en/pricing)
- Whatsapp: kostet für Privatpersonen kein Geld, aber sie bezahlen mit ihren Daten und Firmen müssen ein Formular ausfüllen, wo die Kosten ausgerechnet werden. [Preis Quelle¹](https://www.whatsapp.com/legal/privacy-policy-eea?lang=de#privacy-policy-information-you-and-we-share) [Preis Quelle²](https://whatsappbusiness.com/products/platform-pricing/)
- Signal: kostet eigentlich nichts, aber man kann sich Premium-Funktionen holen. Diese sind Secure-Backups und die nummernlose Anmeldung. [Preis Quelle¹](https://aboutsignal.com/de/blog/wie-verdient-signal-geld-das-umsatzmodell-von-signal/) [Preis Quelle²](https://aboutsignal.com/news/signal-registration-without-a-phone-number-now-available/)
---

# Wie schützt Threema meine Daten und was machen sie damit?
<!-- _class: regel-folie -->

- Es hat eine Ende-zu-Ende-Verschlüsselung und schützt deine Daten vor Angreifern. Sie werden von Threema nicht systematisch gesammelt und verkauft oder genutzt und nutzen auch keine Tracker. Es hat auch eine strikte Anonymität, die dich anonym vor Threema und deinem Gesprächspartner hält. Deine Daten werden auch dezentral gespeichert, also auf deinem Gerät und nicht auf den Servern von Threema. Diese Versprechen können überprüft werden, da es Open Source ist. [Sicheirheits Quelle¹](https://threema.com/de/support/private) [Open Source Quelle¹](https://threema.com/en/why-threema/open-source)

---

# Wie schützt Whatsapp meine Daten und was machen sie damit?
<!-- _class: regel-folie -->

- Es hat eine Ende-zu-Ende-Verschlüsselung und es verspricht, deine Daten vor Angreifern zu schützen. Das ist aber ein sehr leeres Versprechen, weil es schon ein massives Datenleck von 3,5 Milliarden Leuten gab. Es sammelt auch systematisch deine Daten und nutzt sie für zielgerichtete Werbung und für die Meta-KI. Die Daten werden auf dem Server von WhatsApp gespeichert. Es ist Closed Source, also basiert sehr viel auf Vertrauen und nicht auf Beweisen. [Sicheits Quelle¹](https://faq.whatsapp.com/623460230302218/?locale=de_DE) [Sicheits Quelle²](https://www.whatsapp.com/legal/privacy-policy-eea?lang=de#privacy-policy-information-you-and-we-share) [Sicherheits Quelle³](https://www.whatsapp.com/privacy) [Datenleak¹](https://www.bsi.bund.de/DE/Service-Navi/Abonnements/Newsletter/Buerger-CERT-Abos/Newsletter-Einfach-Cybersicher/Einfach_Cybersicher_251203/_documents/News-Update_1_Whatsapp.html)

---

# Wie schützt Signal meine Daten und was machen sie damit?
<!-- _class: regel-folie -->

- Es hat eine Ende-zu-Ende-Verschlüsselung und schützt deine Daten vor Angreifern. Die Daten werden auch nicht systematisch gesammelt, verkauft oder genutzt und sie haben auch keine Tracker. Es hält dich auch anonym gegenüber deinem Gesprächspartner, wenn er dich nicht eingespeichert hat, und man kann dich nicht mit deiner Nummer heraussuchen. Diese Versprechen können überprüft werden, da Signal Open Source ist. [Sicherheits Quelle¹](https://support.signal.org/hc/en-us/sections/360001614191-Security-FAQ) [Open Source Quelle¹](https://github.com/signalapp)

---

# Anmeldung bei den Messengern
<!-- _class: regel-folie -->

- Threema: Man meldet sich an mit einer zufällig generierten achtstelligen Threema-ID, bestehend aus Buchstaben und Zahlen. [Anmelde Quelle¹](https://threema.com/de/faq/privacy-protection)

- WhatsApp: Man meldet sich mit seiner Telefonnummer an und kann optionale Sachen angeben wie Profilbild, E‑Mail, Hobbys und Standort. [Anmelde Quelle¹](https://faq.whatsapp.com/684051319521343/?locale=de_DE&cms_platform=android)

- Signal: Bei Signal hat man die Wahl zwischen nummernlos und mit einer Nummer. Die Nummernlose kostet einmal 3,40 Euro inkl. MwSt. Bei der Nummernlose-Registrierung kriegt man eine 32 Zeichen lange kryptografische Signal-ID und eine 64 kryptografische Recovery-ID [Anmelde Quelle¹](https://support.signal.org/hc/en-us/articles/6712070553754-Phone-Number-Privacy-and-Usernames) [Anmelde Quelle²](https://support.signal.org/hc/en-us/articles/11197884108826-Phone-Numberless-Registration-for-Android-beta)

---

# Fazit
<!-- _class: regel-folie -->

- Signal wäre der Messenger meiner Wahl, da er mit all meinen Kriterien übereinstimmt. Er ist kostenlos mit Premium-Funktionen, die mir nicht wichtig sind. Der Messenger wird von einer Non-Profit-Organisation betrieben, also verkauft er nicht meine Daten oder behält sie für persönliche Zwecke. Leute sehen außerdem nicht meine Anmeldedaten, also ist es mir nicht, dass ich mich nummernlosregistriere. Die Versprechen können zusätzlich überprüft werden, da es Open Source ist. Das Problem an den anderen Messengern ist für mich persönlich, dass Threema kostenpflichtig ist und WhatsApp meine Kriterien gar nicht erfüllt, außer dass es gratis ist.

---

# Das war es mit meiner Präsentation über Messenger
<!-- _class: regel-folie -->
