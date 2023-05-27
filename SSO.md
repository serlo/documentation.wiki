Im Folgenden beschreiben wir, wie das Single Sign-On getestet werden kann.

# Login
1. Öffnen Sie [serlo-staging.dev/auth/login](https://serlo-staging.dev/auth/login) in Ihrem Browser und klicken Sie auf "Mit NBP Account anmelden".
![image](https://github.com/serlo/documentation/assets/45924645/95a477ab-4732-47a3-8554-0e29fc871a75)

2. Sie werden auf die Loginseite der NBP-AAI weitergeleitet. Hier können Sie sich mit einem der Identity Providers von NBP-AAI anmelden (z.B. VIDIS, Basisidentitaet).
![image](https://github.com/serlo/documentation/assets/45924645/d58447a3-4d6a-4daa-a255-de7126485943)

3. Geben Sie ihre Credentials ein.
![image](https://github.com/serlo/documentation/assets/45924645/afc2d9b2-7615-4d98-b6cd-0830a66231f5)

4. Anschließend werden Sie wieder auf [serlo-staging.dev](https://serlo-staging.dev) weitergeleitet. Sie sehen nun, dass Sie eingeloggt sind, beispielweise, bei Ihrem Avatar.  
![image](https://github.com/serlo/documentation/assets/45924645/81f6d0c3-fcd1-4668-bb59-31b151bc0679)

   1. Angenommen, NBP-AAI hat Ihre Email-Adresse nicht an serlo-staging.dev freigegeben, werden Sie auf [serlo-staging.dev/auth/registration](https://serlo-staging.dev/auth/registration) weitergeleitet, wo Sie dann Ihre Daten ausfüllen müssen, um weiterzukommen.

# Logout
## Von Serlo-Webseite auf NBP-AAI
1. Wenn Sie auf [serlo-staging.dev](https://serlo-staging.dev) auf Ihrem Avatar den Mauspointer legen und dann auf "Abmelden" klicken, werden Sie auf NBP-AAI weitergeleitet.
![image](https://github.com/serlo/documentation/assets/45924645/e6f0c292-fc7b-473d-9a82-969caf1ea8fe)

2. Wenn Sie Klicken auf 'Logout' klicken, dann bekommen Sie die Meldung, dass es erfolgreich war.
![image](https://github.com/serlo/documentation/assets/45924645/7fbe4fd7-72fe-4c65-8285-680aa5ffbd80)
![image](https://github.com/serlo/documentation/assets/45924645/194a43b8-af46-4994-87a0-e06ad71bb61f)

3. Auf [serlo-staging.dev](https://serlo-staging.dev) sehen Sie, dass Sie nicht mehr eingeloggt sind.

## Von NBP-AAI auf Serlo-Webseite 
1. Loggen Sie sich auf NBP-AAI aus.
![image](https://github.com/serlo/documentation/assets/45924645/e9fc464c-c876-41da-b867-16d3b832163d)

2. Dann sehen Sie auf [serlo-staging.dev](https://serlo-staging.dev), dass Sie nicht mehr eingeloggt sind.

# Anmerkungen:
- Ihr Username ist zwar unleserlich (so etwas wie "546asdf4"). Das liegt daran, dass serlo-staging.dev keinen Zugriff auf den ursprünglichen Usernamen hat.
- Ihr Konto wird in der Nacht gelöscht. Der Grund ist: Auf unserer staging-Umgebung werden die Daten jede Nacht refresht. Wenn SSO in unserer Produktivumgebung freigeschaltet wird, werden die SSO-Konten selbstversändlich weiter funktionieren.