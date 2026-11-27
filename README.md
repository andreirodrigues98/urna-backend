# 🗳️ VotoVerso — O Multiverso Vai às Urnas

O **VotoVerso** é um simulador educativo de urna eletrônica desenvolvido em **Java 21**, com interface **Swing**, backend **Spring Boot** e armazenamento dos votos no **Firebase Firestore**. A votação acontece em duas etapas: **deputado federal** e **presidente**, com personagens da Marvel e da DC.

## Como instalar e executar (Windows)

### 1. Preparar o computador

Instale o **JDK 21** e o **VS Code** com a extensão **Extension Pack for Java**. É necessário ter internet para baixar as dependências e acessar o Firebase.

### 2. Descompactar o projeto

Baixe o arquivo **`descompacte.zip`**, extraia seu conteúdo e abra a pasta **`urna-backend`** no VS Code (a pasta que contém `pom.xml` e `mvnw.cmd`).

> **Segurança:** se `descompacte.zip` contiver a chave privada do Firebase, distribua-o **somente de forma privada para pessoas autorizadas**. **Não publique esse ZIP nem o JSON no GitHub.**

### 3. Colocar a chave do Firebase

Coloque o arquivo **`votoverso-firebase.json`** na pasta **`C:\chaves\`** do computador. O caminho final será:

```text
C:\chaves\votoverso-firebase.json
```

### 4. Baixar as dependências e testar

Abra um terminal **PowerShell** na pasta `urna-backend` e execute:

```powershell
java -version
.\mvnw.cmd clean test
```

O Maven baixa automaticamente as dependências listadas no **`pom.xml`** (equivalente ao `requirements.txt` do Python). O resultado esperado é **`BUILD SUCCESS`**.

### 5. Configurar o Firebase e a senha

No **mesmo terminal PowerShell**, copie e execute:

```powershell
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\chaves\votoverso-firebase.json"
$env:FIREBASE_PROJECT_ID="urna-backend-db"
$env:URNA_ELEICAO_ID="votoverso-avaliacao-01"
$env:URNA_ADMIN_KEY = Read-Host "Digite a senha administrativa"
```

Informe uma senha administrativa quando solicitado. Confirme que o JSON foi encontrado:

```powershell
Test-Path $env:GOOGLE_APPLICATION_CREDENTIALS -PathType Leaf
```

O resultado deve ser **`True`**.

### 6. Iniciar o Spring Boot

Ainda no mesmo terminal, execute:

```powershell
.\mvnw.cmd spring-boot:run
```

**Deixe esse terminal aberto.** Verifique o servidor em http://localhost:8080/api/eleicao/estado.

### 7. Abrir a urna Swing

No VS Code, abra **`src/main/java/br/com/urnacidada/urna_swing/Main.java`** e clique em **Run Java**.

A urna estará pronta para iniciar uma simulação. Emita a zerésima, vote para deputado e presidente e confira a apuração.

**Observação:** se fechar o terminal do backend, será necessário configurar as quatro variáveis novamente antes de executar o Spring Boot. Não é preciso baixar as dependências ou criar o Firebase outra vez.


### 8. INTEGRANTES 
- Pedro Henrique Oliveira do Nascimento - RA 2250100010
- Saulo Rafael - RA 2250103341
- Andrei Kevin Rodrigues Bispo - RA 2250110513
- Paulo Henrique Leal - RA 2250100092
