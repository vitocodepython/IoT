1. Générer une autorité de certification (CA) racine sécurisée
J'ai généré une clé RSA 2048 bits et créé un certificat auto-signé valide 10 ans avec les attributs CN=MQTT-CA, servant de racine de confiance pour toute la chaîne PKI.
2. Créer et signer certificats client/broker avec chaîne de confiance
J'ai généré des clés et des CSR distincts pour le broker (CN=localhost) et le client (CN=iot-client-iba), puis signé les deux certificats avec la CA root via openssl x509 -req. La chaîne de confiance est complète : CA → broker et CA → client.
3. Vérifier l'intégrité des certificats X.509
J'ai vérifié chaque certificat avec openssl x509 -text -noout en filtrant sur le CN attendu. Les trois certificats (CA, broker, client) affichent bien les bons Issuer et Subject.
4. Préparer mTLS pour broker MQTT production
J'ai configuré Mosquitto sur le port 8883 avec require_certificate true et use_identity_as_username true. Les tests confirment le bon fonctionnement : connexion acceptée avec certificat client valide (CONNACK 0), et rejetée sans certificat (tlsv13 alert certificate required).
