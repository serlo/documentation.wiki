Im Folgenden beschreiben wir, wie das Single Sign-On getestet werden kann.


# Login
|||
|-|-|
| **1. Öffnen Sie [serlo-staging.dev/auth/login](https://serlo-staging.dev/auth/login) in Ihrem Browser und klicken Sie auf 'Über "Mein Bildungsraum" anmelden'.** |<img width="300px" alt="Login-Seite auf serlo.org" src="https://github.com/serlo/documentation/assets/45924645/e8eefac8-a388-411d-90c3-c7e5b086aaae">|
| **2. Sie werden auf die Loginseite der Mein Bildungsraum weitergeleitet. Hier können Sie sich mit einem der Identity Providers anmelden (z.B. Bildungsraum-ID).** | <img width="300px" alt="Loginseite von Mein Bildungsraum" src="https://github.com/serlo/documentation/assets/45924645/b8cbfbfa-8e5b-48b2-9053-b571f12b40fd"> |
|**3. Geben Sie ihre Anmeldedaten ein.**|<img width="300px" alt="Loginseite von IDM Mein Bildungsraum" src="https://github.com/serlo/documentation/assets/45924645/205a7ec7-9222-4fa2-82c2-712f4356567d"> |
|**4. Anschließend werden Sie wieder auf [serlo-staging.dev](https://serlo-staging.dev) weitergeleitet. Sie sehen nun, dass Sie eingeloggt sind (beispielsweise an Ihrem Avatar).**| <img width="300px" alt="Header von serlo.org mit Avatar" src="https://github.com/serlo/documentation/assets/1258870/cec69b22-d319-4927-9f8a-ac6bd10de469"> |

<br>

***

# Logout
## Von Serlo-Webseite auf Mein Bildungsraum

|||
|-|-|
|**1. Wenn Sie auf [serlo-staging.dev](https://serlo-staging.dev) mit der Maus auf Ihren Avatar gehen und dann auf "Abmelden" klicken, werden Sie auf Mein Bildungsraum weitergeleitet.**|<img width="300px" alt="Serlo Menu mit Abmelden-Button" src="https://github.com/serlo/documentation/assets/1258870/77dcacb3-8e91-43af-9a56-97508e5e78b5">|
|**2. Wenn Sie auf 'Logout' klicken, bekommen Sie die Meldung, dass es erfolgreich war.**| <img width="300px" alt="Logoutseite von Mein Bildungsraum" src="https://github.com/serlo/documentation/assets/45924645/6a08a933-45b3-4015-8c8e-8893f5dd05b9"><br><img width="300px" hight="100%" alt="Erfolgreicher Logout bei Mein Bildungsraum" src="https://github.com/serlo/documentation/assets/45924645/f453386d-66c3-461f-962e-e7059459e6f4">|
|**3. Auf [serlo-staging.dev](https://serlo-staging.dev) sehen Sie, dass Sie nicht mehr eingeloggt sind.**||

<br>

## Von Mein Bildungsraum auf Serlo-Webseite 

|||
|-|-|
| **1. Loggen Sie sich auf [Mein Bildungsraum](https://aai.demo.meinbildungsraum.de/realms/nbp-aai/account/#/) aus.** |<img width="300px" alt="Menu bei Mein Bildungsraum mit Logout-Button" src="https://github.com/serlo/documentation/assets/45924645/e9fc464c-c876-41da-b867-16d3b832163d">|
| **2. Sie sehen dann auf [serlo-staging.dev](https://serlo-staging.dev), dass Sie nicht mehr eingeloggt sind (wenn nötig, Seite neu laden).** | |


<br><br>
# Anmerkungen:
- Ihr Benutzername ist unleserlich (so etwas wie "546asdf4"). Das liegt daran, dass serlo-staging.dev keinen Zugriff auf den ursprünglichen Benutzernamen hat.
- Ihr Konto wird in der Nacht gelöscht. Der Grund ist: Auf unserer Staging-Umgebung werden die Daten jede Nacht neu von der Produktivumbegung geladen. Sobald SSO in unserer Produktivumgebung freigeschaltet wird, werden die dort angelegten SSO-Konten selbstversändlich weiter funktionieren.

## Förderung

<img src="https://github.com/serlo/.github/blob/main/assets/eu.png?raw=true" alt="Logo Europäische Kommission" title="Europäische Kommission" align="right" height="150" />
<img src="https://github.com/serlo/.github/blob/main/assets/bmbf.png?raw=true" alt="Logo BMBF" title="BMBF" align="right" height="150" />

Das diesem Bericht zugrunde liegende Vorhaben wurde mit Mitteln des Bundesministeriums für Bildung und Forschung unter dem Förderkennzeichen LENABI2 gefördert. Die Verantwortung für den Inhalt dieser Veröffentlichung liegt bei der Autorin/beim Autor.