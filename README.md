# Inleiding tot de SQL-taal met het Firebird-DBMS

➡️ Bijbehorende cursus: **[Inleiding tot de SQL-taal met het Firebird-DBMS](https://stahe.github.io/sql-firebird-janv-2006/)**

## Overzicht

Dit document is een inleiding tot de taal **SQL (Structured Query Language)** toegepast op het **databasemanagementsysteem Firebird**.
Het is een bewerking van een ouder educatief document dat in **1991 voor Oracle** werd geschreven en dat op zijn beurt grotendeels was geïnspireerd door de officiële documentatie van Oracle en het boek:

* *SQL – Initiatie, programmering en beheersing*
  door **Christian Marée** en **Guy Ledant**, uitgegeven door Eyrolles. 

SQL is een **standaardtaal waarmee relationele databases kunnen worden aangemaakt, onderhouden en doorzocht**.
De taal is grotendeels onafhankelijk van het gebruikte databasemanagementsysteem (DBMS), hoewel sommige DBMS’en eigen uitbreidingen introduceren. 

## Waarom Firebird?

De voorbeelden in dit document maken gebruik van het **DBMS Firebird**.
Deze keuze is ingegeven door een eigenschap die bijzonder praktisch is in een educatieve context: een Firebird-database kan **in één enkel bestand worden opgeslagen**.

Dit maakt het bijvoorbeeld mogelijk om:

* een database eenvoudig naar een **USB-stick** te kopiëren
* deze op **verschillende computers** te gebruiken (thuis, universiteit, laboratorium)
* te werken zonder complexe infrastructuur

## SQL-compatibiliteit

Hoewel de voorbeelden voor Firebird zijn geschreven, kunnen de meeste worden nagebootst met andere relationele databasemanagementsystemen, bijvoorbeeld:

* MySQL
* PostgreSQL
* Firebird
* SQL Server Express
* Microsoft Access
* Oracle

Deze systemen maken allemaal gebruik van SQL, soms met **productspecifieke varianten of uitbreidingen**. 

## Doelgroep

Dit document is bedoeld voor:

* **beginners die kennis willen maken met SQL**
* mensen die **de basis van de taal willen opfrissen**

Het richt zich op het aanleren van **fundamentele SQL**.

## Buiten het bestek van dit document

Bepaalde aspecten worden bewust buiten beschouwing gelaten:

* opgeslagen procedures
* geavanceerde SQL-programmering
* SQL-API's
* beheer van een DBMS

Het doel is om een **duidelijke en stapsgewijze inleiding tot de SQL-taal** te bieden. 
