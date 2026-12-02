# Compte rendu TP1 — SOAP et WSDL (SupNum 2026-2027)

---

## Partie A — Code-First

### Étape 1 — Créer et lancer le service
1. **Annotations JAX-WS :**
   - `@WebService` (sur la classe `EmpruntService`) transforme la classe Java en service web SOAP.
   - `@WebFault` (sur `LivreIndisponibleException`) déclare l'exception métier comme une `<wsdl:fault>` dans le contrat WSDL.
2. **Constructeur vide des classes de données :**
   - JAXB (le moteur de sérialisation XML utilisé par JAX-WS) a besoin d'un constructeur sans argument (`public Emprunt() {}`, `public LivreIndisponibleInfo() {}`) pour instancier les objets par réflexion lors de la désérialisation d'un message XML entrant en objet Java.

### Étape 2 — Lire le WSDL généré
1. **URL et opérations :**
   - URL du service : `http://localhost:8080/bib/EmpruntService`
   - Deux opérations :
     - `emprunterLivre` : entrée `emprunterLivre` (`idAdherent`, `isbn`), sortie `emprunterLivreResponse` (`emprunt`), faute `LivreIndisponibleException`.
     - `rendreLivre` : entrée `rendreLivre` (`numeroEmprunt`), sortie `rendreLivreResponse` (`penalite`).
2. **Binding et version SOAP :**
   - Style : `document` ; Use : `literal` (`document/literal wrapped`).
   - Version : **SOAP 1.1** (espace de noms `http://schemas.xmlsoap.org/wsdl/soap/`).
3. **Types XSD générés :**
   - `isbn` et `dateRetour` sont tous les deux générés en `xs:string` (car ce sont des `String` en Java).
   - La règle regex de format de l'ISBN (`97[89]-\d-\d{2,5}-\d{2,6}-\d`) **n'apparaît pas** dans le XSD : elle est uniquement dans le code Java.
4. **Préfixe dans la requête SoapUI :**
   - Non, les paramètres `idAdherent` et `isbn` ne portent pas de préfixe `bib:` car le schéma généré par défaut en code-first utilise `elementFormDefault="unqualified"`.
5. **Rôle de chaque standard (onglet Raw) :**
   - **HTTP** : protocole de transport (`POST /bib/EmpruntService`, en-têtes `Content-Type`, `SOAPAction`, code `200 OK`).
   - **XML** : format de structuration textuelle des données échangées.
   - **SOAP** : protocole d'enveloppe (`Envelope`, `Header`, `Body`, `Fault`) qui encadre l'appel de méthode et les erreurs.
   - **WSDL** : contrat de service qui décrit les opérations, les types de données (XSD), le format de message et l'URL d'accès.

### Étape 3 — Envoyer des messages SOAP
1. **Pourquoi `POST` même pour lire ?**
   - En SOAP sur HTTP, la requête transporte une enveloppe XML dans le corps du message HTTP (et non dans l'URL) ; `POST` est le standard imposé par le binding SOAP/HTTP pour transmettre ce payload.
2. **Impact du bloc `<bib:jeton>` dans le Header :**
   - Non, il n'a pas empêché le traitement. Par défaut (`mustUnderstand="0"`), si un récepteur SOAP ne comprend pas un en-tête optionnel, il l'ignore et traite le `Body`.
3. **Réponse au message SOAP 1.2 (`xml/02-emprunter-12.xml`) :**
   - Le serveur renvoie `HTTP/1.1 500 Internal Server Error` avec `<faultcode>S:VersionMismatch</faultcode>`. Le binding du service (lu à l'étape 2) est configuré uniquement pour SOAP 1.1 (`http://schemas.xmlsoap.org/soap/envelope/`), il rejette donc l'enveloppe SOAP 1.2 (`http://www.w3.org/2003/05/soap-envelope`).
4. **Les 5 erreurs du message `rendreLivre` :**
   1. Casse de `<soap:envelope>` au lieu de `<soap:Envelope>` (XML est sensible à la casse).
   2. Namespace erroné `http://supnum.mr/bibliotheque` au lieu de `http://supnum.mr/bib`.
   3. Ordre invalide : `<soap:Header>` placé après `<soap:Body>` (il doit obligatoirement précéder le `Body`).
   4. Balise fermante `</rendreLivre>` sans préfixe au lieu de `</bib:rendreLivre>`.
   5. Paramètre `<bib:numero>` mal nommé et préfixé alors que le contrat attend `<numeroEmprunt>` sans préfixe.
   - *Erreur silencieuse côté serveur :* si seul le nom du paramètre `<numero>` était faux (sans préfixe bloquant le parsing XML), JAXB ignorerait l'élément inconnu et passerait `numeroEmprunt = null` à la méthode Java (qui renvoyait `0` avant l'ajout de la validation à l'étape 4).

### Étape 4 — Provoquer et construire des Faults
1. **Codes reçus pour les cas 1 et 2 :**
   - **Cas 1 (ISBN `978-2-10`) :** HTTP `500`, `faultcode` = `S:Client`, `faultstring` = `ISBN mal formé 978-2-10`.
   - **Cas 2 (ISBN `978-2-10-074444-4`) :** HTTP `500`, `faultcode` = `S:Server`, `faultstring` = `Livre indisponible`.
2. **Contenu de `<detail>` dans le cas 2 :**
   - Il contient l'élément `<ns2:LivreIndisponible xmlns:ns2="http://supnum.mr/bib"><isbn>978-2-10-074444-4</isbn><retourPrevu>2026-12-02</retourPrevu></ns2:LivreIndisponible>`. Sa structure est décrite dans le XSD référencé par le WSDL (`<xs:complexType name="LivreIndisponibleInfo">`).
3. **Choix du faultcode pour `LivreIndisponibleException` :**
   - JAX-WS choisit par défaut `S:Server` pour toute `@WebFault` déclarée.
   - C'est une règle métier (le livre est déjà emprunté, l'état du serveur est normal) plutôt qu'une panne technique du serveur ; on pourrait choisir `S:Client` (demande impossible pour cette ressource) ou conserver une faute applicative dédiée (`LivreIndisponible`).
4. **Effet de `mustUnderstand="1"` vs `"0"` :**
   - Avec `soap:mustUnderstand="1"`, le serveur refuse immédiatement le message et renvoie `HTTP 500` avec `<faultcode>S:MustUnderstand</faultcode>`, car aucun handler côté serveur ne prend en charge l'en-tête `<bib:jeton>`.
   - Avec `"0"` (ou absent), l'en-tête est ignoré et la requête est exécutée normalement.
5. **Différence entre Fault SOAP 1.2 (`xml/03-fault-sender-12.xml`) et Faults SOAP 1.1 :**
   - En SOAP 1.1 : `<faultcode>` (`S:Client` / `S:Server`), `<faultstring>`, `<detail>`.
   - En SOAP 1.2 : `<soap:Code><soap:Value>soap:Sender</soap:Value></soap:Code>`, `<soap:Reason><soap:Text xml:lang="fr">...</soap:Text></soap:Reason>` (multilingue obligatoire), et `<soap:Detail>`.

---

## Partie B — Contract-First

### Étape 5 — Générer le code depuis le WSDL
1. **Opération, fault et SOAPAction dans le WSDL :**
   - Opération : `emprunterLivre` (dans `EmpruntPortType`).
   - Message de fault : `LivreIndisponibleFault` (élément `bib:LivreIndisponible`).
   - Action SOAP : `SOAPAction: "http://supnum.mr/bib/emprunterLivre"`.
2. **Signature générée dans `EmpruntPortType` :**
   - `public EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault;`
3. **Type Java généré pour `dateRetour` :**
   - `XMLGregorianCalendar` (mappé depuis `xs:date`), alors qu'en Partie A (code-first) nous avions utilisé un simple `String` (`xs:string`).
4. **Classe d'exception générée :**
   - `LivreIndisponibleFault`, dont le nom provient directement de l'attribut `name="LivreIndisponibleFault"` de la balise `<wsdl:message name="LivreIndisponibleFault">` dans le WSDL.

### Étape 6 — Implémenter et comparer
1. **WSDL publié :**
   - Oui, grâce à `wsdlLocation = "wsdl/EmpruntService.wsdl"`, JAX-WS publie exactement notre fichier WSDL d'origine, incluant le type `xs:date` et la restriction `<xs:pattern value="97[89]-\d-\d{2,5}-\d{2,6}-\d"/>` de `IsbnType`.
2. **Modification de `01-emprunter.xml` :**
   - Oui : le WSDL contract-first déclare `elementFormDefault="qualified"`, ce qui oblige à préfixer les éléments enfants (`<bib:idAdherent>` et `<bib:isbn>`), sans quoi le serveur reçoit `null`. De plus, `SOAPAction` est renseigné à `"http://supnum.mr/bib/emprunterLivre"`.
3. **Comportement de `978-2-10` sans et avec `@SchemaValidation` :**
   - **Sans `@SchemaValidation`** : le message passe la couche XML et atteint le code Java ; comme `EmpruntServiceImpl` ne vérifie pas la regex, l'emprunt est accepté (`HTTP 200`).
   - **Avec `@SchemaValidation`** : le message est rejeté automatiquement avant l'appel de la méthode Java avec une faute `S:Client` indiquant une erreur de validation XSD (`cvc-pattern-valid` sur `978-2-10`).
4. **Si on retire `wsdlLocation` de `@WebService` :**
   - JAX-WS ne lit plus le fichier `EmpruntService.wsdl` fourni et régénère dynamiquement un nouveau WSDL à partir des classes Java : le schéma XSD est externalisé (`?xsd=1`), la restriction regex `IsbnType` disparaît (remplacée par un simple `xs:string`) et `elementFormDefault` redevient `unqualified`.

---

## Conclusion — Choisir et rendre
1. **Deux différences entre le WSDL Partie A et Partie B :**
   - En Partie B, le schéma XSD est intégré directement dans le WSDL avec des types forts (`xs:date`, pattern regex `IsbnType`), alors qu'en Partie A il est généré dans un fichier séparé (`?xsd=1`) avec des `xs:string` génériques.
   - En Partie B, `elementFormDefault="qualified"` impose le préfixe `bib:` sur les paramètres locaux et `soapAction` est explicitement défini (`http://supnum.mr/bib/emprunterLivre`), contrairement à la Partie A (`unqualified` et `soapAction=""`).
2. **Impact du renommage du champ `dateRetour` :**
   - En **Code-First** (Partie A), renommer `dateRetour` modifie immédiatement le WSDL généré au redémarrage : tous les clients existants risquent de casser (désérialisation impossible ou champ manquant).
   - En **Contract-First** (Partie B), le contrat WSDL est figé : renommer un champ interne ne change pas le contrat (et si on tente de casser l'interface générée, le code ne compile plus).
3. **Choix d'architecture :**
   - **Service Paiement multi-technologies (.NET, PHP, Node.js)** : **Contract-First**, afin de garantir un contrat WSDL/XSD strict, validé et partagé entre toutes les équipes sans dépendre de l'implémentation d'un langage particulier.
   - **Prototype interne de 2 jours** : **Code-First**, pour développer et exposer rapidement le service directement depuis les classes Java existantes.
