Im Folgenden beschreiben wir, wie unser Prototyp zum Single Sign-On getestet werden kann.

# Login
1. Öffnen Sie [serlo-staging.dev/auth/login](https://serlo-staging.dev/auth/login) in Ihrem Browser und klicken Sie auf "Mit NBP Account anmelden".
2. Sie werden auf die Loginseite der NBP-AAI weitergeleitet. Hier können Sie sich mit einem der Identity Providers von NBP-AAI anmelden (z.B. VIDIS, Basisidentitaet).
3. Geben Sie ihre Credentials ein.
4. Anschließend werden Sie wieder auf [serlo-staging.dev](https://serlo-staging.dev) weitergeleitet. Sie sehen nun, dass Sie eingeloggt sind, beispielweise, bei Ihrem Avatar.
- Angenommen, NBP-AAI hat Ihre Email-Adresse nicht an serlo-staging.dev freigegeben, werden Sie auf [serlo-staging.dev/auth/registration](https://serlo-staging.dev/auth/registration) weitergeleitet, wo Sie dann Ihre Daten ausfüllen müssen, um weiterzukommen.

# Logout
1. Von Serlo-Webseite auf NBP-AAI
   1. Wenn Sie auf [serlo-staging.dev](https://serlo-staging.dev) auf Ihrem Avatar den Mauspointer legen und dann auf "Abmelden" klicken, werden Sie auf NBP-AAI weitergeleitet.
   2. Wenn Sie Klicken auf 'Logout' klicken, dann bekommen Sie die Meldung, dass es erfolgreich war.
   3. Auf [serlo-staging.dev](https://serlo-staging.dev) sehen Sie, dass Sie nicht mehr eingeloggt sind.

2. Von NBP-AAI auf Serlo-Webseite 
   1. Loggen Sie sich auf NBP-AAI sich aus
   2. Dann sehen Sie auf [serlo-staging.dev](https://serlo-staging.dev), dass Sie nicht mehr eingeloggt sind.

# Anmerkungen:
- Ihr Username ist zwar unleserlich (z.B. "546asdf4"). Das liegt daran, dass serlo-staging.dev keinen Zugriff auf den urprünglichen Usernamen hat.
- Ihr Konto wird in der Nacht gelöscht. Der Grund ist: Auf unserer staging-Umgebung refreshen wir die Daten jede Nacht. Wenn SSO zu unserer Produktivumgebung freigeschaltet wird, werden die SSO-Konten selbstversändlich weiter funktionieren.