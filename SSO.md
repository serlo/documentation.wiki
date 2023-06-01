Im Folgenden beschreiben wir, wie das Single Sign-On getestet werden kann.

# Login
1. Öffnen Sie [serlo-staging.dev/auth/login](https://serlo-staging.dev/auth/login) in Ihrem Browser und klicken Sie auf "Mit NBP Account anmelden".

<img width="35%" alt="Login-Seite von serlo" src="https://github.com/serlo/documentation/assets/45924645/95a477ab-4732-47a3-8554-0e29fc871a75">

2. Sie werden auf die Loginseite der NBP-AAI weitergeleitet. Hier können Sie sich mit einem der Identity Providers von NBP-AAI anmelden (z.B. VIDIS, Basisidentitaet).

<img width="35%" alt="Loginseite von NBP-AAI" src="https://github.com/serlo/documentation/assets/45924645/d58447a3-4d6a-4daa-a255-de7126485943">

3. Geben Sie ihre Anmeldedaten ein.

<img width="35%" alt="Loginseite von NBP-DEV" src="https://github.com/serlo/documentation/assets/45924645/afc2d9b2-7615-4d98-b6cd-0830a66231f5">

4. Anschließend werden Sie wieder auf [serlo-staging.dev](https://serlo-staging.dev) weitergeleitet. Sie sehen nun, dass Sie eingeloggt sind, beispielweise, bei Ihrem Avatar.  

<img width="80%" alt="Landingpage von serlo mit Avatar" src="https://github.com/serlo/documentation/assets/45924645/81f6d0c3-fcd1-4668-bb59-31b151bc0679">

   - Wenn NBP-AAI Ihre Email-Adresse nicht an serlo-staging.dev freigegeben hat, werden Sie auf [serlo-staging.dev/auth/registration](https://serlo-staging.dev/auth/registration) weitergeleitet, wo Sie dann Ihre Daten ausfüllen müssen, um weiterzukommen.

# Logout
## Von Serlo-Webseite auf NBP-AAI
1. Wenn Sie auf [serlo-staging.dev](https://serlo-staging.dev) mit dem Mauspointer auf ihren Avatar gehen und dann auf "Abmelden" klicken, werden Sie auf NBP-AAI weitergeleitet.

<img width="70%" alt="Serlo Menu mit Abmelden-Button" src="https://github.com/serlo/documentation/assets/45924645/e9fc464c-c876-41da-b867-16d3b832163d">

2. Wenn Sie auf 'Logout' klicken, dann bekommen Sie die Meldung, dass es erfolgreich war.

<img width="35%" alt="Logoutseite von NBP-AAI" src="https://github.com/serlo/documentation/assets/45924645/7fbe4fd7-72fe-4c65-8285-680aa5ffbd80">
<img width="35%" hight="100%" alt="Erfolgreicher Logout bei NBP-AAI" src="https://github.com/serlo/documentation/assets/45924645/194a43b8-af46-4994-87a0-e06ad71bb61f">


3. Auf [serlo-staging.dev](https://serlo-staging.dev) sehen Sie, dass Sie nicht mehr eingeloggt sind.

## Von NBP-AAI auf Serlo-Webseite 
1. Loggen Sie sich auf NBP-AAI aus.
<img width="75%" alt="Menu bei NBP-AAI mit Logout-Button" src="https://github.com/serlo/documentation/assets/45924645/e9fc464c-c876-41da-b867-16d3b832163d">

2. Sie sehen dann auf [serlo-staging.dev](https://serlo-staging.dev), dass Sie nicht mehr eingeloggt sind.

# Anmerkungen:
- Ihr Benutzername ist unleserlich (so etwas wie "546asdf4"). Das liegt daran, dass serlo-staging.dev keinen Zugriff auf den ursprünglichen Benutzernamen hat.
- Ihr Konto wird in der Nacht gelöscht. Der Grund ist: Auf unserer Staging-Umgebung werden die Daten jede Nacht neu von der Produktivumbegung geladen. Wenn SSO in unserer Produktivumgebung freigeschaltet wird, werden die dort angelegten SSO-Konten selbstversändlich weiter funktionieren.