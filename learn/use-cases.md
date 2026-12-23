---
title: "Use cases"
description: "Where registries and verifiable credentials are used, ideas for what to build with Sunbird RC, and demo walkthroughs."
---

# Use cases

Where registries and [verifiable credentials](/help/terminology#verifiable-credential) are used, ideas for what you can build with Sunbird RC, and short demo walkthroughs.
For implementations in use today, see [Adopters](/learn/adopters).

## Registries

| Domain | What a registry holds |
| --- | --- |
| **Land and property** | Ownership, transfers, boundaries |
| **Health** | Professionals, facilities, patients |
| **Employment** | Employee records and job history |
| **Education** | Students, schools and teachers: enrolment, grades, transfers, scholarships |
| **Agriculture** | Farmers, land, crops and markets |

## Verifiable credentials

<VcUseCases />

## More possibilities

Example registries, and the credentials each can issue:

<PossibilitiesDiagram />

## Demo walkthroughs

Reference flows for one domain each, from creating records to issuing and verifying credentials; not production deployments. Go through each one at your own pace: pick a step, use the arrows, or click a point beside it. Or watch it as a video; the points follow along.

### Education

::::: columns
:::: column
::: tabs key:language
== English

**Where the student’s journey begins**

* A new [wallet](/help/terminology#wallet) on the student’s phone, with nothing in it yet
* A six-digit PIN, entered twice, secures the wallet; the student enters it every time they share
* Biometrics can be turned on for faster access, or set up later

== Português (Brasil)

**Onde começa a jornada do estudante**

* Uma carteira nova no celular do estudante, ainda sem nada dentro
* Um PIN de seis dígitos, digitado duas vezes, protege a carteira; o estudante o digita sempre que compartilha
* A biometria pode ser ativada para um acesso mais rápido, ou configurada depois

== Español

**Dónde comienza el recorrido del estudiante**

* Una billetera nueva en el teléfono del estudiante, todavía vacía
* Un PIN de seis dígitos, ingresado dos veces, protege la billetera; el estudiante lo ingresa cada vez que comparte
* La biometría se puede activar para un acceso más rápido, o configurar más tarde

:::
::::

:::: column
&#x20;

<DemoSteps name="education-1-wallet-setup" :steps="3" label="Education demo, part 1" video="/media/education-1-wallet-setup.mp4" cues="0,4,12" />

::::
:::::

***

::::: columns
:::: column
::: tabs key:language
== English

**A credential that belongs to the student**

* The student taps Get a card, picks an institute, Instituto Horizonte, and its Student Credential
* The student signs in with the institute, so only they can claim the card
* The student checks every field on the card before accepting it
* The card is in the wallet
* Opening it shows who issued it, that it is active, and its details

== Português (Brasil)

**Uma credencial que pertence ao estudante**

* O estudante toca em Get a card e escolhe uma instituição, o Instituto Horizonte, e sua Student Credential
* O estudante entra com a conta da instituição, para que só ele possa receber o cartão
* O estudante confere cada campo do cartão antes de aceitá-lo
* O cartão está na carteira
* Ao abri-lo, aparecem quem o emitiu, que está ativo e seus dados

== Español

**Una credencial que pertenece al estudiante**

* El estudiante toca Get a card y elige una institución, el Instituto Horizonte, y su Student Credential
* El estudiante inicia sesión con la institución, para que solo él pueda recibir la tarjeta
* El estudiante revisa cada campo de la tarjeta antes de aceptarla
* La tarjeta está en la billetera
* Al abrirla se ve quién la emitió, que está activa y sus datos

:::
::::

:::: column
&#x20;

<DemoSteps name="education-2-credentials-issued" :steps="5" label="Education demo, part 2" video="/media/education-2-credentials-issued.mp4" cues="0,9,12,22,30" />

::::
:::::

***

::::: columns
:::: column
::: tabs key:language
== English

**Verified in seconds, with the student’s [consent](/help/terminology#consent)**

* The [verifier](/help/terminology#verifier) shows a QR code requesting three credentials: school, college and university records, and the student scans it
* The student sees who is asking and exactly which cards, before sharing
* One approval sends all three at once
* The verifier checks them and shows the result: each requirement is met

== Português (Brasil)

**Verificado em segundos, com o consentimento do estudante**

* O verificador exibe um QR code solicitando três credenciais, os registros da escola, da faculdade e da universidade, e o estudante o escaneia
* O estudante vê quem está pedindo e exatamente quais cartões, antes de compartilhar
* Uma única aprovação envia as três de uma vez
* O verificador as confere e mostra o resultado: cada requisito foi cumprido

== Español

**Verificado en segundos, con el consentimiento del estudiante**

* El verificador muestra un código QR que solicita tres credenciales, los registros de la escuela, el instituto y la universidad, y el estudiante lo escanea
* El estudiante ve quién lo pide y exactamente qué tarjetas, antes de compartir
* Una sola aprobación envía las tres a la vez
* El verificador las comprueba y muestra el resultado: se cumple cada requisito

:::
::::

:::: column
&#x20;

<DemoSteps name="education-3-share-by-qr" :steps="4" label="Education demo, part 3" video="/media/education-3-share-by-qr.mp4" cues="0,5,19,20" />

::::
:::::

### Agriculture

::::: columns
:::: column
::: tabs key:language
== English

**Where the farmer’s journey begins**

* A new wallet on the farmer’s phone
* A six-digit PIN, entered twice, secures the wallet
* The farmer gives a name for the wallet to greet them by
* Biometrics are offered on top of the PIN, and the wallet opens, empty

== Português (Brasil)

**Onde começa a jornada do agricultor**

* Uma carteira nova no celular do agricultor
* Um PIN de seis dígitos, digitado duas vezes, protege a carteira
* O agricultor informa um nome, para a carteira cumprimentá-lo
* A biometria é oferecida além do PIN, e a carteira abre, vazia

== Español

**Dónde comienza el recorrido del agricultor**

* Una billetera nueva en el teléfono del agricultor
* Un PIN de seis dígitos, ingresado dos veces, protege la billetera
* El agricultor indica un nombre, para que la billetera lo salude
* Se ofrece la biometría además del PIN, y la billetera se abre, vacía

:::
::::

:::: column
&#x20;

<DemoSteps name="agriculture-1-farmer-id" :steps="4" label="Agriculture demo, part 1" video="/media/agriculture-1-farmer-id.mp4" cues="0,4,12,16" />

::::
:::::

***

::::: columns
:::: column
::: tabs key:language
== English

**The farmer’s first card**

* The farmer taps Get a card and picks the Agriculture Ministry’s Farmer Profile Credential
* The farmer signs in with the issuer to claim it
* The farmer checks the card (farmer and land ids, land certificate, name, address, land area) before accepting it
* The card is in the wallet

== Português (Brasil)

**O primeiro cartão do agricultor**

* O agricultor toca em Get a card e escolhe a Farmer Profile Credential do Ministério da Agricultura
* O agricultor entra com a conta do emissor para recebê-la
* O agricultor confere o cartão (IDs do agricultor e da terra, certificado da terra, nome, endereço, área) antes de aceitá-lo
* O cartão está na carteira

== Español

**La primera tarjeta del agricultor**

* El agricultor toca Get a card y elige la Farmer Profile Credential del Ministerio de Agricultura
* El agricultor inicia sesión con el emisor para recibirla
* El agricultor revisa la tarjeta (ID del agricultor y de la tierra, certificado de la tierra, nombre, dirección, superficie) antes de aceptarla
* La tarjeta está en la billetera

:::
::::

:::: column
&#x20;

<DemoSteps name="agriculture-2-land-record-and-loan" :steps="4" label="Agriculture demo, part 2" video="/media/agriculture-2-land-record-and-loan.mp4" cues="0,10,12,26" />

::::
:::::

***

::::: columns
:::: column
::: tabs key:language
== English

**The same check, different outcomes**

* Gramin Bank’s Farm Credit app, on the same phone, asks the wallet directly, with no QR code; the farmer reviews the request and confirms with the PIN
* The bank gets only six facts from the farmer identity and land ownership cards, not the National ID, name or size of holding, and shows the farmer is eligible, with the maximum loan worked out
* A second farmer, whose land card says the ownership is inactive, passes every cryptographic check but is refused
* Two genuine cards that name different farmers are refused together, even though every check passes
* A farmer who stops sharing gives the bank nothing, and the bank says no data was shared

== Português (Brasil)

**A mesma verificação, resultados diferentes**

* O app Farm Credit, do Gramin Bank, no mesmo celular, pede os dados direto à carteira, sem QR code; o agricultor revisa o pedido e confirma com o PIN
* O banco recebe apenas seis informações dos cartões de identidade do agricultor e de propriedade da terra, e não o documento nacional, o nome ou o tamanho da propriedade, e mostra que o agricultor é elegível, com o valor máximo do empréstimo calculado
* Um segundo agricultor, cujo cartão da terra indica posse inativa, passa em todas as verificações criptográficas, mas é recusado
* Dois cartões legítimos que nomeiam agricultores diferentes são recusados juntos, mesmo com todas as verificações aprovadas
* Um agricultor que interrompe o compartilhamento não entrega nada ao banco, e o banco informa que nenhum dado foi compartilhado

== Español

**La misma verificación, resultados distintos**

* La app Farm Credit, de Gramin Bank, en el mismo teléfono, le pide los datos directamente a la billetera, sin código QR; el agricultor revisa la solicitud y confirma con el PIN
* El banco recibe solo seis datos de las tarjetas de identidad del agricultor y de propiedad de la tierra, no el documento nacional, el nombre ni el tamaño de la propiedad, y muestra que el agricultor es elegible, con el monto máximo del préstamo calculado
* Un segundo agricultor, cuya tarjeta de la tierra indica propiedad inactiva, pasa todas las verificaciones criptográficas, pero es rechazado
* Dos tarjetas auténticas que nombran a agricultores distintos son rechazadas juntas, aunque se cumplan todas las verificaciones
* Un agricultor que deja de compartir no le entrega nada al banco, y el banco indica que no se compartió ningún dato

:::
::::

:::: column
&#x20;

<DemoSteps name="agriculture-3-in-app-sharing-and-checks" :steps="5" label="Agriculture demo, part 3" video="/media/agriculture-3-in-app-sharing-and-checks.mp4" cues="0,19,24,37,50" />

::::
:::::

### Presentation

<DemoSteps name="use-cases-presentation" :steps="5" label="Use cases presentation" video="/media/use-cases-presentation.mp4" cues="0,3,15,18,21" />

:::: tabs
== English

**Verify credentials without collecting documents**

* Generate a QR code requesting the credentials you need
* The student scans it and approves what to share
* Credentials arrive directly from the student’s wallet
* Each one is checked instantly: the [issuer](/help/terminology#issuer)'s signature, and [revocation](/help/terminology#revocation) when the issuer publishes a status list (off by default)
* The result appears on your screen, with nothing to chase and nothing to re-check manually

== Português (Brasil)

**Verifique credenciais sem coletar documentos**

* Gere um QR code solicitando as credenciais de que você precisa
* O estudante escaneia e aprova o que será compartilhado
* As credenciais chegam diretamente da carteira digital do estudante
* Cada uma é verificada na hora: assinatura do emissor e, quando o emissor publica uma lista de status (desativada por padrão), revogação
* O resultado aparece na sua tela, sem correr atrás de documentos e sem conferência manual

== Español

**Verifica credenciales sin recopilar documentos**

* Genera un código QR que solicite las credenciales que necesitas
* El estudiante lo escanea y aprueba lo que se va a compartir
* Las credenciales llegan directamente desde la billetera digital del estudiante
* Cada una se verifica al instante: firma del emisor y, cuando el emisor publica una lista de estado (desactivada por defecto), revocación
* El resultado aparece en tu pantalla, sin perseguir documentos y sin revisiones manuales
::::

#### Try it yourself

To get the demo credentials into your wallet, you'll need the sandbox and the demo wallet app.

* **Presentation Sandbox:** [sandbox-rc.sunbird.org/presentation](https://sandbox-rc.sunbird.org/presentation/)
* **Sunbird Demo Wallet** (a demo app for these walkthroughs, not part of Sunbird RC): [Download the Android APK](https://drive.google.com/file/d/1BeEciu6uTfZCkVzqRx09FJvarUSBYhRT/view?usp=sharing)

Use one of these test accounts to get the credentials in the wallet:

| Institute  | Email                          | Password   |
| ---------- | ------------------------------ | ---------- |
| DPS        | <krishna.sharma36@example.com> | abcd\@1234 |
| St Stephen | <rohan.das82@yopmail.com>      | abcd\@1234 |

### More demos

* **[Sunbird RC Reference Implementations](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations):** three complete showcases built on v2.1.0 (age verification, agriculture and rural credit, education and employment). They cover issuing, consent, presentation and verification, with guides to run each one locally.

Have a demo of Sunbird RC for another domain? Share it on [GitHub Discussions](https://github.com/orgs/Sunbird-RC/discussions).
